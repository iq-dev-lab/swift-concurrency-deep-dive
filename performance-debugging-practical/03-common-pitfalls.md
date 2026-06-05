# 흔한 함정 — actor 재진입, 우선순위 역전, 메인 액터 블로킹, blocking 호출

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- actor 재진입이 *데이터 레이스가 아닌데도* invariant를 깨는 시나리오는?
- Swift Concurrency에서도 *우선순위 역전*이 발생할 수 있는 이유는?
- `@MainActor` 안에서 무거운 CPU 작업이 만드는 정확한 피해는?
- 협력적 풀을 잠그는 blocking 호출 6가지 패턴은?
- `Task { }`의 self 캡처로 인한 누수가 production에서 가장 흔한 이유는?

---

## 🔍 왜 이게 존재하는가

### Swift Concurrency도 *함정 없는 세계*가 아니다

```
컴파일러가 잡아주는 것:
  - 데이터 레이스 (Sendable, actor 격리)
  - 누락된 await (async 호출 시)
  - async let 미await
  - 격리 위반

컴파일러가 *못* 잡는 것:
  - 논리적 race condition (actor 재진입)
  - 우선순위 역전 (high가 low에 await)
  - 메인 액터 블로킹 (UI 멈춤)
  - 협력적 풀 마비 (blocking 호출)
  - self 캡처 누수 (Task { ... self.x })
  - cancel 누락
  - throw silent failure

이 문서는 컴파일러가 못 잡는 함정 6가지를 다룬다.
```

---

## 😱 잘못된 이해

### Before: "actor만 쓰면 동시성 버그가 없다"

```swift
// ❌ 잘못된 이해
actor BankAccount {
    var balance: Int = 100
    
    func withdraw(_ amount: Int) async throws {
        guard balance >= amount else { throw E.notEnough }
        await audit()                  // suspend 지점!
        balance -= amount              // 여기 도달 시 balance가 바뀌었을 수 있음
    }
}
// "actor니까 안전 — 데이터 레이스 없음"

// ✅ 실제:
// 데이터 레이스는 없다. 그러나 *논리적 race* 발생.
// balance check와 차감 사이에 await가 있으면 다른 Task가 끼어들어 차감 가능.
// 잔액 음수 가능.
// → actor 재진입 함정 (Ch4-04 참조)
```

### Before: "메인 액터에서 무거운 계산은 그냥 약간 느릴 뿐"

```swift
// ❌ 잘못된 이해
@MainActor
func compute() {
    var x = 0
    for i in 1...100_000_000 { x += i }   // 메인에서 1초 점유
    label.text = "\(x)"
}

// ✅ 실제:
// 메인 스레드는 60Hz UI 갱신을 담당.
// 1초간 점유 = 60 프레임 드롭 = 사용자에게 *얼어버린 앱*
// 더 나쁨: 워치독이 5초 넘으면 강제 종료 (iOS)
// → 무조건 백그라운드로 옮겨야 함 (nonisolated 또는 Task.detached)
```

### Before: "Task.detached가 priority 명시하니까 안전"

```swift
// ❌ 잘못된 이해
@MainActor
func uiAction() {
    Task.detached(priority: .userInitiated) {
        await self.actor.update()   // self가 메인 액터 인데 detached?
    }
}

// ✅ 실제:
// detached는 *현재 컨텍스트 끊음*.
// .userInitiated 명시했지만 메인 액터 격리는 끊김.
// self capture로 메인 액터 외부에서 self 접근 시도 → 컴파일 에러 또는 await 강제.
// 부가: detached는 priority 상속 안 받으므로 외부에서 보낸 high priority도 무시될 수 있음.
```

---

## ✨ 올바른 이해와 패턴

### After: 6가지 함정 카탈로그

```
[함정 1] actor 재진입
  await 사이에 다른 Task가 actor 상태 변경
  논리적 race — 컴파일러 미감지
  회피: snapshot, 검사 직후 즉시 mutate, 외부 직렬화

[함정 2] 우선순위 역전 (priority inversion)
  high Task가 low priority actor에 await
  → low priority actor의 작업이 부스팅되어 해결
  그러나 detached/Task { }의 priority 누락 시 발생

[함정 3] 메인 액터 블로킹
  @MainActor 메서드에서 무거운 CPU/IO
  → UI freeze, 프레임 드롭, 워치독 강제 종료
  회피: nonisolated CPU, async IO

[함정 4] 협력적 풀 잠금
  Thread.sleep, 동기 IO, Semaphore.wait, 동기 락
  → 워커 영구 점유
  회피: 대체 async API, Task.detached + DispatchQueue

[함정 5] self 캡처 누수
  Task { ... self.x }의 self가 강한 참조
  → ViewController dismiss 후에도 살아있음
  회피: [weak self], 명시적 cancel, 구조적 자식

[함정 6] silent failure
  Task { try await uploadFile() }의 throw 무시
  → 데이터 손실
  회피: .result 검사, 에러 로깅, 사용자 알림
```

### After: 회피 패턴 예제

```swift
// [함정 1 회피] 재진입 패턴 — snapshot
actor BankAccount {
    var balance: Int = 100
    var inFlight: Set<UUID> = []
    
    func withdraw(_ amount: Int) async throws {
        let txId = UUID()
        guard balance >= amount, !inFlight.contains(txId) else { throw E.notEnough }
        inFlight.insert(txId)
        defer { inFlight.remove(txId) }
        
        balance -= amount      // 차감을 *먼저*
        await audit()           // 부수 작업은 나중
    }
}

// [함정 2 회피] priority 명시
@MainActor
func userTapped() {
    Task {  // 호출자 priority 자동 상속
        let result = await compute()
        label.text = result
    }
}

// [함정 3 회피] 무거운 작업 → nonisolated
@MainActor
class ImageEditor {
    func apply() async {
        let result = await Self.heavyProcess(self.source)
        self.preview = result
    }
    
    nonisolated static func heavyProcess(_ s: Source) async -> Image {
        // 협력적 풀에서 실행, 메인 스레드 안 막음
        return process(s)
    }
}

// [함정 4 회피] blocking → async
// Thread.sleep → try await Task.sleep
// URLSession sync → URLSession.shared.data(for:)
// NSLock → actor
// DispatchSemaphore → AsyncStream / CheckedContinuation

// [함정 5 회피] weak self + cancel
class VC: UIViewController {
    private var task: Task<Void, Never>?
    
    func loadData() {
        task = Task { [weak self] in
            guard let self else { return }
            let r = await fetchData()
            await MainActor.run { self.update(r) }
        }
    }
    
    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        task?.cancel()
    }
}

// [함정 6 회피] 에러 처리 명시
Task {
    do {
        try await upload()
    } catch {
        Logger.shared.error("upload failed: \(error)")
        // 사용자에게 알림
    }
}
```

---

## 🔬 내부 동작 원리

### 1. actor 재진입의 메커니즘

```
actor가 직렬 실행 보장 = 한 메서드가 *처음부터 끝까지* 통째로 실행이 아님
  → "한 시점에 하나의 함수 *조각*만 실행"

actor 메서드 안에 await가 있으면:
  [1] await 전 조각: 직렬 실행
  [2] await로 suspend → actor 큐가 자유로워짐
  [3] 다른 Task가 actor 큐 점유 가능 → actor 상태 변경
  [4] 원래 await 완료 → actor 큐 다시 점유, 다음 조각 실행
  [5] 이 시점의 actor 상태는 [1]과 다를 수 있음
```

### 2. 우선순위 부스팅 (escalation)

```
정상:
  high Task → low actor await
  → low actor의 작업이 자동으로 high로 부스팅
  → high Task의 우선순위 보장

문제 시나리오:
  Task.detached(priority: .low) {
      await highActor.work()   // detached가 low로 시작
  }
  → 호출자 컨텍스트가 부스팅 못 받음 (detached는 상속 X)
  → 실제 priority는 .low 그대로
```

### 3. 메인 액터 블로킹의 정확한 피해

```
메인 액터 = 메인 스레드 단일 dispatch
1프레임 = 16.67ms (60Hz) 또는 8.33ms (120Hz)

메인 액터 점유 시간 vs 결과:
  ~10 ms: 가끔 프레임 드롭 (눈치 못 챔)
  ~50 ms: 명확한 정지 (스크롤 끊김)
  ~100 ms: 눈에 띄게 멈춤
  ~500 ms: 사용자가 "앱이 멈췄다"
  ~5 sec: iOS 워치독 강제 종료
```

### 4. 협력적 풀 잠금의 정량 분석

```
워커 수 8 환경:

[케이스 A] 모든 Task가 async IO (Task.sleep)
  → 동시 1만 Task 가능
  → 메모리 ~5 MB

[케이스 B] 8 Task가 Thread.sleep(5초)
  → 워커 8 모두 5초간 잠김
  → 9992개 Task 큐에서 대기
  → 처리량 폭락

[케이스 C] 1 Task가 무한 루프 (yield 없이)
  → 워커 1 영구 점유
  → 다른 7 워커는 정상 동작 (degraded)
```

### 5. ARC와 Task 캡처의 상호작용

```swift
class VC {
    var data: HugeData
    
    func load() {
        Task { [self] in   // [self] capture
            try await Task.sleep(for: .seconds(60))
            self.data = ...
        }
    }
}
```

```
캡처 분석:
  [1] Task 클로저가 self를 강한 참조로 캡처
  [2] Task의 Job 객체가 클로저 보유
  [3] Job이 살아있는 동안 (60초) self도 retain
  [4] 그 동안 VC.deinit 호출 안 됨
  [5] HugeData도 함께 retain → 메모리 사용 누적

해결:
  [weak self]로 약한 참조
  또는 Task<...> 핸들 보존 + 화면 dismiss 시 cancel
```

---

## 💻 실험으로 확인하기

### 실험 1: actor 재진입 race

```swift
actor Counter {
    var value = 0
    func incIfPositive() async {
        guard value >= 0 else { return }
        try? await Task.sleep(for: .milliseconds(10))   // suspend
        value += 1
    }
}

let c = Counter()
await withTaskGroup(of: Void.self) { g in
    for _ in 0..<10 { g.addTask { await c.incIfPositive() } }
}
// 기대: 10
// 실제: 10 (이 경우 race 안 보임 — check만 있고 mutate가 한 줄이라)

// 더 위험한 패턴:
actor Account {
    var balance = 100
    func withdraw(_ amt: Int) async -> Bool {
        guard balance >= amt else { return false }
        try? await Task.sleep(for: .milliseconds(10))   // suspend
        balance -= amt
        return true
    }
}

let acc = Account()
async let r1 = acc.withdraw(80)
async let r2 = acc.withdraw(80)
print(await (r1, r2))   // 둘 다 true → balance -160 (마이너스!)
```

### 실험 2: 메인 액터 블로킹의 영향

```swift
@MainActor
func block() {
    Thread.sleep(forTimeInterval: 2.0)   // 메인에서 2초 정지
}

@MainActor
class VC: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        Task { 
            await self.heavyCompute()    // ← 메인 위에서 무거운 계산
        }
    }
    
    func heavyCompute() async {
        var x = 0
        for i in 1...100_000_000 { x += i }   // ~1초 CPU
        _ = x
    }
}
// 결과: 1초간 스크롤·터치 등 UI 무반응
```

### 실험 3: 협력적 풀 마비

```swift
// 풀의 워커 수만큼 blocking
let cores = ProcessInfo.processInfo.activeProcessorCount
for _ in 0..<cores {
    Task {
        Thread.sleep(forTimeInterval: 10)   // 풀 잠금
    }
}

// 다른 Task는 시작도 못함
Task {
    print("light task")   // 풀 마비되어 늦게 또는 영원히 안 실행
}

// 수정: Task.sleep으로
for _ in 0..<cores {
    Task {
        try? await Task.sleep(for: .seconds(10))   // 워커 free
    }
}
```

### 실험 4: self 캡처 누수

```swift
class VC: UIViewController {
    var bigData = Data(count: 10_000_000)
    
    func startWork() {
        Task {
            try? await Task.sleep(for: .seconds(60))
            print(self.bigData.count)   // self 60초 retain
        }
    }
    
    deinit { print("VC deinit") }
}

var vc: VC? = VC()
vc?.startWork()
vc = nil
// "VC deinit" 60초 뒤에야 출력
// 그 동안 10MB 메모리 점유
```

### 실험 5: silent failure

```swift
enum E: Error { case oops }

func upload() async throws -> String {
    throw E.oops
}

// 잘못된 패턴
Task { try await upload() }   // throw 무시 — 아무도 모름

// 올바른 패턴
Task {
    do { try await upload() }
    catch { Logger.shared.error("\(error)") }
}
```

---

## 📊 측정

### 함정별 실전 영향

```
함정                  영향                            발견 시점
재진입 race           논리 오류 (음수 잔액 등)         production
우선순위 역전          요청 지연 ~수십~수백 ms          부하 테스트
메인 블로킹            UI freeze ~수십 ms~수 sec       사용 시
풀 잠금               처리량 폭락 ~1/N                 부하 테스트
self 누수             메모리 ~수십 MB ~ GB             장시간 사용
silent failure        데이터 손실, 미해결 버그          QA / 사용자 보고

→ 대부분 *런타임에만* 발견됨 (컴파일 안 잡음)
→ 코드 리뷰 + 측정 + 모니터링 필수
```

### 컴파일러가 *잡는* 것 vs *못 잡는* 것

```
✓ 잡음: 데이터 레이스 (Sendable 위반)
✓ 잡음: 격리 위반 (actor 외부 접근)
✓ 잡음: await 누락
✗ 못 잡음: 재진입 race
✗ 못 잡음: 우선순위 역전
✗ 못 잡음: 메인 블로킹 (Main Thread Checker는 일부)
✗ 못 잡음: 협력적 풀 잠금
✗ 못 잡음: self 캡처 누수
✗ 못 잡음: silent failure

→ 컴파일러는 데이터 레이스에 강하지만 논리/자원 함정은 못 잡음
→ Instruments + 코드 리뷰 + 모니터링이 보완
```

---

## 🤔 트레이드오프

```
컴파일 안전 vs 런타임 안전:
  컴파일러 강제로 *데이터 레이스*는 해결 (전통적 동시성의 90% 버그)
  남는 10% (논리 race, 자원 함정)는 여전히 사용자 책임
  → "전부 안전"이 아니라 "큰 카테고리는 안전"

언제 actor 재진입을 고민해야 하나:
  - 가변 상태 + await가 같은 메서드 안에 함께
  - check-then-act 패턴
  - balance check, lock 흉내, queue size 검사 등

언제 detached가 함정인가:
  - 메인 액터에서 호출 시 컨텍스트 끊김
  - priority 상속 안 받음
  - locals 상속 안 받음
  → 대부분 Task { } 쓰는 게 안전

언제 self 캡처가 함정인가:
  - Task { } 안에서 self.method 호출
  - 작업이 길고 self가 라이프사이클 짧을 때
  - 예: ViewController, ViewModel

회피 비용:
  weak self 추가: ~1 줄
  Task 핸들 보존 + cancel: ~5 줄
  코드 리뷰 시간: 함정 학습 후 빨라짐
```

---

## 📌 핵심 정리

```
컴파일러가 못 잡는 6가지 함정
  [1] actor 재진입 — 논리 race
  [2] 우선순위 역전 — detached 함정
  [3] 메인 액터 블로킹 — UI freeze
  [4] 협력적 풀 잠금 — blocking 호출
  [5] self 캡처 누수 — Task { } 패턴
  [6] silent failure — throw 무시

회피 핵심
  재진입: snapshot, 짧은 critical section
  역전: Task { }로 상속, priority 명시
  블로킹: nonisolated CPU, async IO
  풀: 대체 async API
  누수: [weak self] + cancel
  silent: do/catch 명시

컴파일러는 데이터 레이스에 강함
  논리/자원 함정은 사용자 책임
  Instruments + 리뷰 + 모니터링 보완

검사 도구
  Main Thread Checker
  Thread Sanitizer
  Instruments Swift Concurrency
  -strict-concurrency=complete

다음 챕터 예고
  04 → 종합 — GCD 코드를 단계적으로 마이그레이션
```

---

## 🤔 생각해볼 문제

**Q1.** actor 재진입을 막는 *근본 해결책*은 무엇이고 왜 Apple은 채택하지 않았는가?

**Q2.** "메인 액터에서 무거운 계산은 안 된다"는 규칙을 *측정으로 확인*하는 가장 간단한 방법은?

**Q3.** `Task { ... self.something }` 패턴의 누수를 production 코드에서 *체계적으로 찾는* 방법은?

> 💡 **해설**
>
> **Q1.** 근본 해결책은 *non-reentrant actor* — await 동안 다른 Task의 진입을 막는 것. Kotlin의 Mutex나 Java의 synchronized와 비슷. 그러나 Apple은 채택 안 함: (a) **데드락 위험 폭증** — A.foo가 await로 B.bar를 부르고 B.bar가 A.baz를 부르면 즉시 데드락. (b) **처리량 저하** — actor가 한 작업의 await 완료까지 다른 모든 요청 거부. IO 위주 workload에서 처리량 1/N로. (c) **취소 응답성** — await 동안 actor가 잠겨 있으면 cancel 처리 어려움. 따라서 Apple의 trade-off: *데이터 레이스는 막되 논리 race는 사용자 책임*. 사용자가 critical section을 짧게 유지하고 snapshot 패턴을 쓰면 90% 케이스는 자연스럽게 해결. 단점: 학습 곡선과 코드 리뷰 부담. Swift Evolution은 *isolated parameter*나 *executor 커스텀화*로 부분적 해결책을 제공 중.
>
> **Q2.** 가장 간단한 측정: **CADisplayLink + 프레임 시간 로깅**:
> ```swift
> class FrameMonitor {
>     var link: CADisplayLink?
>     var lastTime: CFTimeInterval = 0
>     func start() {
>         link = CADisplayLink(target: self, selector: #selector(tick))
>         link?.add(to: .main, forMode: .common)
>     }
>     @objc func tick(_ link: CADisplayLink) {
>         let delta = link.timestamp - lastTime
>         if delta > 0.020 { print("frame drop: \(delta * 1000) ms") }
>         lastTime = link.timestamp
>     }
> }
> ```
> 16.67ms 넘는 프레임을 로깅 → 메인 액터 블로킹 시 즉시 보임. 더 자세한 측정은 **Instruments Time Profiler** + Main Thread 필터 → 메인에서 실행된 함수와 누적 시간 정렬. 또 **Main Thread Checker**가 UIKit/AppKit API의 백그라운드 호출은 잡지만 *메인에서 무거운 계산*은 못 잡음. 자동화: 단위 테스트에서 메인 액터 메서드 호출 후 wall-clock 측정 → 16ms 넘으면 실패.
>
> **Q3.** 체계적 방법 세 가지: (1) **정적 분석** — SwiftLint 또는 자체 lint 규칙으로 `Task {` 안의 `self.` 패턴 검출, `[weak self]` 누락 경고. Apple도 SwiftSyntax 기반 lint를 점점 강화 중. (2) **메모리 그래프 인스턴스 카운팅** — Xcode의 Debug Memory Graph에서 ViewController 인스턴스가 dismiss 후에도 메모리에 남는지 확인. 자동화: 화면 dismiss 후 N초 뒤 `Memory.shared.count(VC.self) == 0` assertion. (3) **인스트루먼트의 Leaks + Allocations** — production-like 시나리오에서 화면 enter/exit 반복 → ViewController 메모리가 우상향이면 누수. (4) **deinit 로깅** — ViewController의 deinit에 `print("\(Self.self) deinit")` 추가, dismiss 후 출력 없으면 누수. 가장 실용적: **deinit 로그 + Memory Graph 주기적 검사**. CI에서 자동화 어렵지만 PR 단위 수동 체크 권장. *모든 Task { } 사용처를 코드 리뷰에서 검토*하는 문화도 중요. 또 컴파일러가 `Task { self.x }` 패턴에서 `[weak self]`를 자동 추천하는 future direction 논의 중.

---

<div align="center">

**[⬅️ 이전: 디버깅](./02-debugging.md)** | **[🏠 홈으로](../README.md)** | **[다음: 종합 ➡️](./04-comprehensive.md)**

</div>
