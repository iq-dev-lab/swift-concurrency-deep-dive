# GCD 복습 — DispatchQueue·QoS·동기 vs 비동기의 정확한 의미

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `DispatchQueue`는 큐인가 스레드인가? 큐 하나에 스레드는 몇 개 붙는가?
- `.sync` 호출은 정확히 무엇을 막는가? 데드락이 발생하는 두 가지 패턴은?
- QoS는 강제인가 힌트인가? 우선순위 부스팅(boost)은 어떻게 작동하는가?
- 메인 큐와 메인 스레드는 같은가?
- Swift Concurrency가 GCD 위에 도는 부분은 어디인가?

---

## 🔍 왜 이게 존재하는가

### Swift Concurrency를 이해하려면 GCD를 알아야 한다

```
Swift Concurrency 런타임은 GCD를 완전히 대체하지 않는다.
일부 디스패처(예: Dispatchers.Default 격)는 자체 협력적 풀을 쓰지만
@MainActor의 실행은 결국 메인 디스패치 큐로 떨어진다.

또 마이그레이션 중에는 GCD와 async/await가 공존한다:
  - 콜백 API → withCheckedContinuation으로 감싸기
  - async 함수 → DispatchQueue.main.async { ... } 안에서 호출 가능
  - actor의 직렬화 의미 = 직렬 큐의 직렬화 의미와 동형

따라서 GCD의 4가지 개념을 정확히 알아야 한다:
  [1] 큐(queue)와 스레드의 관계
  [2] 동기(.sync)와 비동기(.async)의 의미
  [3] QoS와 우선순위 정책
  [4] 메인 큐와 글로벌 큐의 특별함
```

---

## 😱 잘못된 이해

### Before: "DispatchQueue는 스레드다"

```swift
// ❌ 잘못된 이해
let q = DispatchQueue(label: "my.queue")
// "q는 새 스레드 하나를 만든다"
// "q.async { } 하면 그 스레드에서 실행된다"

// ✅ 실제:
// q는 *작업의 줄(queue)*일 뿐, 스레드가 아니다.
// 실제 실행은 GCD가 관리하는 워커 스레드 풀에서 일어난다.
// 같은 q에 100번 .async 해도 매번 다른 워커 스레드일 수 있다.
// 다만 "직렬 큐"라면 한 번에 하나만 — 같은 시점에 같은 워커.
// "동시 큐"라면 여러 워커가 q의 작업을 병렬로 가져간다.
```

### Before: "DispatchQueue.main.sync는 메인 스레드에서 부르면 OK"

```swift
// ❌ 잘못된 이해
DispatchQueue.main.async {
    DispatchQueue.main.sync {  // 메인에서 메인 sync? 데드락!
        print("?")
    }
}
// "메인 스레드에서 호출했으니 즉시 실행될 것"

// ✅ 실제:
// .sync는 큐에 작업을 보내고 *그 작업이 끝날 때까지 현재 스레드를 막는다*.
// 메인 큐는 직렬 — 메인 스레드 위에서 작업 1개씩 처리.
// 이미 메인에서 실행 중이면 그 작업이 끝나야 다음 작업이 시작.
// 그런데 그 다음 작업이 "현재 작업이 끝나길 기다리는" .sync 호출이라면?
// → 영원히 서로를 기다림. 데드락.
```

### Before: "QoS .userInteractive로 설정하면 무조건 빠르게 실행된다"

```swift
// ❌ 잘못된 이해
let q = DispatchQueue(label: "x", qos: .userInteractive)
q.async { /* 매우 빠르게 */ }
// "이 작업은 어떤 다른 작업보다도 우선"

// ✅ 실제:
// QoS는 OS에 주는 *힌트*다. 강제 보장이 아니다.
// 같은 코어를 다투는 다른 .userInteractive 작업이 많으면 줄을 선다.
// 시스템 부하·전력 모드·열 제한에 따라 OS가 다운그레이드할 수 있다.
// 특히 .background QoS는 저전력 모드에서 거의 정지에 가까울 수 있다.
// QoS는 "원하는 우선순위 등급"을 알리는 것이지 SLA가 아니다.
```

---

## ✨ 올바른 이해와 패턴

### After: 4가지 핵심 개념 정확히

```
[1] 큐와 스레드는 다른 추상화
   큐 = "작업을 줄 세우는 곳" (FIFO)
   스레드 = "실제 실행 단위"
   매핑: GCD 런타임이 큐의 작업을 워커 스레드에 분배

[2] 직렬 큐와 동시 큐
   직렬(serial): 동시에 1개만 실행 — 자연스러운 mutex
   동시(concurrent): 여러 워커가 동시에 — 빠르지만 동기화 필요
   메인 큐 = 직렬 + 메인 스레드 전용
   글로벌 큐 = 동시 + 공유 워커 풀

[3] sync vs async
   .async: 작업을 큐에 넣고 즉시 반환 (호출자는 계속 진행)
   .sync: 작업을 큐에 넣고 *완료까지 호출자를 멈춤* (반환값도 가능)

[4] QoS는 힌트, 부스팅으로 동적 변화
   userInteractive > userInitiated > default > utility > background
   .sync로 저우선 큐의 작업을 부르면 그 작업의 QoS가 *부스팅됨*
   (호출자 우선순위로 일시 격상)
```

### After: 큐 사용 패턴

```swift
import Dispatch

// 1) 메인 큐 — UI는 여기서만
DispatchQueue.main.async {
    self.label.text = "Hello"
}

// 2) 글로벌 큐 — 백그라운드 작업
DispatchQueue.global(qos: .userInitiated).async {
    let data = heavyComputation()
    DispatchQueue.main.async {
        self.render(data)
    }
}

// 3) 직렬 커스텀 큐 — 내부 상태 보호
class Cache {
    private let q = DispatchQueue(label: "cache.queue")  // 기본: 직렬
    private var dict = [String: Data]()

    func get(_ k: String) -> Data? {
        q.sync { dict[k] }   // 직렬 큐 + sync = 락 효과
    }

    func set(_ k: String, _ v: Data) {
        q.async { self.dict[k] = v }   // 직렬 보장
    }
}

// 4) 동시 + barrier — 다중 reader, 단일 writer
class RWCache {
    private let q = DispatchQueue(label: "cache.rw", attributes: .concurrent)
    private var dict = [String: Data]()

    func get(_ k: String) -> Data? {
        q.sync { dict[k] }    // 여러 reader 동시
    }

    func set(_ k: String, _ v: Data) {
        q.async(flags: .barrier) { self.dict[k] = v }  // writer는 단독
    }
}
```

---

## 🔬 내부 동작 원리 — GCD의 구조

### 1. 큐와 워커 풀의 관계

```
사용자 코드:
  DispatchQueue.global().async { ... }
            │
            ▼ enqueue
  ┌──────────────────────────────┐
  │  Global Queue (.userInitiated)│
  │  [Job1] [Job2] [Job3]         │
  └──────────────────────────────┘
            │
            ▼ dispatch
  ┌──────────────────────────────┐
  │  Worker Thread Pool           │
  │  [W1] [W2] [W3] ... [Wn]      │
  └──────────────────────────────┘
            │
            ▼ run
  ┌──────────────────────────────┐
  │  OS Threads                   │
  │  [T1] [T2] [T3] ... [Tn]      │
  └──────────────────────────────┘

핵심:
  - 사용자가 만든 모든 큐 객체는 *동일 워커 풀*을 공유
  - 워커가 큐에서 작업을 가져가 실행
  - 워커가 blocking 호출에 잠기면 풀이 줄어듦
  - GCD는 풀을 자동 확장하지만 한계가 있음 (보통 64)
```

### 2. `.sync`의 데드락 두 패턴

```swift
// 패턴 A — 같은 직렬 큐에 sync
let q = DispatchQueue(label: "x")
q.async {
    q.sync { print("?") }   // 이 sync는 현재 q의 작업이 끝나야 실행 가능
                            // 그런데 현재 q의 작업이 바로 이 sync 자신
                            // → 영원히 대기
}

// 패턴 B — 메인 큐로 sync (메인 스레드에서)
// 메인 스레드에서 호출
DispatchQueue.main.sync {  // 메인 큐는 메인 스레드에서 직렬 실행
    print("?")              // 현재 메인 스레드는 sync 대기 중
                            // 다음 메인 큐 작업이 실행되려면 현재 메인 스레드가 free되어야
                            // → 데드락
}

// 안전한 sync 사용:
// (a) 다른 큐로 sync — 호출자 스레드 ≠ 대상 큐 스레드
let other = DispatchQueue(label: "other")
other.sync { ... }   // OK (지금 다른 곳에 있을 때)

// (b) 직렬 큐에서 자기 자신으로 .async — 절대 sync 안 함
// (c) 락 대신 actor — Swift Concurrency 권장
```

### 3. QoS 클래스와 부스팅

```
QoS 등급(높음 → 낮음):
  userInteractive  : UI 갱신, 애니메이션 — "지금 즉시"
  userInitiated    : 사용자가 결과를 기다리는 작업 — "곧"
  default          : 명시 안 한 일반 작업
  utility          : 진행 표시 있는 긴 작업 — "조금 걸려도 OK"
  background       : 사용자 안 보는 작업 — "느려도 OK, 전력 아껴"
  unspecified      : 시스템이 결정

매핑 (Mach 우선순위):
  userInteractive  → 37
  userInitiated    → 25
  default          → 21
  utility          → 17
  background       → 4

부스팅(Boost):
  highQ.sync { lowFn() }   // 호출자가 high이고 동기 대기 중이므로
                            // lowFn 자체가 high로 부스팅됨
                            // → 우선순위 역전 부분 방지

  highQ.async { ... }   // 비동기는 부스팅 안 함 (sync처럼 기다리지 않으니까)
```

### 4. 메인 큐와 메인 스레드

```
DispatchQueue.main:
  - 시스템이 만든 *유일한* 메인 직렬 큐
  - 메인 스레드(Thread.isMainThread == true)에서만 실행
  - RunLoop이 매 turn마다 큐를 들여다보며 작업을 dequeue
  - UI 프레임워크(UIKit, AppKit, SwiftUI)는 메인 스레드 가정

Swift Concurrency 매핑:
  @MainActor    ≈  DispatchQueue.main
  메인 액터 격리 = 메인 큐의 직렬 실행
  await MainActor.run { } ≈  DispatchQueue.main.async { }
                              (하지만 더 안전 — 격리가 컴파일러에 의해 추적)
```

### 5. Swift Concurrency와 GCD의 공존 지점

```
[A] @MainActor의 실행 = 메인 디스패치 큐
[B] Actor의 직렬화 = 직렬 큐의 의미와 동형 (구현은 다름)
[C] withCheckedContinuation으로 GCD 콜백 → async 브리징
[D] async 함수를 DispatchQueue.async에서 Task로 시작
[E] Combine 파이프라인의 .receive(on: queue) → async의 actor 격리

즉 GCD는 *런타임의 일부*로 남고, async/await가 그 위에 사용자 친화 인터페이스를 제공한다.
```

---

## 💻 실험으로 확인하기

### 실험 1: 직렬 vs 동시 큐의 실행 순서

```swift
import Dispatch

// 직렬 큐
let serial = DispatchQueue(label: "serial")
for i in 0..<5 {
    serial.async {
        Thread.sleep(forTimeInterval: 0.1)
        print("serial \(i)")
    }
}
// 출력: serial 0, 1, 2, 3, 4 (순서 보장)

// 동시 큐
let concurrent = DispatchQueue(label: "concurrent", attributes: .concurrent)
for i in 0..<5 {
    concurrent.async {
        Thread.sleep(forTimeInterval: 0.1)
        print("concurrent \(i)")
    }
}
// 출력: 임의 순서 (예: 2, 0, 4, 1, 3)
```

### 실험 2: `.sync` 데드락 재현

```swift
// 같은 직렬 큐로 sync — 데드락
let q = DispatchQueue(label: "deadlock.test")
q.async {
    print("in q")
    q.sync {           // 이 줄에서 영원히 멈춤
        print("nested")
    }
}
// 콘솔: "in q"만 출력, 그 뒤 hang
// Instruments → Thread State → q의 워커가 blocked 상태로 표시
```

### 실험 3: QoS 부스팅 관찰

```swift
let lowQ = DispatchQueue(label: "low", qos: .background)
let highQ = DispatchQueue(label: "high", qos: .userInteractive)

func report(_ tag: String) {
    let qos = qos_class_self()
    print("\(tag) running at QoS \(qos.rawValue)")
}

lowQ.async {
    report("low-async")     // → background (17 정도)
}

highQ.sync {
    lowQ.sync {
        report("low-from-high-sync")  // → userInteractive 부스팅됨
    }
}
```

### 실험 4: 메인 큐와 메인 액터의 동형

```swift
// GCD 메인 큐
DispatchQueue.main.async {
    print("on main: \(Thread.isMainThread)")  // true
}

// Swift Concurrency 메인 액터
Task { @MainActor in
    print("on main: \(Thread.isMainThread)")  // true
}

await MainActor.run {
    print("on main: \(Thread.isMainThread)")  // true
}

// 결국 같은 스레드로 떨어진다
```

### 실험 5: 콜백 API를 async로 브리징

```swift
// 기존 GCD 콜백 API
func fetchLegacy(completion: @escaping (Data?, Error?) -> Void) {
    DispatchQueue.global().async {
        Thread.sleep(forTimeInterval: 0.2)
        completion(Data(), nil)
    }
}

// async 래퍼
func fetch() async throws -> Data {
    try await withCheckedThrowingContinuation { cont in
        fetchLegacy { data, error in
            if let e = error { cont.resume(throwing: e) }
            else if let d = data { cont.resume(returning: d) }
            else { cont.resume(throwing: URLError(.badServerResponse)) }
        }
    }
}

// 사용
Task {
    let d = try await fetch()
    print("got \(d.count) bytes")
}
```

---

## 📊 측정

### 동기 vs 비동기 호출 비용

```
                       1만 회 반복      마이크로벤치
DispatchQueue.async    ~2.5 ms          ~250 ns/call
DispatchQueue.sync     ~8.0 ms          ~800 ns/call
@MainActor await       ~5.0 ms          ~500 ns/call
함수 호출 (기준)        ~0.1 ms          ~10 ns/call

→ 큐 enqueue/dispatch는 함수 호출의 25~80배 비용
→ 핫패스에선 큐 호출을 빈번하게 하지 말 것
```

### 직렬 큐 vs actor 처리량

```
1만 회 inc 호출:
  NSLock           : 1.2 ms
  DispatchQueue serial async + group : 8.5 ms
  DispatchQueue serial sync : 6.8 ms
  actor.inc() (await)        : 7.2 ms

→ actor는 GCD 직렬 큐와 비슷한 비용
→ 락보다는 5~7배 비싸나, 안전성을 컴파일 타임에 보장
```

### QoS 별 실제 우선순위 변화

```
같은 CPU 작업 1초:
  userInteractive  : 항상 우선
  userInitiated    : 백그라운드 작업과 비슷한 자원
  utility          : 시스템 부하 시 살짝 밀림
  background       : 저전력 모드에서 거의 0
                     충전 안 된 상태에서 큰 차이

→ QoS는 실제로 작동한다, 단 "부하 분담"의 정도일 뿐
→ 강제 SLA는 없다
```

---

## 🤔 트레이드오프

```
GCD를 직접 쓸 때:
  ✅ C/ObjC 라이브러리와 마찰 없음
  ✅ dispatch_source 같은 저수준 이벤트 처리
  ✅ 매우 단순한 1-shot 비동기 작업
  ✅ iOS 12 이하 지원
  ❌ 4가지 구조적 한계 (콜백·스레드 폭발·역전·레이스)
  ❌ 직접 큐를 관리해야 함 (큐 라벨, 격리, 동시성 설정)
  ❌ 디버거 스택이 콜백 경계에서 끊김

Swift Concurrency 위로 올라갈 때:
  ✅ 코드 줄 수 압도적 감소
  ✅ try/catch가 그대로 작동
  ✅ 취소·우선순위가 트리로 전파
  ✅ 컴파일 타임 안전성
  ❌ iOS 13+ (백포트), iOS 15+ 권장
  ❌ Java 같은 외부 코드와의 마찰 (continuation 직접 만들기)
  ❌ 학습 곡선 (격리, Sendable)

언제 GCD가 더 자연스러운가:
  - dispatch_source (timer/signal/file descriptor)
  - C 함수가 큐를 인자로 받는 API
  - DispatchSemaphore가 필요한 경우 (드물지만)
  - 매우 단순한 fire-and-forget

언제 새 모델이 압도적인가:
  - 다단계 비동기 호출 (예: 4단계 fetch)
  - 병렬 + 부분 실패 처리
  - 메인 스레드 디스패치 + 백그라운드 작업 조합
  - 동시 작업 수가 큰 IO (수백 ~ 수천)
```

---

## 📌 핵심 정리

```
GCD 4가지 개념

[1] 큐 ≠ 스레드
  큐는 작업의 줄, 스레드는 실행 단위
  GCD가 워커 풀에서 동적 매핑

[2] 직렬 vs 동시
  직렬: 동시 1개만 — 자연스러운 mutex
  동시: 여러 워커 — barrier로 writer 단독화

[3] sync vs async
  async: 큐에 넣고 즉시 반환
  sync: 큐에 넣고 완료까지 기다림 (반환값 가능, 데드락 주의)

[4] QoS는 힌트
  userInteractive > ... > background
  부스팅: sync로 저우선 호출 시 호출자 우선순위로 격상

특수 큐
  DispatchQueue.main: 메인 스레드 전용 직렬 큐 (UI)
  DispatchQueue.global(qos:): 공유 동시 큐

Swift Concurrency와 매핑
  @MainActor    ≈  DispatchQueue.main
  actor          ≈  직렬 큐 (격리 보장은 컴파일러 검증)
  withCheckedContinuation : 콜백 → async 브리지

다음 챕터 예고
  03 → 협력적 스레드 풀의 정확한 동작 (스레드 vs Task)
  04 → 동시성·병렬성 구분
  05 → GCD → async 마이그레이션 지도
```

---

## 🤔 생각해볼 문제

**Q1.** `DispatchQueue.main.sync { ... }`가 데드락을 일으키는 두 가지 시나리오를 설명하고, 각각에서 안전하게 같은 효과를 내는 방법을 제시하라.

**Q2.** `DispatchQueue(label: "x")`로 만든 직렬 큐와 `actor X`의 격리는 의미적으로 같다. 그런데 왜 actor가 "더 안전"하다고 평가받는가?

**Q3.** QoS `.background`로 설정한 큐의 작업이 갑자기 빨라지는 경우가 있다. 어떤 시나리오에서 그런 일이 발생하는가?

> 💡 **해설**
>
> **Q1.** 두 시나리오: (A) **메인 스레드에서 메인 큐로 sync** — 메인 스레드는 현재 sync 호출을 기다리느라 멈춰 있는데, 그 sync가 끝나려면 메인 큐의 다음 작업이 실행돼야 하고, 메인 큐의 다음 작업이 실행되려면 메인 스레드가 free되어야 한다. 영원한 대기. (B) **같은 직렬 커스텀 큐로 sync** — 직렬 큐의 워커 1개가 이미 현재 작업을 실행 중인데, 그 안에서 또 자기 자신으로 sync. 마찬가지로 자기가 끝나야 자기가 시작될 수 있는 순환. 안전한 대안: (A) 이미 메인이면 그냥 코드를 인라인 실행, 또는 `if Thread.isMainThread { ... } else { DispatchQueue.main.sync { ... } }` 분기. (B) 직렬 큐 내부에서 재진입이 필요하면 큐를 나누거나 큐 호출 없이 직접 호출. Swift Concurrency에서는 `actor` 안의 메서드가 같은 actor의 다른 메서드를 호출할 때 await 없이 동기적으로 부를 수 있어 이 문제가 자연스럽게 사라진다.
>
> **Q2.** 의미는 같지만 *검증의 시점*이 다르다. 직렬 큐는 "이 변수에 접근할 때는 이 큐로 보내라"는 *관습*에 의존한다. 컴파일러는 모르므로 누군가 큐를 거치지 않고 변수를 만지면 런타임 데이터 레이스가 발생하고, 보통 TSan 실행에서나 잡힌다. actor는 *컴파일 타임에 격리를 강제*한다. actor의 가변 프로퍼티를 외부에서 직접 만지려고 하면 컴파일 에러. 외부 호출은 `await`가 필수임을 컴파일러가 알린다. 즉 같은 직렬화 의미를 *타입 시스템에 부착*하기 때문에, 의도하지 않은 잘못된 사용을 컴파일 타임에 거부한다. 또 actor는 우선순위·취소 정보를 Task 컨텍스트로 자연스럽게 전파하지만, 직렬 큐는 그런 정보를 손으로 전달해야 한다.
>
> **Q3.** 세 가지 가능성: (1) **우선순위 부스팅** — 누군가 더 높은 QoS에서 그 큐로 `.sync` 호출하면 작업이 호출자 QoS로 격상됨. (2) **시스템 부하 변화** — 시스템이 idle해지면 OS가 .background 작업도 적극적으로 스케줄. (3) **충전 상태/열 상태 변화** — .background는 배터리·열 제약 시 강하게 throttling되고, 충전 중에는 거의 일반 QoS처럼 동작. 따라서 .background로 둔 작업이 *항상* 느리다고 가정하면 안 되고, 반대로 *항상 빠를 거라*고 기대해서도 안 된다. QoS는 시스템에 컨텍스트를 알리는 힌트이지 시간 보장이 아니다.

---

<div align="center">

**[⬅️ 이전: 왜 새 모델인가](./01-why-new-model.md)** | **[🏠 홈으로](../README.md)** | **[다음: 스레드 vs Task ➡️](./03-thread-vs-task.md)**

</div>
