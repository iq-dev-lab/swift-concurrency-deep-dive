# 협력적 스레드 풀 — 풀 크기, 양보, blocking 회피

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 협력적 풀의 워커 수는 정확히 어떻게 결정되는가?
- 워커가 사용자 코드를 *블로킹하지 않는다*는 가정의 의미는?
- Task.yield()와 Task.sleep()의 차이는?
- 풀이 잠겨도 메인 액터는 살아 있는 이유는?
- blocking 함수가 협력적 풀에 미치는 영향을 어떻게 측정하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 적은 스레드로 많은 작업을 안전하게 다루기

```
요구사항:
  - 수만 동시 작업 가능
  - 메모리 효율 (스레드당 1MB 안 됨)
  - 컨텍스트 스위치 비용 최소
  - 사용자가 평소처럼 코드 작성 (직접 스레드 관리 안 함)

해법:
  스레드는 코어 수만큼만 (예: 8)
  작업은 Task로 표현 (가벼운 객체)
  Task가 suspend하면 워커가 다른 Task로 즉시 전환
  → 워커 수와 동시 작업 수가 무관

전제:
  사용자가 *blocking 호출을 피한다*
  IO는 async API 사용
  CPU 작업은 적절히 yield
  → "협력적" — 사용자가 자발적으로 양보해야 작동
```

---

## 😱 잘못된 이해

### Before: "워커 수가 자동으로 조절된다"

```swift
// ❌ 잘못된 이해
// "협력적 풀은 부하에 따라 워커를 늘리거나 줄인다"

// ✅ 실제:
// 워커 수는 *고정* — 사용 가능 코어 수와 같음
// 부하가 많아도 추가하지 않음
// → blocking 호출이 있으면 풀이 마비됨
// → 의도된 설계: 사용자에게 blocking 회피 압박
```

### Before: "Task.sleep과 Thread.sleep은 같다"

```swift
// ❌ 잘못된 이해
Task {
    Thread.sleep(forTimeInterval: 1.0)   // "Task.sleep과 같음"
}

// ✅ 실제:
// Thread.sleep: 워커 스레드 자체를 1초간 정지 (blocking)
// Task.sleep:   suspend로 양보 → 1초 후 임의 워커가 재개
// → 같은 동작 같지만 풀에 미치는 영향이 완전히 다름
```

### Before: "Task.yield()를 쓰면 다른 Task가 끼어든다"

```swift
// ❌ 잘못된 이해
for _ in 0..<1_000_000 {
    cpuWork()
    await Task.yield()   // "매 iteration마다 양보"
}

// ✅ 실제 (부분 맞음):
// Task.yield()는 *현재 워커를 양보 가능*하게 만든다
// 워커가 다른 Task로 즉시 전환할 수 있도록
// 100만 회는 yield 비용이 누적 (~수십 ms ~ 수 sec)
// → 적절한 빈도로 yield (예: 1000회마다)
```

---

## ✨ 올바른 이해와 패턴

### After: 풀의 정확한 구조

```
Cooperative Thread Pool:

  Worker Thread 수 = ProcessInfo.processInfo.activeProcessorCount
                     (보통 8~16)
                     
  각 워커:
    while true {
      task = global_queue.pop()
      // 또는 work-stealing으로 다른 워커의 큐에서
      
      task.run()   // suspend까지 실행 (한 조각)
                   // task.run은 동기 함수
                   // 끝나면 워커는 즉시 다음 task로
    }

  메인 스레드: 별도 — RunLoop가 메인 큐에서 작업 pop
  @MainActor Task: 메인 스레드에서만 실행 (협력적 풀 외부)
```

### After: blocking 회피 가이드라인

```
협력적 풀의 워커에서 절대 하면 안 되는 것:

[1] Thread.sleep, usleep
  → 대신 Task.sleep(for: .seconds(_))

[2] 동기 IO (read, write, recv)
  → 대신 async IO (URLSession data(), FileHandle.read())

[3] DispatchSemaphore.wait
  → 대신 actor + AsyncStream / CheckedContinuation

[4] NSLock.lock (오래 hold하는 경우)
  → 대신 actor

[5] 동기 네트워크 (URLConnection)
  → 대신 URLSession.data()

[6] 동기 파일 IO (FileHandle.readDataToEndOfFile)
  → 대신 FileHandle.bytes (AsyncSequence)

[7] CPU 무한 루프 (yield 없이)
  → 적절한 빈도로 await Task.yield() 또는 Task.checkCancellation()

회피 불가능한 경우:
  Task.detached로 별도 컨텍스트 생성
  또는 DispatchQueue.global()로 명시적 격리
```

### After: yield/sleep/checkCancellation의 차이

```swift
// Task.yield() — 현재 워커를 즉시 양보 (다른 Task에게)
//   suspend point 생성
//   바로 다음 라인에 재개될 수도 있음 (큐가 비어있으면)
for i in 0..<1000 {
    doWork(i)
    if i % 100 == 0 { await Task.yield() }
}

// Task.sleep(for:) — 시간만큼 일시정지
//   타이머 epoch에 등록 → 시간 경과 후 재개
try await Task.sleep(for: .milliseconds(100))

// Task.checkCancellation() — 취소되었으면 throw
//   suspend point 아님 (그냥 검사)
//   취소 시 CancellationError throw
for i in 0..<1000 {
    try Task.checkCancellation()   // 취소 체크 (양보 아님)
    doWork(i)
}
```

---

## 🔬 내부 동작 원리

### 1. 풀 크기 결정

```
swift_concurrency_default_executor:
  워커 수 = max(2, ProcessInfo.activeProcessorCount)
  
환경 변수로 조정:
  SWIFT_DEBUG_CONCURRENCY_DEFAULT_QUEUE_PARALLELISM=N

iOS 시뮬레이터: 종종 1~2 (개발 머신의 일부만)
실제 디바이스: 코어 수 그대로
M1 Mac: 4 efficiency + 4 performance = 8
```

### 2. 워커의 작업 분배

```
Global Job Queue + Work Stealing:

  ┌──────────────────────────┐
  │  Global Queue (우선순위별) │
  │  high / medium / low      │
  └──────────────────────────┘
         │
         ▼
  ┌──────────────────────────┐
  │  Worker Local Queues      │
  │  W1: [J1][J2]             │
  │  W2: [J3]                 │
  │  W3: []  ← 비어있음 → steal│
  │  W4: [J4][J5][J6]         │
  └──────────────────────────┘

워커가 자기 큐가 비면:
  1) 다른 워커의 큐에서 steal
  2) global queue에서 pop
  3) 둘 다 없으면 wait
```

### 3. suspend → resume의 디스패치

```
Task A가 await fetchData() 실행:
  [1] fetchData가 SUSPENDED 반환 (네트워크 IO 시작)
  [2] Task A의 continuation을 네트워크 콜백에 등록
  [3] Task A의 워커는 즉시 자유
  [4] 워커가 큐에서 다음 Task pop → 실행
  ...
  [5] 시간 후 네트워크 응답 도착
  [6] Task A의 continuation을 글로벌 큐에 enqueue
  [7] 임의의 워커가 pop → Task A 재개
```

### 4. 메인 액터는 풀 외부

```
@MainActor Task:
  - 협력적 풀의 워커 아님
  - 메인 스레드에 있는 RunLoop가 처리
  - DispatchQueue.main과 같은 실행 매체
  - 협력적 풀이 잠겨도 영향 받지 않음
  
  단, 메인 액터에서 blocking 호출 시:
    메인 스레드 자체가 잠김 → UI 멈춤
```

### 5. blocking 호출이 풀을 마비시키는 메커니즘

```
초기 상태: 워커 8개, 큐에 Task 100개

[1] 첫 8개 Task가 워커에 할당, 모두 Thread.sleep(60초)
[2] 워커 8개 모두 60초간 잠김 (다른 Task 처리 불가)
[3] 큐의 나머지 92 Task는 워커가 나오기를 기다림
[4] 1분 후 워커들이 차례로 풀려나며 다음 8개 시작
[5] 100 Task 처리에 약 12.5분 소요

비교 (Task.sleep 사용):
[1] 8 워커가 Task.sleep 호출
[2] Task.sleep은 suspend → 워커 즉시 free
[3] 다음 8개 Task가 즉시 진행 (또 Task.sleep으로 suspend)
[4] 100 Task가 거의 동시에 진행
[5] 약 60초 + α에 모두 완료
```

---

## 💻 실험으로 확인하기

### 실험 1: 풀 크기 확인

```swift
import Foundation

print("Active processors: \(ProcessInfo.processInfo.activeProcessorCount)")
print("Process info: \(ProcessInfo.processInfo)")

// 동시 가동되는 워커 수 측정:
let counter = OSAllocatedUnfairLock(initialState: 0)
let maxConcurrent = OSAllocatedUnfairLock(initialState: 0)

await withTaskGroup(of: Void.self) { group in
    for i in 0..<32 {
        group.addTask {
            counter.withLock { $0 += 1 }
            maxConcurrent.withLock { 
                $0 = max($0, counter.withLock { $0 })
            }
            
            // CPU 작업 (yield 없이)
            var x = 0
            for j in 1...50_000_000 { x += j }
            _ = x
            
            counter.withLock { $0 -= 1 }
        }
    }
}

print("Max concurrent: \(maxConcurrent.withLock { $0 })")
// 결과: 대략 활성 코어 수와 일치
```

### 실험 2: blocking vs async sleep

```swift
import Foundation

// blocking 버전 — 풀 마비
func benchBlocking() async {
    let start = ContinuousClock().now
    await withTaskGroup(of: Void.self) { group in
        for _ in 0..<100 {
            group.addTask {
                Thread.sleep(forTimeInterval: 0.5)  // blocking
            }
        }
    }
    print("blocking: \(start.duration(to: ContinuousClock().now))")
    // 코어 8 환경: 약 6~7초 (100/8 × 500ms)
}

// async 버전 — 인터리브
func benchAsync() async {
    let start = ContinuousClock().now
    await withTaskGroup(of: Void.self) { group in
        for _ in 0..<100 {
            group.addTask {
                try? await Task.sleep(for: .milliseconds(500))  // suspend
            }
        }
    }
    print("async: \(start.duration(to: ContinuousClock().now))")
    // 약 500ms (모두 동시 대기)
}
```

### 실험 3: yield의 효과

```swift
// CPU 무한 루프 — 다른 Task 굶음
Task(priority: .background) {
    var x = 0
    for _ in 0..<1_000_000_000 { x += 1 }
    print("done \(x)")
}

Task(priority: .high) {
    print("high priority — should run quickly")
}

// background Task가 yield 없이 워커 점유
// high priority Task가 기다림 (코어 1개 환경에서 명확)

// 수정:
Task(priority: .background) {
    var x = 0
    for i in 0..<1_000_000_000 {
        x += 1
        if i % 100_000 == 0 { await Task.yield() }
    }
    print("done \(x)")
}
// 이제 yield 지점에서 high priority Task가 끼어들 수 있음
```

### 실험 4: 메인 액터는 풀과 독립

```swift
@MainActor
class UI {
    func update() {
        print("UI updated on main: \(Thread.isMainThread)")
    }
}

let ui = UI()

// 백그라운드 Task로 풀 마비시키기
for _ in 0..<32 {
    Task {
        Thread.sleep(forTimeInterval: 60)
    }
}

// 메인 액터는 영향 안 받음
Task { @MainActor in
    ui.update()   // 즉시 실행됨
}
```

### 실험 5: Task 생성 비용 측정

```swift
let start = ContinuousClock().now
await withTaskGroup(of: Void.self) { group in
    for _ in 0..<100_000 {
        group.addTask { }   // 빈 Task
    }
}
let elapsed = start.duration(to: ContinuousClock().now)
print("100k empty tasks: \(elapsed)")
// 예: ~300~800 ms
// → Task 하나 ~3~8 μs 비용
```

---

## 📊 측정

### 풀 크기 vs 처리량

```
시뮬레이션: 1만 IO 작업 (각 100ms 대기)

협력적 풀 (워커 8):
  처리량: 모두 거의 동시 → ~100ms 완료
  
GCD 글로벌 큐 (워커 ~64):
  처리량: 큐 폭증, 워커 추가 ~수 GB 메모리, 처리 ~수 초

→ 풀 크기는 작아도 IO 동시성은 무관 (suspend로 양보)
```

### blocking 비율에 따른 처리량

```
1만 Task에 blocking 함수 비율 변화:
  0% blocking: ~100ms (정상)
  10% blocking (sleep 100ms): ~100ms (drift 적음)
  50%: ~수 초
  90%: 수십 초 ~ 멈춤
  100%: 풀 완전 마비

→ blocking이 늘수록 풀이 마비됨
→ 모든 blocking을 0%로 만들기 어렵다면 Task.detached 격리
```

### Task 생성/스위치 비용

```
오퍼레이션         단일 호출
Task { } 생성     ~3~8 μs
Task.yield()      ~수백 ns
context switch    ~수백 ns

비교:
Thread()          ~50~200 μs (시스템 콜)
DispatchQueue.async ~수백 ns

→ Task는 Thread보다 10~50배 가벼움
→ DispatchQueue와 비슷한 비용
```

### 워커 점유율 측정

```
Instruments → Time Profiler + Thread State:
  - 각 워커의 active/idle 비율
  - idle 시간이 길면 → 부하 부족
  - active 100%인데 blocking이면 → 마비 위험
```

---

## 🤔 트레이드오프

```
협력적 풀의 이점:
  ✅ 메모리/생성 비용 압도적 절약
  ✅ 동시 작업 수 ≫ 워커 수
  ✅ context switch 매우 빠름
  ❌ blocking에 취약 — 사용자 책임
  ❌ CPU 무한 루프가 다른 Task를 굶을 수 있음
  ❌ 워커 수 동적 조정 안 됨

대안 비교:
  GCD: blocking 시 워커 추가 → 폭발 가능
  Go: stackful coroutine + 자체 런타임
  Java Loom: virtual thread (carrier에 자동 매핑)
  
  Swift Concurrency: stackless + 협력적 → 가장 효율적이지만 가장 엄격

워커 수를 늘리고 싶다면:
  환경 변수로 조정 가능 (디버깅용)
  실전에서는 안 권장 — blocking의 진짜 해결 아님
  
blocking이 불가피하면:
  Task.detached로 별도 컨텍스트
  DispatchQueue.global()로 명시적 격리
  결과는 withCheckedContinuation으로 받기
```

---

## 📌 핵심 정리

```
협력적 풀의 정의
  워커 수 = 활성 코어 수 (고정)
  모든 Task가 이 풀에서 실행
  blocking 호출이 있으면 풀 마비
  "협력적" — 사용자가 양보해야 작동

회피해야 할 blocking
  Thread.sleep → Task.sleep
  동기 IO → async IO
  Semaphore.wait → actor / AsyncStream
  NSLock → actor
  CPU 무한 루프 → Task.yield 주기적

yield vs sleep vs checkCancellation
  yield: 다른 Task에게 워커 양보 (즉시 재개 가능)
  sleep: 시간만큼 일시정지 (타이머 등록)
  checkCancellation: 취소 검사 (양보 X)

메인 액터는 풀 외부
  메인 스레드의 RunLoop에서 처리
  협력적 풀 마비와 무관
  단 메인 스레드 자체가 잠기면 UI 멈춤

work stealing
  워커가 자기 큐 비면 다른 워커 큐에서 steal
  부하 분산 자동

Task 생성 비용
  ~수 μs (DispatchQueue와 비슷)
  ~수백 B 메모리
  수만 Task 동시 가능

다음 챕터 예고
  06 → async let과 병렬 실행
  (Chapter 3) → 구조적 동시성
```

---

## 🤔 생각해볼 문제

**Q1.** "협력적 풀의 워커 수가 *동적 확장 안 됨*"이 의도된 설계 결정이라고 했다. 이 결정의 *비용*은 무엇인가? 만약 동적 확장을 했다면 어떤 *함정*이 생겼을까?

**Q2.** Task.detached가 협력적 풀과 *어떻게 다른* 컨텍스트인지, 그리고 detached가 blocking 회피의 진짜 해답이 *아닌* 이유는?

**Q3.** 메인 스레드에서 무거운 CPU 작업을 해야 할 때 (블로킹 회피) 어떻게 처리하는가? 코드 예제로 보여라.

> 💡 **해설**
>
> **Q1.** *비용*: (a) **잠금 무자비** — 한 줄의 blocking이 전체 풀을 마비시킬 수 있어 코드 리뷰 부담이 큼. (b) **레거시 호환 어려움** — blocking IO를 쓰는 C/ObjC 라이브러리 호출이 위험. (c) **부하 적응성 부족** — CPU 작업이 IO 작업으로 바뀌어도 워커 수가 그대로. *만약 동적 확장을 했다면*: 처음에는 문제 해결처럼 보이지만 *blocking을 허용하는 신호*가 되어 사용자가 안일해진다. 결국 GCD처럼 워커 수가 폭증하고 스레드 한계에 도달. 더 나쁜 점: 협력적 풀의 핵심 이점인 "context switch가 거의 무료"가 사라짐 — 워커 수가 코어 수를 넘으면 OS preemption 비용이 다시 등장. Swift 팀의 선택은 *압박을 통한 좋은 코드 강제*다. 단점은 학습 곡선과 마이그레이션 비용, 장점은 효율과 명료함.
>
> **Q2.** Task.detached: 새 Task를 만들지만 *여전히 협력적 풀의 워커에서 실행*된다. 차이는 (a) **부모 Task와 분리** — 우선순위·취소·local value를 상속받지 않음. (b) **격리 상속 안 함** — caller의 actor 격리를 끊고 nonisolated로 시작. (c) **수명이 호출 스코프와 무관** — 부모가 cancel/destroy되어도 detached는 계속. 하지만 *blocking 회피*는 아님. detached 안에서 Thread.sleep을 부르면 여전히 협력적 풀의 워커를 잠근다. 진짜 해답은: (1) **async API 사용** (대부분의 경우 충분), (2) **DispatchQueue.global()로 명시적 격리** + withCheckedContinuation으로 결과 받기, (3) **별도 ExecutorService** (커스텀 dispatcher 구현). detached는 "부모와 분리된 Task"의 의미일 뿐, 풀 자체를 옮기지 않는다.
>
> **Q3.** 메인 스레드 CPU 작업은 항상 *백그라운드로 옮겨야* 한다. 메인 스레드에서 직접 무거운 계산을 하면 UI가 16ms 안에 응답 못해 프레임 드롭.
> ```swift
> @MainActor
> class ImageProcessor {
>     func process() async -> UIImage {
>         // 메인 액터 컨텍스트
>         let input = self.sourceImage  // 메인에서 안전하게 접근
>         
>         // 무거운 작업은 nonisolated 함수로 분리 → 백그라운드 실행
>         let result = await Self.heavyProcess(input)
>         
>         return result  // 메인 액터로 자동 hop back
>     }
>     
>     nonisolated static func heavyProcess(_ img: UIImage) async -> UIImage {
>         // 협력적 풀에서 실행 (메인 외부)
>         var x = 0
>         for i in 1...1_000_000 { x += i }
>         _ = x
>         return img.applyingFilter(.gaussianBlur)
>     }
> }
> ```
> 핵심: (a) **nonisolated**로 표시해 메인 액터에서 벗어남. (b) **static 또는 별도 actor**로 결정적 격리. (c) 매우 무거운 CPU는 **Task.detached + Dispatchers.global()**로 더 격리. (d) 메인 액터 hop 비용이 신경 쓰이면 결과를 모아 한 번에 메인으로 반영. 또 작업을 *yield로 쪼개기*: `for i in 1...1_000_000 { ...; if i % 1000 == 0 { await Task.yield() } }` — 메인 액터 안에서라도 yield하면 UI 이벤트가 처리될 시간이 생김.

---

<div align="center">

**[⬅️ 이전: continuation](./04-continuation.md)** | **[🏠 홈으로](../README.md)** | **[다음: async let과 병렬 ➡️](./06-async-let.md)**

</div>
