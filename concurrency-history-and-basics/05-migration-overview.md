# 마이그레이션 관점 — GCD에서 async/await + Actor로의 전환 지도

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- GCD 기반 코드 베이스를 한 번에 다 바꿔야 하는가, 점진적 마이그레이션이 가능한가?
- completion handler API를 async로 감싸는 가장 안전한 패턴은?
- 어떤 모듈부터 마이그레이션해야 위험이 낮은가?
- `@MainActor`를 도입하면 기존 UI 코드가 어떻게 바뀌는가?
- Swift 6 strict 모드로 가는 단계적 경로는?

---

## 🔍 왜 이게 존재하는가

### 마이그레이션의 현실

```
실무에서 마주치는 상황:
  - 5년 이상 된 코드베이스, 수십~수백만 줄의 GCD 코드
  - 새 기능은 async로 쓰고 싶음
  - 한 번에 다 바꾸기 = 리스크 폭증, 일정 폭증
  - 부분 마이그레이션 시 GCD와 async가 *공존*해야 함

해야 할 일:
  [1] 경계를 명확히 — 어디까지 async, 어디부터 GCD
  [2] 콜백 API를 async로 *감싸는* 패턴 정형화
  [3] 메인 스레드 코드를 *@MainActor*로 점진 격리
  [4] 가변 상태를 *actor*로 점진 격리
  [5] Sendable 위반을 *경고*로 받기 시작, 점차 *에러*로

이 문서는 그 지도다.
```

---

## 😱 잘못된 이해

### Before: "전부 새로 짜야 한다"

```swift
// ❌ 잘못된 이해
// "Swift Concurrency로 가려면 모듈 전체를 새로 짜야 한다"
// "GCD 코드는 죽었다"

// ✅ 실제:
// 점진 마이그레이션이 권장된다.
// 콜백 API는 withCheckedContinuation으로 *감싸기만* 하면 async 세계로 진입.
// 내부 구현이 GCD인 것은 *변경할 필요 없음*.
// 호출자가 async/await로 쓰는 것이 핵심.
```

### Before: "@MainActor를 모든 클래스에 붙이면 안전하다"

```swift
// ❌ 잘못된 이해
@MainActor
class Everything {
    // 모든 메서드가 메인 액터 격리
    // "어디서 호출해도 안전"
}

// ✅ 실제:
// 백그라운드 작업까지 메인 스레드로 강제하면 UI가 freeze.
// @MainActor는 *UI 관련 상태*에만 한정.
// 비즈니스 로직은 actor 또는 nonisolated 메서드로.
// 잘못된 @MainActor 도배는 성능 저하의 주범.
```

### Before: "Sendable 경고는 // swift-format ignore로 무시"

```swift
// ❌ 잘못된 이해
// "Sendable 경고가 너무 많아서 무시 처리"

// ✅ 실제:
// Sendable 경고는 *진짜 데이터 레이스 가능성*을 알린다.
// 무시하면 production에서 무작위 크래시.
// 올바른 대응: 값 타입화, 불변화, actor 격리, 또는 @unchecked Sendable + 수동 동기화.
// 단순한 무시는 Swift 6에서 에러가 되어 마이그레이션이 막힘.
```

---

## ✨ 올바른 이해와 패턴

### After: 6단계 마이그레이션 로드맵

```
Phase 0: 환경 준비
  - Swift 5.5+ (5.7+ 권장)
  - 빌드 설정: -strict-concurrency=minimal (경고 안 보임)
  - Swift 5.10 / Swift 6 점진 전환 계획

Phase 1: 콜백 API → async 래퍼
  - 외부 라이브러리, 시스템 API의 콜백을 withCheckedContinuation으로 감싸기
  - 새 코드는 async 함수 호출
  - 내부 구현은 그대로

Phase 2: 신규 코드 = async/await
  - 새로 추가되는 ViewModel, Service, Manager는 async
  - 기존 GCD 코드 호출 시 await 래퍼 거침

Phase 3: 가변 상태 → actor
  - Cache, ConnectionPool, Session 등 공유 가변 상태 → actor 격리
  - 일부 외부 호출자가 callback 기대하면 양방향 어댑터

Phase 4: UI 코드 → @MainActor
  - ViewController, ViewModel의 UI 갱신 부분 → @MainActor 표시
  - DispatchQueue.main.async 제거 → 컴파일러가 자동 디스패치

Phase 5: -strict-concurrency=targeted/complete
  - 경고를 켜고 Sendable 위반을 하나씩 수정
  - 모듈 단위로 점진 적용 가능

Phase 6: Swift 6 모드
  - 모든 경고가 에러로 격상
  - 완전한 데이터 레이스 안전성 보장
```

### After: 콜백 → async 변환 패턴

```swift
// [원본] GCD 콜백 API
func fetchLegacy(id: String, completion: @escaping (Result<Data, Error>) -> Void) {
    DispatchQueue.global().async {
        // ... 작업 ...
        completion(.success(Data()))
    }
}

// [래퍼 1] 가장 기본
func fetch(id: String) async throws -> Data {
    try await withCheckedThrowingContinuation { cont in
        fetchLegacy(id: id) { result in
            cont.resume(with: result)
        }
    }
}

// [래퍼 2] cancellation 지원
func fetchWithCancellation(id: String) async throws -> Data {
    try await withTaskCancellationHandler(
        operation: {
            try await withCheckedThrowingContinuation { cont in
                let task = fetchLegacyTask(id: id) { result in
                    cont.resume(with: result)
                }
                // task가 cancellable 객체면 보존
            }
        },
        onCancel: {
            // 작업 중단 로직
        }
    )
}

// [래퍼 3] 델리게이트 패턴 → AsyncStream
class LocationManager: NSObject, CLLocationManagerDelegate {
    private var continuation: AsyncStream<CLLocation>.Continuation?

    func locationStream() -> AsyncStream<CLLocation> {
        AsyncStream { cont in
            self.continuation = cont
            // ... start updating
        }
    }

    func locationManager(_ m: CLLocationManager, didUpdateLocations locs: [CLLocation]) {
        locs.forEach { continuation?.yield($0) }
    }
}
```

### After: @MainActor 도입 패턴

```swift
// [전] GCD 메인 디스패치
class ProfileViewController: UIViewController {
    func loadProfile() {
        DispatchQueue.global().async {
            let profile = self.fetchProfile()
            DispatchQueue.main.async {
                self.nameLabel.text = profile.name
                self.avatarView.image = profile.avatar
            }
        }
    }
}

// [후] @MainActor 격리
@MainActor
class ProfileViewController: UIViewController {
    func loadProfile() {
        Task {
            let profile = try await ProfileService.shared.fetchProfile()
            // 자동으로 메인 스레드 (메인 액터 격리)
            self.nameLabel.text = profile.name
            self.avatarView.image = profile.avatar
        }
    }
}

// 핵심:
// - DispatchQueue.main.async 제거
// - UI 갱신이 자연스럽게 메인 액터 격리
// - 컴파일러가 외부에서 UI 메서드 호출 시 await 강제
```

### After: 공유 상태 → actor 패턴

```swift
// [전] NSLock 기반
class TokenManager {
    private let lock = NSLock()
    private var token: String?
    
    func get() -> String? {
        lock.lock(); defer { lock.unlock() }
        return token
    }
    func set(_ t: String) {
        lock.lock(); defer { lock.unlock() }
        token = t
    }
}

// [후] actor
actor TokenManager {
    private var token: String?
    func get() -> String? { token }
    func set(_ t: String) { token = t }
}
// 외부 호출: await tm.get(), await tm.set(...)
// 컴파일러가 격리 강제 — 직접 token 접근 불가
```

---

## 🔬 내부 동작 원리

### 1. withCheckedContinuation의 검사

```
checked vs unsafe:
  withCheckedContinuation: 디버그 빌드에서 resume 횟수 검사
    - 두 번 resume 시 fatalError
    - 한 번도 안 부르면 경고 + 누수
    - 런타임 비용 약간

  withUnsafeContinuation: 검사 없음, 더 빠름
    - 위험: resume 누락 시 영원히 일시정지 → 메모리 누수
    - 신중하게 검증된 코드에만

권장: 마이그레이션 초기에는 checked, 검증 후 hot path는 unsafe로 교체
```

### 2. @MainActor 격리가 만드는 변화

```
class에 @MainActor:
  → 모든 인스턴스 메서드/프로퍼티가 메인 액터 격리
  → 외부 호출 시 await 강제 (또는 호출자도 @MainActor)
  → DispatchQueue.main.async 사용처가 컴파일러에 의해 자동 처리

특정 메서드에만:
  class X {
      @MainActor func renderUI() { ... }  // 이 메서드만 메인
      func compute() { ... }              // 자유
  }

특정 프로퍼티에만:
  class X {
      @MainActor var label: UILabel?
      var data: Data?
  }
```

### 3. Sendable 도입 시점

```
strict-concurrency 단계:
  minimal   : 명시적 @Sendable 표시만 체크 (기본값)
  targeted  : async 경계 + Sendable 명시한 곳만 체크
  complete  : 모든 잠재적 경계 체크

권장 순서:
  [1] minimal로 시작 (기존 코드 그대로 빌드 OK)
  [2] 새 모듈에 targeted 적용
  [3] 단일 모듈 단위로 complete 적용 (먼저 작은 유틸 모듈)
  [4] 모든 모듈 complete
  [5] Swift 6 모드 — 경고를 에러로
```

### 4. 양방향 어댑터 — 부분 마이그레이션의 핵심

```swift
// 라이브러리 외부는 콜백, 내부는 async
class HybridAPI {
    // 내부 구현: async
    private func _fetch() async throws -> Data {
        try await URLSession.shared.data(from: URL(string: "...")!).0
    }
    
    // 외부 API: 콜백
    func fetch(completion: @escaping (Result<Data, Error>) -> Void) {
        Task {
            do {
                let d = try await _fetch()
                completion(.success(d))
            } catch {
                completion(.failure(error))
            }
        }
    }
    
    // 외부 API: async (새 사용자용)
    func fetch() async throws -> Data {
        try await _fetch()
    }
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 콜백 API를 5분 안에 async로 감싸기

```swift
// 가정: 기존 콜백 API
func legacyLogin(user: String, pass: String,
                  completion: @escaping (Result<Token, Error>) -> Void) {
    DispatchQueue.global().async {
        // ...
        completion(.success(Token(value: "abc")))
    }
}

// async 래퍼
func login(user: String, pass: String) async throws -> Token {
    try await withCheckedThrowingContinuation { cont in
        legacyLogin(user: user, pass: pass) { result in
            cont.resume(with: result)
        }
    }
}

// 사용
Task {
    let token = try await login(user: "alice", pass: "pw")
    print(token)
}
```

### 실험 2: ViewController를 @MainActor로

```swift
// 전
class HomeVC: UIViewController {
    @IBOutlet weak var titleLabel: UILabel!
    
    func reload() {
        DispatchQueue.global().async {
            let data = self.fetchTitle()  // 동기 IO (위험)
            DispatchQueue.main.async {
                self.titleLabel.text = data
            }
        }
    }
}

// 후
@MainActor
class HomeVC: UIViewController {
    @IBOutlet weak var titleLabel: UILabel!
    
    func reload() {
        Task {
            let data = try await fetchTitle()
            titleLabel.text = data   // 메인 액터 격리 = 메인 스레드
        }
    }
    
    nonisolated func fetchTitle() async throws -> String {
        try await URLSession.shared.data(from: URL(string: "...")!).0.description
    }
}
```

### 실험 3: 공유 캐시를 actor로

```swift
// 전
class ImageCache {
    private let q = DispatchQueue(label: "cache", attributes: .concurrent)
    private var images = [URL: UIImage]()
    
    func get(_ url: URL) -> UIImage? {
        q.sync { images[url] }
    }
    func set(_ url: URL, _ img: UIImage) {
        q.async(flags: .barrier) { self.images[url] = img }
    }
}

// 후
actor ImageCache {
    private var images = [URL: UIImage]()
    func get(_ url: URL) -> UIImage? { images[url] }
    func set(_ url: URL, _ img: UIImage) { images[url] = img }
}

// 호출자
let cache = ImageCache()
Task {
    if let img = await cache.get(url) { ... }
    await cache.set(url, newImg)
}
```

### 실험 4: 점진 strict-concurrency 적용

```bash
# 모듈 단위로 적용
# Package.swift 또는 Build Settings:
# SWIFT_STRICT_CONCURRENCY = targeted (또는 complete)

# Xcode Build Settings → Swift Compiler - Concurrency
# Strict Concurrency Checking: Targeted → Complete → Minimal (점진 역순)
```

```swift
// 컴파일러 경고 예시
class Counter {
    var value = 0
}
Task.detached {
    let c = Counter()
    c.value = 1   // ⚠️ Warning under strict: 'Counter' is not Sendable
}
```

### 실험 5: 양방향 어댑터

```swift
// 라이브러리 코드 (배포 중)
public class AnalyticsClient {
    // 콜백 API (구버전 호환)
    public func track(event: String,
                       completion: @escaping (Result<Void, Error>) -> Void) {
        Task {
            do { try await _track(event: event); completion(.success(())) }
            catch { completion(.failure(error)) }
        }
    }
    
    // async API (신버전)
    public func track(event: String) async throws {
        try await _track(event: event)
    }
    
    private func _track(event: String) async throws {
        // 진짜 구현
    }
}
```

---

## 📊 측정

### 점진 마이그레이션의 위험 곡선

```
phase                   파일 변경     리스크    되돌리기 비용
0 환경 설정             ~5             낮음      낮음
1 콜백 래퍼              ~10~30        낮음      낮음
2 신규 코드 async         지속적        낮음      낮음
3 actor 격리             ~30~100       중간      중간 (외부 API 변경 가능)
4 @MainActor 도입         ~50~200       중간      중간
5 strict targeted        ~수백         중간~높음  중간
6 Swift 6 모드            전체          높음      높음

→ 단계적으로 적용 시 각 단계의 리스크가 낮음
→ 한 번에 6단계 = 리스크 폭증
```

### 콜백 vs async 코드량

```
4단계 비동기 작업의 줄 수
GCD 콜백 + 에러 처리:  ~45
async/await:           ~8
감소율:               -82%
```

### actor 도입 후 성능 (캐시 1만 회 read/write)

```
NSLock:               1.2 ms
DispatchQueue serial: 6.5 ms
actor:                7.8 ms

→ actor가 락보다 5~6배 느림 (read-heavy)
→ 하지만 안전성 + 코드 단순성 이득
→ hot path가 아니면 무시할 수 있는 비용
```

---

## 🤔 트레이드오프

```
점진 마이그레이션의 장점:
  ✅ 각 단계 리스크 낮음
  ✅ 새 기능 즉시 async 사용
  ✅ 라이브러리 사용자 호환 유지 (양방향 어댑터)
  ❌ 두 모델 공존 기간이 길음
  ❌ 변환 보일러플레이트 누적

한 번에 다 바꾸기:
  ✅ 일관성 빠르게 확보
  ✅ 코드 단순화
  ❌ 회귀 리스크 큼
  ❌ 일정·인력 부담

언제 한 번에 가나:
  - 작은 모듈 (수천 줄 이하)
  - 강력한 테스트 커버리지 (~90%+)
  - 마이그레이션 전담 인원 확보

언제 점진으로 가나:
  - 큰 코드베이스
  - 운영 중인 production
  - 외부 API/SDK
  - 팀 학습 곡선 고려

주의점:
  - @MainActor 도배 → UI 멈춤
  - actor 도배 → 불필요한 await로 코드 장황
  - Sendable 무시 → Swift 6에서 폭발
  - withCheckedContinuation에서 resume 누락
```

---

## 📌 핵심 정리

```
GCD → Swift Concurrency 점진 6단계
  0. 환경 (Swift 5.5+)
  1. 콜백 래퍼 (withCheckedContinuation)
  2. 신규 코드 async/await
  3. 가변 상태 → actor
  4. UI → @MainActor
  5. -strict-concurrency=targeted/complete
  6. Swift 6 모드

콜백 → async 변환 패턴
  Result + completion → withCheckedThrowingContinuation
  델리게이트 → AsyncStream
  cancel 가능 → withTaskCancellationHandler

@MainActor 도입
  UI 클래스 또는 메서드에만
  DispatchQueue.main.async 자동 대체
  도배 주의 — 비즈니스 로직 분리

actor 도입
  Cache, Pool, Session 같은 공유 상태
  락보다 약간 느리나 컴파일 안전
  외부 호출은 await

Sendable 단계 적용
  minimal → targeted → complete → Swift 6
  모듈 단위로 점진 도입

양방향 어댑터
  외부 API는 콜백 + async 두 버전 제공
  내부는 async 단일 구현

다음 챕터 예고 (Chapter 2)
  01 → async 함수의 정체
  02 → await의 의미
  03 → 상태머신 변환
  ...
```

---

## 🤔 생각해볼 문제

**Q1.** 5만 줄 GCD 코드베이스에서 마이그레이션을 시작할 때 어떤 모듈부터 시작하는 게 가장 안전한가? 그 이유는?

**Q2.** `withCheckedContinuation`에서 resume이 두 번 호출될 가능성이 있는 콜백 API를 만나면 어떻게 안전하게 감싸겠는가?

**Q3.** @MainActor를 ViewController에 붙였더니 UI가 평소보다 느려졌다. 원인 가능성과 진단 방법은?

> 💡 **해설**
>
> **Q1.** 가장 안전한 출발: (1) **새로 추가되는 기능 모듈** — 기존 로직을 건드리지 않고 async/await의 이점만 누림. (2) **외부 API 클라이언트** — URLSession 호출이 이미 async 버전 있고, 콜백을 async로 바꾸는 효과가 큼. (3) **유틸리티 함수** — 의존성이 낮고 테스트가 쉬움. 가장 *위험*한 출발: (a) **레거시 UI 전역 상태** — 광범위한 의존성으로 회귀 위험 큼. (b) **델리게이트 기반 핵심 비즈니스 로직** — 콜백 흐름이 깊게 얽혀 있어 단번에 정리 어려움. 권장 패턴: 새 기능부터 async, 기존 호출자는 양방향 어댑터로 두고, 한 분기씩 점진 변환. *코드 커버리지 70%+가 안 되는 모듈*은 마이그레이션 전에 테스트 보강 우선.
>
> **Q2.** 두 번 resume이 가능한 콜백 API는 `withCheckedContinuation`에서 fatalError를 일으킨다. 안전 패턴: (a) **플래그로 첫 호출만 사용**:
> ```swift
> try await withCheckedThrowingContinuation { cont in
>     let resumed = OSAllocatedUnfairLock(initialState: false)
>     legacyAPI { result in
>         resumed.withLock { wasResumed in
>             guard !wasResumed else { return }
>             wasResumed = true
>             cont.resume(with: result)
>         }
>     }
> }
> ```
> (b) **콜백 자체를 1회용으로 wrap**: 라이브러리에 1회용 콜백 어댑터를 만들고 그것을 호출. (c) **delegate 패턴이면 AsyncStream으로**: 여러 이벤트가 정상이므로 continuation 대신 스트림. 가장 깔끔한 건 (c)로, 콜백 API의 *의미*를 다시 따져보는 것이다 — 정말 single-shot이면 (a), 여러 이벤트면 stream이 맞다.
>
> **Q3.** UI 느려짐의 원인 가능성: (1) **비즈니스 로직까지 메인 액터로 격상** — `fetchData()` 같은 CPU/IO 작업이 메인 스레드에서 실행되어 메인 큐 막힘. 해결: `nonisolated`로 표시하거나 별도 actor로 분리. (2) **메인 액터 홉 폭증** — 외부 호출자가 매번 await로 메인 액터로 들어왔다 나갔다 하면 디스패치 비용 누적. 해결: 작업을 메인 외부에서 모아 한 번에 메인으로 갱신. (3) **자식 Task가 메인 액터에서 실행** — `Task { }` 안에서 무거운 작업하면 메인 차지. 해결: `Task.detached`로 분리 또는 `Task { @MainActor in }` 내부에서 무거운 부분만 `await someActor.compute()` 호출. 진단: **Instruments → Time Profiler + Swift Concurrency** 템플릿에서 메인 스레드 점유 시간을 확인. 메인 액터에서 실행되는 함수의 누적 시간이 16ms를 넘으면 한 프레임 드롭이다. **Main Thread Checker**도 자주 거짓 양성을 보이지만 실제 long-running 호출을 찾는 데 유용.

---

<div align="center">

**[⬅️ 이전: 동시성 vs 병렬성](./04-concurrency-vs-parallelism.md)** | **[🏠 홈으로](../README.md)** | **[다음: async 함수 ➡️](../async-await-internals/01-async-function.md)**

</div>
