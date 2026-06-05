# 스레드 vs Task — 협력적 스레드 풀과 스레드 폭발 방지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Swift Concurrency의 "협력적 스레드 풀(cooperative thread pool)"은 정확히 무엇인가?
- Task는 스레드인가? 그렇지 않다면 무엇인가?
- 풀의 크기가 "코어 수만큼"인 이유와 그 함의는?
- 같은 Task가 여러 스레드를 거쳐 실행될 수 있다는 게 무슨 뜻인가?
- blocking 호출이 협력적 풀을 어떻게 잠그며 어떻게 회피하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 동시 작업 수 ≠ 동시 실행 스레드 수

```
서버: 동시 5,000개 HTTP 연결, 각 요청은 DB 쿼리 100ms 대기 + JSON 직렬화 1ms
  실제로 CPU가 필요한 시간: 1ms × 5,000 = 5초어치
  대기로 보내는 시간:       100ms × 5,000 = 500초어치
  → 5초의 CPU만 있으면 가능, 5,000 스레드는 낭비

  GCD 방식:
    스레드 5,000개 → 5GB 가상 메모리, OS 스레드 한계 도달 가능
    또는 풀 64로 제한 → 5,000개를 64씩 처리 (대기 큐 폭증)

  필요한 것:
    "기다리는 동안에는 스레드를 점유하지 않는다"
    "기다리는 작업의 수 = 메모리만 충분하면 된다"
    "실제 CPU 작업은 코어 수만큼만 병렬"

이게 *Cooperative Thread Pool*이다.
```

---

## 😱 잘못된 이해

### Before: "Task는 가벼운 스레드다"

```swift
// ❌ 잘못된 이해
let t = Task { /* 새 가벼운 스레드 */ }

// ✅ 실제:
// Task는 *비동기 작업의 단위*다. 스레드가 아니다.
// 실행은 협력적 풀의 워커 스레드 중 하나에서 일어난다.
// 같은 Task가 await를 거치면서 다른 워커로 옮겨갈 수 있다.
// Task 객체 자체는 작업의 식별자 + 자식 트리 노드일 뿐.
```

### Before: "Task 1만 개를 만들면 워커가 1만 개 생긴다"

```swift
// ❌ 잘못된 이해
for i in 0..<10_000 {
    Task { await work() }
}
// "1만 스레드를 만든다"

// ✅ 실제:
// 워커 스레드는 코어 수만큼만 (보통 8~16). 1만 개와 무관.
// 1만 Task는 *큐에 들어가서 차례로 실행*되거나
// suspend 지점에서 워커를 양보하면서 인터리브된다.
// Task 객체 자체는 heap의 작은 상태(~수백 바이트)일 뿐.
```

### Before: "Task { }로 작업을 시작하면 Thread.current가 일관된다"

```swift
// ❌ 잘못된 이해
Task {
    let a = Thread.current
    await someAsync()
    let b = Thread.current
    assert(a === b)   // 자주 실패한다
}

// ✅ 실제:
// await 이후 같은 스레드 보장이 *없다*.
// 협력적 풀은 자유롭게 워커를 골라 재개한다.
// "스레드 로컬"에 의존하는 코드는 깨진다.
// 메인 스레드 보장이 필요하면 @MainActor 격리를 명시.
```

---

## ✨ 올바른 이해와 패턴

### After: 협력적 풀의 정의

```
Cooperative Thread Pool:
  - 워커 스레드 수 = CPU 코어 수 (고정)
  - 모든 비동기 Task는 이 풀의 워커에서 실행됨
  - Task가 suspend(await) 하면 워커는 다른 Task로 즉시 전환
  - 워커는 사용자 코드를 *블로킹하지 않는다*는 가정에 의존
    → "협력적"의 뜻: 사용자가 자발적으로 양보(await)할 때만 스위치

대조:
  GCD 글로벌 큐:
    워커 수 동적 (필요 시 추가, 최대 64)
    blocking 시 새 워커 요청
    → 시나리오에 따라 폭발 가능

  Cooperative Pool:
    워커 수 고정 (코어 수)
    blocking 시 풀이 잠김 — 새 워커 추가 없음
    → 사용자가 blocking을 피해야 풀이 건강
```

### After: Task의 정체

```
Task = 비동기 작업의 식별자 + 상태 + 자식 트리 노드

Task 객체에 들어 있는 것:
  - 이 Task의 priority
  - 부모 Task에 대한 약한 참조
  - 자식 Task들의 리스트 (cancel 전파용)
  - 현재 일시정지된 continuation (있다면)
  - cancellation flag
  - thread-local storage (Task local 값들)

Task 객체에 없는 것:
  - 자기만의 스레드
  - 자기만의 스택
  - 자기만의 dispatch queue

크기:
  대략 ~수백 바이트
  10,000 Task = ~수 MB heap
```

### After: 같은 Task가 여러 스레드를 거친다

```swift
Task {
    print(Thread.current)   // worker thread A
    try await Task.sleep(for: .milliseconds(100))
    print(Thread.current)   // 다른 worker thread일 수 있음 (B)
    await someActor.fn()
    print(Thread.current)   // 또 다른 worker (C)
}

// 핵심:
// - Task는 워커를 잠시 빌려서 코드를 실행하고
// - await 지점에서 워커를 풀에 반환
// - 재개될 때 풀에서 임의의 워커를 다시 빌림
// - 따라서 같은 Task가 워커 A → B → C로 이동하는 게 정상
```

---

## 🔬 내부 동작 원리

### 1. 풀의 구조

```
Cooperative Thread Pool:

  사용자 Task들 (수천~수만)
    [T1] [T2] [T3] [T4] ... [Tn]
              │
              ▼ enqueue / resume
  ┌──────────────────────────────────────┐
  │  Global Executor                      │
  │  ┌────────────────────────────────┐  │
  │  │ Job Queue (Ready Tasks)        │  │
  │  │ [Job1] [Job2] [Job3] ...        │  │
  │  └────────────────────────────────┘  │
  └──────────────────────────────────────┘
              │
              ▼ steal
  ┌──────────────────────────────────────┐
  │  Worker Threads (CPU 코어 수)         │
  │  [W1] [W2] ... [Wn]                   │
  └──────────────────────────────────────┘
              │
              ▼ run
  ┌──────────────────────────────────────┐
  │  OS Threads                           │
  │  [T1] [T2] ... [Tn]                   │
  └──────────────────────────────────────┘

각 워커:
  while true {
    job = global_queue.pop()
    job.run()   // 사용자 Task의 한 조각 실행 → 다음 await까지
    // 다음 await에서 job은 Continuation 등록 후 종료
    // 그 Continuation이 나중에 다시 큐에 들어옴
  }
```

### 2. Task의 라이프사이클

```
[1] Task { ... } 호출
   ↓
[2] Task 객체 생성 (heap)
   ↓
[3] 본문을 첫 await 전까지 실행할 Job을 큐에 enqueue
   ↓
[4] 워커가 Job pop → 실행
   ↓
[5] 첫 await 도달 → suspend
   ↓
[6] continuation 등록 (예: Timer가 100ms 후 resume 예약)
   ↓
[7] 워커는 즉시 다른 Job 처리
   ...
[8] 시간이 흘러 Timer 만료 → continuation을 큐에 enqueue
   ↓
[9] 워커가 다시 pop → label N부터 재개
   ...
[10] 최종 결과 또는 throw → Task 완료
```

### 3. blocking이 풀을 잠그는 메커니즘

```swift
// 나쁜 예: blocking 호출이 워커를 잠금
for _ in 0..<100 {
    Task {
        Thread.sleep(forTimeInterval: 1.0)  // ← blocking
        print("done")
    }
}
// 풀의 워커 수 = 8 (예시)
// 8개 워커가 모두 Thread.sleep에 잠김
// 나머지 92 Task는 워커가 나올 때까지 대기
// → 큐가 누적, 처리량 폭락

// 좋은 예: async sleep으로 양보
for _ in 0..<100 {
    Task {
        try await Task.sleep(for: .seconds(1))  // ← suspend
        print("done")
    }
}
// 풀의 워커는 즉시 양보, 다른 Task를 빠르게 처리
// 100개가 거의 동시에 1초 후 완료
```

### 4. Task와 dispatch queue의 차이

```
DispatchQueue.async:
  - 큐에 작업을 enqueue
  - 워커가 작업을 *끝까지* 실행 (중간 양보 없음)
  - 작업 안에서 blocking 호출이 있어도 워커는 그 채로 점유
  - 큐 자체는 우선순위·격리 의미를 가짐

Task:
  - 협력적 풀에 작업을 enqueue
  - 워커가 작업을 *첫 await까지* 실행 (한 조각)
  - 한 조각이 끝나면 워커 즉시 free
  - Task는 priority + 부모-자식 트리를 가짐
  - 같은 Task가 여러 워커를 거칠 수 있음
```

### 5. 메인 액터와 별도의 디스패처

```
@MainActor Task:
  - 메인 스레드 위에서만 실행 (메인 큐로 디스패치)
  - 협력적 풀이 아니라 *메인 큐*를 디스패처로 사용
  
@CustomActor Task (또는 default):
  - 협력적 풀의 임의 워커에서 실행
  - actor 격리 = 해당 actor의 직렬 실행 큐
```

---

## 💻 실험으로 확인하기

### 실험 1: Task가 스레드를 갈아타는 모습

```swift
Task {
    print("1. \(Thread.current)")
    try await Task.sleep(for: .milliseconds(10))
    print("2. \(Thread.current)")
    try await Task.sleep(for: .milliseconds(10))
    print("3. \(Thread.current)")
}
// 예시 출력:
// 1. <NSThread: 0x600003900180>{number = 6}
// 2. <NSThread: 0x600003900240>{number = 4}
// 3. <NSThread: 0x600003900180>{number = 6}
// → 같은 Task가 서로 다른 워커 스레드에서 실행됨
```

### 실험 2: 1만 Task와 1만 스레드 비교

```swift
import Dispatch

// Task 1만 — 가능
func taskBench() async {
    let start = ContinuousClock().now
    await withTaskGroup(of: Void.self) { group in
        for _ in 0..<10_000 {
            group.addTask {
                try? await Task.sleep(for: .seconds(1))
            }
        }
    }
    print("tasks 10k: \(start.duration(to: ContinuousClock().now))")
}

// 스레드 1만 — 위험
func threadBench() {
    let g = DispatchGroup()
    for _ in 0..<10_000 {
        DispatchQueue.global().async(group: g) {
            Thread.sleep(forTimeInterval: 1.0)
        }
    }
    g.wait()
}
// 결과:
// tasks 10k:   ~1.1 초 (메모리 ~5 MB)
// threads 10k: ~10~30 초 또는 OOM 가능 (풀 한계 + 새 워커 생성 비용)
```

### 실험 3: blocking이 풀을 잠그는 시연

```swift
// 협력적 풀의 워커 수 = 사용 가능 코어 수 (예: 8)
for i in 0..<10 {
    Task {
        Thread.sleep(forTimeInterval: 2.0)   // 의도적 blocking
        print("blocking-\(i) done")
    }
}
Task {
    print("light task start")
    try await Task.sleep(for: .seconds(0.1))
    print("light task done")
}

// 관찰:
// blocking 10개가 워커를 점유 → light task가 거의 즉시 시작되지 못함
// blocking 워커 일부 풀려야 light task 차례
// (코어 수가 8이라면 처음 8개 blocking이 끝나야 시작될 수 있음)
```

### 실험 4: 회피 패턴 — Task.detached + 명시적 풀

```swift
// blocking IO가 필수라면 협력적 풀 외부로 옮긴다
Task.detached(priority: .background) {
    Thread.sleep(forTimeInterval: 5.0)  // 별도 스레드에서 (협력적 풀 외부)
    print("done")
}

// 더 명시적인 방법: DispatchQueue 사용
DispatchQueue.global().async {
    Thread.sleep(forTimeInterval: 5.0)
    Task { await MainActor.run { print("done") } }
}
```

### 실험 5: 풀 크기 측정

```swift
// 동시에 실행 가능한 워커 수 측정
let n = ProcessInfo.processInfo.activeProcessorCount
print("코어 수: \(n)")

// 실제 워커 수는 종종 활성 코어 수와 일치
// 동시 CPU 작업으로 측정:
let counter = OSAllocatedUnfairLock(initialState: 0)
for i in 0..<32 {
    Task {
        let _ = (1...10_000_000).reduce(0, +)  // CPU 점유
        counter.withLock { $0 += 1; print("\(i) done") }
    }
}
// 처음에 동시 시작되는 Task 수 = 워커 수 (예: 8) 관찰
```

---

## 📊 측정

### 메모리 비교

```
모델                 동시 가능 수    Task당 메모리   1만개 합계
DispatchQueue async  ~수천         ~수백 KB (스택)  GB 단위
Task                 ~수십만        ~수백 B (객체)   ~MB 단위

→ 메모리 효율 1000배 차이
```

### 생성 시간

```
오퍼레이션               단일 호출
Thread()                  ~50~200 μs (시스템 콜)
DispatchQueue.async       ~200~500 ns
Task { }                  ~300~800 ns

→ Task는 Thread보다 100~500배 빠른 생성
→ DispatchQueue와 비슷 (둘 다 유저 모드 객체)
```

### 컨텍스트 스위치 비용

```
Thread → Thread          ~1~10 μs (커널 진입)
Task suspend → resume    ~수백 ns (유저 모드)

→ Task 스위치가 10~100배 빠름
```

### 실전 처리량 (HTTP 서버 의사 시나리오)

```
동시 요청 수: 10,000
요청당 100ms I/O 대기

GCD (워커 64):
  처리 시간 ≈ 10000/64 × 100ms = 약 16초

Cooperative Pool (워커 8) + async/await:
  처리 시간 ≈ ~100ms (거의 모두 동시 대기)
  메모리 추가 ~10 MB

→ 동시 IO 시나리오에서 압도적
```

---

## 🤔 트레이드오프

```
협력적 풀의 이점:
  ✅ 코어 수 고정 풀 → 메모리/생성 비용 절약
  ✅ Task 객체가 작음 (수백 바이트)
  ✅ suspend 양보가 매우 빠름 (유저 모드)
  ✅ Task 트리 관리 → 취소·우선순위 전파 자동
  ❌ blocking 호출이 풀을 마비시킴 (의무: suspend 사용)
  ❌ Task.detached는 명시적으로 풀 밖으로
  ❌ 메인 스레드 보장은 별도 격리 필요 (@MainActor)

회피해야 할 패턴:
  ❌ Thread.sleep, usleep (Task.sleep 사용)
  ❌ 동기 IO (URLSession data(for:) 같은 async API 사용)
  ❌ DispatchSemaphore.wait (actor + AsyncStream 등)
  ❌ 동기 락 (NSLock 대신 actor)
  ❌ NSCondition.wait (CheckedContinuation으로 비동기 wait)

권장:
  ✅ Task.sleep(for:)
  ✅ async URLSession API
  ✅ actor로 직렬화
  ✅ AsyncSequence로 이벤트 처리
  ✅ blocking이 불가피하면 Task.detached 또는 별도 큐
```

---

## 📌 핵심 정리

```
Task = 비동기 작업의 단위 (스레드 아님)
  - 식별자 + 우선순위 + 자식 트리 + 취소 플래그
  - 워커 스레드를 잠시 빌려서 코드를 실행
  - await에서 워커 반환 → 다른 워커로 재개 가능

협력적 스레드 풀
  - 워커 수 = CPU 코어 수 (고정)
  - 모든 Task가 이 풀의 워커에서 실행
  - blocking 호출이 있으면 풀이 잠김 — 사용자 책임

블로킹 회피
  Thread.sleep → Task.sleep
  동기 IO → async IO
  NSLock → actor
  Semaphore → AsyncStream / actor

같은 Task가 여러 스레드를 거친다
  Thread.current에 의존하지 말 것
  ThreadLocal 대신 Task local 사용
  메인 스레드 필요 시 @MainActor 명시

Task 생성 비용
  ~수백 바이트 메모리, 수백 ns 생성
  10만 Task도 가능 (메모리만 충분하면)
  실제 동시 실행은 코어 수 제한

다음 챕터 예고
  04 → 동시성 vs 병렬성 (Task와 풀의 관계 정리)
  05 → 마이그레이션 지도
```

---

## 🤔 생각해볼 문제

**Q1.** 협력적 풀의 워커 수가 코어 수로 고정된 이유는? 동적으로 늘리지 않는 설계의 트레이드오프는?

**Q2.** "Task는 스레드가 아니다"라는 명제를 한 코드 예제로 가장 강하게 보일 수 있는가?

**Q3.** Legacy 동기 IO 함수를 그대로 async 함수 안에서 부르면 어떤 일이 일어나는가? 어떻게 회피하는가?

> 💡 **해설**
>
> **Q1.** 코어 수로 고정한 이유는 (1) *CPU 작업의 진정한 병렬도*가 코어 수를 넘지 않기 때문에 더 많은 워커는 컨텍스트 스위치 비용만 증가시키고 (2) *I/O 대기는 워커를 점유하지 않으므로* 워커가 많을 필요가 없다는 가정 때문이다. 동적 확장의 트레이드오프: GCD처럼 blocking 시 워커를 추가하면 잠시 처리량은 회복되지만 메모리/스레드 한계로 결국 폭발한다. 또 동적 확장은 *blocking을 허용하는 신호*가 되어 사용자가 안일해진다. 코어 수 고정은 의도적으로 "blocking은 풀을 마비시킨다"는 압박을 주어 사용자가 suspend 친화 코드를 쓰도록 유도한다. 단점: 잘못된 코드 한 줄(blocking)이 시스템 전체를 멈출 수 있어 코드 리뷰의 부담이 있다. 그래서 Apple은 `-strict-concurrency` 진단과 함께 사용을 권장한다.
>
> **Q2.** ```swift
> Task {
>     let t1 = pthread_self()
>     try await Task.sleep(for: .milliseconds(1))
>     let t2 = pthread_self()
>     try await Task.sleep(for: .milliseconds(1))
>     let t3 = pthread_self()
>     print("t1=\(t1) t2=\(t2) t3=\(t3)")
> }
> // 출력 예: 세 값이 모두 다를 수 있다
> ```
> 같은 Task가 세 번의 print에서 pthread_t가 매번 다르게 나오면 "Task ≠ 스레드"가 입증된다. 보강하려면 Instruments의 Time Profiler에서 Task의 실행 시간이 여러 워커 스레드에 흩어진 것을 시각화할 수도 있다.
>
> **Q3.** 동기 IO(`URLSession.dataTask`의 동기 호출, `read()` 시스템 콜 등)를 async 함수 안에서 그냥 부르면 워커 스레드가 그대로 잠긴다. 협력적 풀에서 코어 수만큼만 있는 워커가 한 명 사라지는 것이고, 동시에 여러 곳에서 이런 호출이 일어나면 풀 전체가 정지에 가까워진다. 회피: (1) **async 버전이 있다면 그걸 쓴다** — `URLSession.shared.data(for:)` 같은 async API. (2) **Task.detached + 명시적 풀** — `Task.detached(priority: .background) { syncIO() }`는 별도 컨텍스트에서 실행되지만 여전히 협력적 풀의 워커일 수 있어 완벽한 회피는 아니다. (3) **DispatchQueue로 명시적 격리** — `DispatchQueue.global().async { syncIO(); ... }` 후 결과를 `withCheckedContinuation`으로 받기. 또는 (4) **C 라이브러리라면 비동기 변형 찾기** — `kqueue`, `dispatch_io` 같은 비동기 IO 프리미티브 사용. 이상적으로는 "동기 IO를 절대 안 부른다"가 규칙이며, 부득이한 경우 *호출을 풀 외부로 격리*한다.

---

<div align="center">

**[⬅️ 이전: GCD 복습](./02-gcd-recap.md)** | **[🏠 홈으로](../README.md)** | **[다음: 동시성 vs 병렬성 ➡️](./04-concurrency-vs-parallelism.md)**

</div>
