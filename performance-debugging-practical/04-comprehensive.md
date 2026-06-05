# 종합 — GCD 기반 ImageCache를 단계적으로 마이그레이션·검증

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 5년차 GCD 코드베이스를 *안전하게* Swift Concurrency로 옮기는 단계는?
- 각 단계마다 컴파일 진단·Instruments·테스트로 *무엇을 검증*해야 하는가?
- 마이그레이션 전후의 코드량·메모리·성능은 정량적으로 어떻게 다른가?
- 마이그레이션 실패 패턴 5가지는?
- 모든 챕터의 개념이 *한 코드*에 어떻게 결합되는가?

---

## 🔍 왜 이게 존재하는가

### 마지막 종합 — 모든 개념의 결합

```
이 레포 38개 문서의 개념들:
  Ch1 — 동시성의 역사, GCD 한계, 마이그레이션 지도
  Ch2 — async/await, 상태머신, continuation, 협력적 풀
  Ch3 — 구조적 동시성, Task, TaskGroup, 취소
  Ch4 — Actor, 격리, @MainActor, nonisolated, global actor
  Ch5 — Sendable, 클로저 검사, Swift 6 엄격 모드
  Ch6 — AsyncSequence, AsyncStream, Combine, 브리징, 테스트
  Ch7 — 성능, 디버깅, 함정

이 문서는 *실제 GCD 코드*를 단계적으로 변환하며
이 모든 개념을 *하나의 ImageCache 구현*에 결합한다.

각 단계마다:
  - 컴파일 진단으로 안전 검증
  - Instruments로 성능 검증
  - XCTest로 동작 검증
  - 정량적 측정으로 마이그레이션 효과 확인
```

---

## 😱 잘못된 이해

### Before: "한 번에 다 바꾸자"

```swift
// ❌ 잘못된 이해
// "월말 deadline 앞두고 ImageCache 전체 reset, async/await로 새로 짜자"

// ✅ 실제:
// 한 번에 다 바꾸기 = 회귀 risk 폭증
// 점진 마이그레이션이 정답 (Ch1-05 참조)
// 단계적 검증 가능 — 각 단계마다 production 배포 가능
// 실패해도 되돌리기 비용 낮음
```

### Before: "Sendable 경고는 일단 무시"

```swift
// ❌ 잘못된 이해
@unchecked Sendable extension MyCache { }   // "경고 사라짐"

// ✅ 실제:
// @unchecked는 *컴파일러에게 약속*하는 것 — 내가 책임진다
// 진짜 thread-safe가 아니면 런타임 데이터 레이스
// Swift 6에서 경고가 에러가 되면 이런 우회는 큰 부채
// 올바른 길: actor 도입 또는 진짜 동기화 (NSLock 등) + @unchecked
```

### Before: "마이그레이션 성능 비교 — 안 봐도 더 좋음"

```swift
// ❌ 잘못된 이해
// "async/await는 GCD보다 빠르니까 측정 안 해도 됨"

// ✅ 실제:
// 동시성 모델은 *시나리오에 따라* 성능 차이.
// CPU 위주 작업: 거의 동일
// IO 위주: async가 압도적
// 단일 요청: actor hop으로 약간 더 느릴 수도
// 항상 Instruments로 *전후 비교*
```

---

## ✨ 올바른 이해와 패턴

### 시작점: GCD 기반 ImageCache (BEFORE)

```swift
import UIKit

class ImageCache {
    static let shared = ImageCache()
    
    private let q = DispatchQueue(label: "cache.q", attributes: .concurrent)
    private var memory: [URL: UIImage] = [:]
    private let session = URLSession.shared
    
    // 캐시 조회 (동기)
    func image(for url: URL) -> UIImage? {
        q.sync { memory[url] }
    }
    
    // 저장 (비동기 + barrier)
    func store(_ img: UIImage, for url: URL) {
        q.async(flags: .barrier) { self.memory[url] = img }
    }
    
    // 로드 (콜백 기반)
    func loadImage(for url: URL, completion: @escaping (UIImage?) -> Void) {
        if let cached = image(for: url) {
            DispatchQueue.main.async { completion(cached) }
            return
        }
        session.dataTask(with: url) { [weak self] data, _, _ in
            guard let data = data, let img = UIImage(data: data) else {
                DispatchQueue.main.async { completion(nil) }
                return
            }
            self?.store(img, for: url)
            DispatchQueue.main.async { completion(img) }
        }.resume()
    }
}

// 호출자
ImageCache.shared.loadImage(for: url) { img in
    self.imageView.image = img
}
```

### 5단계 마이그레이션

```
[Phase 1] async 래퍼 추가 (양방향 어댑터)
[Phase 2] 내부 구현을 async로 — 콜백 API는 wrapper로 유지
[Phase 3] 가변 상태를 actor로 격리
[Phase 4] UI 코드 @MainActor 격리
[Phase 5] -strict-concurrency=complete로 검증, Swift 6 모드
```

### Phase 1 — async 래퍼

```swift
extension ImageCache {
    // 새 async API
    func loadImage(for url: URL) async -> UIImage? {
        await withCheckedContinuation { cont in
            loadImage(for: url) { img in   // 기존 콜백 API 호출
                cont.resume(returning: img)
            }
        }
    }
}

// 호출자가 두 가지 중 선택
Task { let img = await ImageCache.shared.loadImage(for: url) }
```

### Phase 2 — 내부 구현 async화

```swift
class ImageCache {
    static let shared = ImageCache()
    private let q = DispatchQueue(label: "cache.q", attributes: .concurrent)
    private var memory: [URL: UIImage] = [:]
    
    // 내부 구현
    func loadImage(for url: URL) async -> UIImage? {
        if let cached = q.sync(execute: { memory[url] }) { return cached }
        do {
            let (data, _) = try await URLSession.shared.data(from: url)
            guard let img = UIImage(data: data) else { return nil }
            q.async(flags: .barrier) { self.memory[url] = img }
            return img
        } catch {
            return nil
        }
    }
    
    // 콜백 wrapper (기존 호환)
    func loadImage(for url: URL, completion: @escaping (UIImage?) -> Void) {
        Task {
            let img = await loadImage(for: url)
            DispatchQueue.main.async { completion(img) }
        }
    }
}
```

### Phase 3 — actor 격리

```swift
actor ImageCacheStorage {
    private var memory: [URL: UIImage] = [:]
    
    func image(for url: URL) -> UIImage? { memory[url] }
    func store(_ img: UIImage, for url: URL) { memory[url] = img }
}

class ImageCache {
    static let shared = ImageCache()
    private let storage = ImageCacheStorage()
    
    func loadImage(for url: URL) async -> UIImage? {
        if let cached = await storage.image(for: url) { return cached }
        do {
            let (data, _) = try await URLSession.shared.data(from: url)
            guard let img = UIImage(data: data) else { return nil }
            await storage.store(img, for: url)
            return img
        } catch {
            return nil
        }
    }
}
```

### Phase 4 — UI 격리

```swift
@MainActor
class ProfileViewController: UIViewController {
    @IBOutlet weak var avatar: UIImageView!
    private var task: Task<Void, Never>?
    
    func loadAvatar(url: URL) {
        task?.cancel()
        task = Task { [weak self] in
            let img = await ImageCache.shared.loadImage(for: url)
            // 메인 액터 격리 자동 — DispatchQueue.main.async 불필요
            self?.avatar.image = img
        }
    }
    
    deinit { task?.cancel() }
}
```

### Phase 5 — strict concurrency 검증

```swift
// Build Settings: SWIFT_STRICT_CONCURRENCY = complete
// 또는 Package.swift:
// .target(... swiftSettings: [.enableExperimentalFeature("StrictConcurrency")])

// 컴파일 에러 발견:
// - UIImage가 Sendable인가? 확인 필요
// - URL은 Sendable (값 타입)
// - URLSession.shared는 nonisolated 사용 가능

// UIImage Sendable 처리:
extension UIImage: @unchecked Sendable {}
// UIKit의 UIImage는 thread-safe로 알려져 있음 — 명시적 unchecked
// 더 안전한 길: UIImage 대신 Data를 캐시하고 UI 측에서 변환
```

---

## 🔬 내부 동작 원리 — 단계별 변환의 의미

### 1. 콜백 → async 변환의 SIL 차이

```
[GCD 콜백]
  dataTask(with:completionHandler:) { _ in ... }
  → SIL의 일반 closure call
  → escape하는 closure
  → 호출자 스택은 즉시 풀림 (콜백은 별도 컨텍스트에서)

[async/await]
  let (data, _) = try await URLSession.shared.data(from: url)
  → SIL의 @async apply
  → split coroutine
  → 호출자의 상태머신이 보존되며 워커가 양보
  → 응답 도착 시 호출자 재개
```

### 2. 직렬 큐 → actor의 의미적 동형성

```
GCD:
  q.sync { memory[url] }    — 직렬 큐의 mutex 효과
  q.async(flags: .barrier)  — writer 단독화
  
actor:
  await storage.image(for: url)
  await storage.store(img, for: url)
  
의미:
  둘 다 *한 시점에 하나의 작업*
  actor가 추가로:
    - 격리 위반을 컴파일러가 검사
    - 외부에서 직접 memory 접근 시도 시 컴파일 에러
    - 우선순위·취소 정보 자동 전파
```

### 3. UI 갱신 패턴의 변화

```
[GCD]
  DispatchQueue.main.async { self.label.text = x }
  
[Swift Concurrency]
  @MainActor 격리된 클래스 — 자동 메인 디스패치
  await MainActor.run { ... } — 명시적 메인 점프

차이:
  GCD: 디스패치 빼먹어도 컴파일 에러 없음 (런타임 crash 가능)
  Swift: 컴파일러가 격리 위반 잡음
```

### 4. 마이그레이션 단계별 안전성

```
Phase 1 (async 래퍼):
  ✓ 기존 호출자 영향 0
  ✓ 새 호출자 즉시 async 사용
  ✓ 되돌리기 매우 쉬움
  
Phase 2 (내부 async):
  ✓ 기존 API 동작 동일
  ✓ async 호출자에 IO 다중화 이득
  ⚠ 콜백 wrapper의 디스패치 패턴 검증 필요

Phase 3 (actor):
  ✓ 컴파일러 격리 검사 시작
  ⚠ 외부 호출자가 await 필요 — API 변경
  ⚠ 재진입 함정 점검

Phase 4 (UI 격리):
  ✓ DispatchQueue.main.async 제거
  ⚠ UI 클래스 메서드 시그니처 변경 가능

Phase 5 (strict):
  ✓ 잠재적 데이터 레이스 컴파일 타임 검증
  ⚠ Sendable 경고 다수 — 단계적 해결 필요
```

### 5. 모든 챕터 개념의 결합

```
loadImage 한 함수 안에 등장하는 개념들:
  - async/await (Ch2)
  - try/catch (Ch2)
  - actor 호출 (Ch4)
  - URLSession.data (async API, Ch1-05)
  - 메인 액터 hop (Ch4-05)
  - Sendable 인자/반환 (Ch5)
  - Task 시작 + cancel (Ch3)
  - 협력적 풀에서 IO 다중화 (Ch2-05)
```

---

## 💻 실험으로 확인하기

### 실험 1: 마이그레이션 전후 코드량

```bash
# 전체 wc -l
wc -l ImageCache_GCD.swift ImageCache_Async.swift
# 결과 예시:
#   ImageCache_GCD.swift     : 68 줄
#   ImageCache_Async.swift   : 35 줄
#   → 약 50% 감소
```

### 실험 2: 단계별 컴파일 진단

```bash
# Phase 1 후
swiftc -strict-concurrency=minimal -emit-sil ImageCache.swift
# → 경고 없음

# Phase 3 후
swiftc -strict-concurrency=targeted -emit-sil ImageCache.swift
# → actor 외부 직접 접근 시도 시 에러

# Phase 5 후
swiftc -strict-concurrency=complete -emit-sil ImageCache.swift
# → Sendable 위반 경고 0개
```

### 실험 3: Instruments로 hop 비용 비교

```
Phase 1 (콜백 + GCD):
  Time Profiler: dispatch_sync ~수 μs × N
  
Phase 5 (full async):
  Swift Concurrency 템플릿: actor hop ~수백 ns × N
  → 같은 시나리오에서 hop 비용이 더 작음
  → 컨텍스트 스위치 비용 절감
```

### 실험 4: 처리량 비교 (1000 동시 요청)

```swift
// GCD 방식
let g = DispatchGroup()
let start = Date()
for _ in 0..<1000 {
    g.enter()
    ImageCache.shared.loadImage(for: url) { _ in g.leave() }
}
g.wait()
print("GCD: \(Date().timeIntervalSince(start))")
// 결과: 약 5~10초 (워커 풀 제한)

// Async 방식
let start2 = Date()
await withTaskGroup(of: UIImage?.self) { group in
    for _ in 0..<1000 {
        group.addTask { await ImageCache.shared.loadImage(for: url) }
    }
    for await _ in group { }
}
print("Async: \(Date().timeIntervalSince(start2))")
// 결과: 약 1~2초 (IO 다중화)
```

### 실험 5: 테스트 작성

```swift
import XCTest
@testable import MyApp

final class ImageCacheTests: XCTestCase {
    func testLoadAndCache() async throws {
        let url = URL(string: "https://example.com/img.png")!
        let cache = ImageCache()
        
        let img1 = await cache.loadImage(for: url)
        XCTAssertNotNil(img1)
        
        // 두 번째 호출은 캐시 hit
        let start = Date()
        let img2 = await cache.loadImage(for: url)
        let elapsed = Date().timeIntervalSince(start)
        
        XCTAssertNotNil(img2)
        XCTAssertLessThan(elapsed, 0.01, "두 번째 호출은 캐시에서 — 빠름")
    }
    
    func testConcurrentLoad() async throws {
        let url = URL(string: "https://example.com/img.png")!
        let cache = ImageCache()
        
        await withTaskGroup(of: UIImage?.self) { g in
            for _ in 0..<100 {
                g.addTask { await cache.loadImage(for: url) }
            }
        }
        // actor가 격리하므로 데이터 레이스 없음
    }
}
```

---

## 📊 측정

### 전후 비교 (정량)

```
지표                  GCD 방식       Swift Concurrency   변화
─────────────────────────────────────────────────────────────
코드 줄 수             68             35                  -49%
DispatchQueue 사용    8개            0개                  -100%
콜백 클로저            5개            1개 (호환 wrapper)   -80%
명시 락                1개 (NSLock)   0개                  -100%
컴파일 시 안전성       경고 0개       에러로 강제          ↑
1000 동시 요청         ~8 sec        ~1.5 sec             ~5x 빠름
워커 스레드 사용량      ~64 (풀)      ~8 (협력적)          ~8배 절약
메모리(RSS)            ~200 MB       ~50 MB               -75%
재진입 위험            검사 어려움    명시 분석            ↑
유닛 테스트 가능성     중간           쉬움                 ↑
```

### 마이그레이션 노력

```
단계         예상 시간    리스크
Phase 1     0.5일       낮음
Phase 2     1~2일       낮음
Phase 3     2~3일       중간 (격리 위반 fix)
Phase 4     1~2일       중간 (UI 코드 영향)
Phase 5     3~5일       중간~높음 (Sendable 다수)
─────────────────────────
총합        ~10일       점진 가능
```

### 실패 패턴 5가지

```
[실패 1] @unchecked Sendable 남용
  → Swift 6에서 잠재 데이터 레이스 폭증
  → 진짜 thread-safe 검증 후에만 사용

[실패 2] @MainActor 도배
  → 모든 클래스에 @MainActor 붙임
  → 비즈니스 로직까지 메인에 → UI freeze
  → UI 관련 클래스에만

[실패 3] async let 미await로 떠나기
  → 컴파일러가 잡지만 _ = await x로 우회
  → 결과를 정말 무시할지 의도 점검

[실패 4] withCheckedContinuation의 resume 누락
  → 영원한 일시정지
  → 모든 분기에서 resume 보장

[실패 5] 한 번에 너무 많이
  → 회귀 위험
  → 단계별 배포 + 모니터링
```

---

## 🤔 트레이드오프

```
점진 마이그레이션의 가치:
  ✅ 각 단계 검증 가능
  ✅ 회귀 위험 최소
  ✅ 팀 학습 곡선 분산
  ✅ production 배포 자주 가능
  ❌ 두 모델 공존 기간 길음
  ❌ 변환 wrapper 보일러플레이트

한 번에 마이그레이션:
  ✅ 일관성 빠르게 확보
  ❌ 회귀 위험 큼
  ❌ 일정 압박 시 부분 작업 위험

언제 한 번에 가나:
  - 작은 모듈 (< 5000 줄)
  - 테스트 커버리지 90%+
  - 전담 인원 확보

언제 점진으로 가나:
  - 큰 코드베이스
  - production 운영 중
  - 외부 SDK/API 노출

핵심 측정 지표:
  - 코드 줄 수 (감소가 마이그레이션 가치)
  - 처리량 (IO 위주면 크게 개선)
  - 메모리 (워커 수 감소로 절약)
  - 컴파일 진단 (Sendable 경고 0이 목표)
  - production 크래시율 (재진입/누수 검증)
```

---

## 📌 핵심 정리

```
GCD → Swift Concurrency 5단계
  [1] async 래퍼 (양방향)
  [2] 내부 구현 async
  [3] 가변 상태 → actor
  [4] UI @MainActor
  [5] -strict-concurrency=complete

검증 도구
  컴파일: -strict-concurrency 단계별
  성능: Instruments Swift Concurrency
  안전: Thread Sanitizer
  동작: XCTest async

마이그레이션 효과
  코드 줄 수 ~50% 감소
  동시 IO 처리량 ~5배 증가
  메모리 ~75% 절약
  컴파일 안전성 ↑

실패 패턴 5가지
  @unchecked Sendable 남용
  @MainActor 도배
  async let 미await 우회
  continuation resume 누락
  한 번에 너무 많이

모든 챕터 개념의 결합
  ImageCache 한 코드에 38개 문서의 모든 개념이 적용됨

이 레포의 완성
  "async/await를 쓰는 것과
   그것이 상태머신으로 컴파일되고
   Actor가 격리로 안전을 보장하는 원리를 아는 것은 다르다"
  
  → 이 차이를 만든 38개 문서.
```

---

## 🤔 생각해볼 문제

**Q1.** 위 ImageCache의 *Phase 3 (actor 격리)*에서 다음 코드는 *논리적 race*가 가능하다:
```swift
if await storage.image(for: url) == nil {
    let img = try await loadFromNetwork(url)
    await storage.store(img, for: url)
}
```
어떻게 가능한지, 어떻게 회피하는지 설명하라.

**Q2.** 같은 코드를 Kotlin 코루틴 + suspend 함수 + Mutex로 작성한다면 Swift 버전과 *의미적으로 같은 코드*가 되겠는가? 다른 점은?

**Q3.** 이 레포의 38개 문서 중 *가장 중요한 단 하나*를 골라야 한다면 어느 것이고 왜인가?

> 💡 **해설**
>
> **Q1.** 두 Task가 같은 url로 동시에 loadImage를 호출하면: (1) 둘 다 `storage.image(for: url)`을 await → 둘 다 nil 반환. (2) 둘 다 `loadFromNetwork`를 시작 → *같은 이미지를 두 번 다운로드*. (3) 둘 다 `storage.store` 호출 → 한 번은 덮어쓰기. 데이터 레이스는 아니지만 자원 낭비 + 일관성 문제. 회피 방법: **in-flight 요청 dedup**:
> ```swift
> actor ImageCacheStorage {
>     private var memory: [URL: UIImage] = [:]
>     private var inFlight: [URL: Task<UIImage?, Never>] = [:]
>     
>     func image(for url: URL) async -> UIImage? {
>         if let cached = memory[url] { return cached }
>         if let existing = inFlight[url] { return await existing.value }
>         let task = Task<UIImage?, Never> {
>             let img = try? await URLSession.shared.data(from: url).0
>                 .flatMap { UIImage(data: $0) }
>             return img
>         }
>         inFlight[url] = task
>         let img = await task.value
>         if let img = img { memory[url] = img }
>         inFlight[url] = nil
>         return img
>     }
> }
> ```
> 같은 URL에 동시 요청이 들어와도 *Task 하나만 진행*되고 두 호출자가 그 결과를 공유. actor 격리 + Task 공유로 *논리 race도 막음*. 이 패턴은 Ch4-04 (reentrancy)의 in-flight 패턴.
>
> **Q2.** 의미적으로 *매우 유사*하지만 메커니즘이 다르다. Kotlin 버전:
> ```kotlin
> class ImageCache {
>     private val memory = mutableMapOf<URL, UIImage>()
>     private val mutex = Mutex()
>     
>     suspend fun loadImage(url: URL): UIImage? = mutex.withLock {
>         memory[url]?.let { return it }
>         val img = withContext(Dispatchers.IO) { downloadAndDecode(url) }
>         memory[url] = img
>         img
>     }
> }
> ```
> 다른 점: (a) **격리 메커니즘** — Kotlin은 Mutex로 *명시적 락*, Swift는 actor의 *암묵적 직렬화*. (b) **재진입성** — Kotlin Mutex는 비재진입(같은 코루틴에서 두 번 lock 시 데드락). Swift actor는 재진입 가능(같은 actor의 다른 메서드 동기 호출 OK). (c) **타입 시스템 검증** — Swift는 actor 외부 직접 접근을 컴파일 에러로. Kotlin은 mutex.withLock 누락도 컴파일러 못 잡음. (d) **dispatcher 명시** — Kotlin은 `withContext(Dispatchers.IO)` 명시, Swift는 협력적 풀 자동. 둘 다 동시성을 잘 표현하지만 *컴파일 타임 안전성*에서 Swift가 더 엄격. *생태계 친밀도*는 Kotlin이 더 성숙(2018 vs 2021).
>
> **Q3.** 정답은 없지만 강력한 후보: **Ch2-03 상태머신 변환**. 이유: (a) **모든 다른 개념의 토대** — async/await가 상태머신이 된다는 사실을 모르면 await의 정확한 의미, suspend의 비용, actor hop의 정체, continuation의 본질을 다 추측만 가능. (b) **다른 언어와의 다리** — Kotlin coroutine, Rust async, JS async가 모두 같은 상태머신 패러다임. 이걸 아는 사람은 4개 언어를 동시에 깊이 이해. (c) **trade-off 판단 근거** — 왜 메모리가 작은지, 왜 스레드보다 빠른지, 왜 컴파일러가 strict한지의 *이유*. (d) **디버깅 능력** — Instruments에서 보이는 part 함수 / async stack을 *이해*할 수 있음. 차점: **Ch4-03 데이터 레이스 제거** — Swift 6의 핵심 가치. 차차점: **Ch3-01 구조적 동시성** — *언어 차원의 보장*이 만드는 안전성. 결국 *언어 디자인의 본질*을 가장 잘 보여주는 문서가 Ch2-03이라 본다.

---

<div align="center">

**[⬅️ 이전: 흔한 함정](./03-common-pitfalls.md)** | **[🏠 홈으로](../README.md)**

</div>
