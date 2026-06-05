# 구조적 동시성 — 작업이 스코프에 묶이는 부모-자식 트리

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "구조적 동시성(structured concurrency)"이 정확히 무엇인가?
- "작업 트리(task tree)"는 메모리 안의 무엇인가?
- "누수 0(no leak)"이 보장되는 이유는?
- Kotlin의 `coroutineScope`와 Swift의 어떤 구문이 동형인가?
- 구조적 동시성이 unstructured Task보다 우월한 4가지 보장은?

---

## 🔍 왜 이게 존재하는가

### 문제: GCD의 비구조적 동시성이 만든 4가지 위험

```swift
// GCD 시대의 흔한 패턴
func loadData() {
    DispatchQueue.global().async {
        let d = fetchData()
        DispatchQueue.main.async {
            self.update(d)
        }
    }
}

// 발견되는 위험:
// [1] 누수 — loadData를 호출한 스코프가 끝나도 작업은 계속
//     화면이 닫혀도 백그라운드 작업이 살아있고 결과를 self에 전달 시도
// [2] 취소 불가 — 시작한 작업을 멈출 방법 없음
//     명시적 cancellable 토큰을 만들어 다녀야
// [3] 자원 누수 — 작업이 끝났는지 알 수 없음
//     완료 콜백 또는 외부 관찰자 없으면 깜깜이
// [4] 에러 전파 모호 — fetchData가 실패하면? self는 어떻게 알까
//     completion handler 없으면 silent fail
```

### 구조적 동시성의 약속

```
구조적 동시성:
  "비동기 작업의 수명은 코드 스코프의 수명을 넘지 않는다"

구체적으로:
  [1] 함수 스코프 안에서 시작된 자식 Task는
       함수 종료 전에 *반드시* 완료/cancel된다 (컴파일러 강제)
  [2] 부모가 cancel되면 자식도 cancel
  [3] 자식이 throw하면 부모도 throw (다른 자식 cancel + cleanup)
  [4] 부모 종료 시 모든 자식이 정리됨 — 누수 0

도구:
  - async let → 정적 N개 자식 (Ch2-06)
  - withTaskGroup → 동적 자식 (Ch3-03)
  - actor 메서드 호출 → 구조적 자식 (격리 안에서)
```

---

## 😱 잘못된 이해

### Before: "Task { } 안에서 만든 모든 작업이 구조적"

```swift
// ❌ 잘못된 이해
Task {
    Task { await childWork() }  // "이것도 자식 Task니까 구조적"
}

// ✅ 실제:
// 안쪽의 Task { }는 *unstructured*다.
// 바깥 Task가 cancel되어도 안쪽 Task는 계속 진행.
// 구조적 자식이 되려면 async let, TaskGroup, 또는 actor 호출.
```

### Before: "구조적 동시성은 단지 코드 스타일이다"

```swift
// ❌ 잘못된 이해
// "취소를 잘 처리하면 unstructured도 같은 거 아닌가?"

// ✅ 실제:
// 구조적이라는 건 *컴파일러가 검증*한다는 의미다.
// async let 미사용/미await를 잡고
// 자식 누수 가능성을 잡고
// throws 전파 경로를 검증한다.
// 수동 cancel 코드는 사람이 빼먹을 수 있지만, 구조적은 빠질 수 없다.
```

### Before: "구조적 동시성은 Swift만의 것이다"

```swift
// ❌ 잘못된 이해

// ✅ 실제:
// Kotlin의 coroutineScope, supervisorScope
// Trio (Python)의 nursery
// Go의 errgroup (라이브러리)
// 모두 같은 패러다임 — "스코프가 자식 수명의 상한"
// Swift Concurrency는 이를 *언어 차원*에 통합한 것.
```

---

## ✨ 올바른 이해와 패턴

### After: 작업 트리의 구조

```
실행 중인 시스템의 Task 그래프:

  root Task (사용자가 Task { } 또는 main으로 시작)
    │
    ├── 자식 Task A (async let 또는 TaskGroup.addTask)
    │     ├── 손주 Task A1
    │     └── 손주 Task A2
    │
    ├── 자식 Task B
    │     └── 손주 Task B1
    │
    └── 자식 Task C

규칙:
  [1] 부모 cancel → 모든 후손 cancel
  [2] 자식 throw → 형제 cancel + 부모 throw
  [3] 부모 종료 → 모든 자식 완료/cancel 후 종료
  [4] 자식 priority는 부모 priority의 max
  [5] Task local 값은 부모에서 자식으로 상속
```

### After: 구조적 보장 4가지

```
[1] 시각적 — 코드의 들여쓰기가 곧 수명
   async let x = work()
   ...
   _ = await x   // 여기까지 자식 살아있음
   // 함수 종료 = 자식 정리

[2] 컴파일러 검증 — await 누락 못 함
   async let x = work()
   return   // ❌ Compile error

[3] 자동 cancel 전파 — 손으로 전달 안 함
   부모 cancel → 자식 자동

[4] 자동 cleanup — finally/defer 불필요
   부모 throw → 자식 cleanup
```

### After: Kotlin coroutineScope와의 동형

```kotlin
// Kotlin
suspend fun loadProfile() = coroutineScope {
    val user = async { fetchUser() }
    val orders = async { fetchOrders() }
    Profile(user.await(), orders.await())
}
```

```swift
// Swift — 같은 의미
func loadProfile() async throws -> Profile {
    async let user = fetchUser()
    async let orders = fetchOrders()
    return try await Profile(user: user, orders: orders)
}
```

```
공통:
  - 스코프(coroutineScope { } vs async 함수 본문)가 자식 수명의 상한
  - 자식이 throw하면 형제 cancel + 부모 throw
  - 모든 자식이 완료/cancel되어야 스코프 종료
  - 부모 cancel 시 자식 전파
```

---

## 🔬 내부 동작 원리

### 1. Task 트리의 메모리 표현

```
각 Task 객체:
  ┌───────────────────────────┐
  │  Task 메타데이터           │
  │  ├─ Task ID                │
  │  ├─ priority               │
  │  ├─ cancellation flag      │
  │  ├─ parent Task (weak)     │
  │  ├─ children Task list     │
  │  ├─ task local values     │
  │  └─ continuation (현재)    │
  ├───────────────────────────┤
  │  사용자 함수의 상태 객체    │
  │  (suspend 시 보존된 변수)  │
  └───────────────────────────┘

자식 생성 시:
  parent.children.append(self)
  
자식 완료 시:
  parent.children.remove(self)
  
부모 종료 시점에 children이 비어있어야 함
  안 비었으면 *대기*(autoawait)
```

### 2. async let의 트리 등록

```
함수 본문에서:
  async let x = fetchA()

컴파일러 코드 (개념):
  let currentTask = swift_task_currentTask()
  let childTask = Task.start(
      operation: { try await fetchA() },
      parent: currentTask,
      priority: currentTask.priority,
      taskLocalValues: currentTask.taskLocalValues
  )
  currentTask.children.append(childTask)
  // x는 childTask의 result를 가리키는 핸들
```

### 3. cancel 전파

```
부모 Task의 cancel:
  Task.cancel() 또는 외부에서 cancel
    ↓
  [1] 부모의 cancellation flag = true
  [2] 부모의 모든 자식에 .cancel() 호출 (재귀)
  [3] 자식들은 다음 suspend point에서 검사
  [4] withTaskCancellationHandler의 onCancel이 즉시 호출
  [5] 외부 IO (URLSession 등)에 cancel 신호

전파 속도:
  현재 suspend point에 닿을 때까지 즉시 멈추지 X
  Task.checkCancellation() 명시적 검사 시 throw
  Task.isCancelled로 폴링 가능
```

### 4. throw 전파

```
자식 Task의 throw:
  child throws
    ↓
  [1] 부모에게 에러 전파 표시
  [2] 부모의 다른 자식들에게 cancel 신호
  [3] 부모 함수의 await 지점에서 throw 발생
  [4] 부모 함수의 catch 또는 다음 await로 전파

타이밍:
  자식이 throw한 시점에 *즉시* 다른 자식 cancel 시작
  부모는 throw된 await 지점까지 도달해야 catch
```

### 5. Task local의 상속

```swift
@TaskLocal static var requestId: String = "unknown"

func handle() async {
    await SomeActor.shared.$requestId.withValue("req-123") {
        // 이 안의 모든 자식 Task가 requestId = "req-123" 상속
        async let a = work()  // a에서 requestId 읽으면 "req-123"
        async let b = work()  // b도 같음
        _ = try await (a, b)
    }
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 부모 cancel 자동 전파

```swift
func child(_ name: String) async {
    do {
        try await Task.sleep(for: .seconds(10))
        print("\(name) completed")
    } catch {
        print("\(name) cancelled")
    }
}

func parent() async {
    async let a = child("A")
    async let b = child("B")
    async let c = child("C")
    _ = await (a, b, c)
}

let task = Task { await parent() }
try? await Task.sleep(for: .milliseconds(100))
task.cancel()
// 100ms 후 task.cancel() 호출
// 출력: A cancelled, B cancelled, C cancelled
// → 세 자식 모두 자동 cancel
```

### 실험 2: 한 자식 throw로 다른 자식 cancel

```swift
enum E: Error { case boom }

func fast() async throws -> Int {
    try await Task.sleep(for: .milliseconds(100))
    throw E.boom
}

func slow(_ n: Int) async -> Int {
    do {
        try await Task.sleep(for: .seconds(10))
        return n
    } catch {
        print("slow cancelled")
        return -1
    }
}

func parent() async throws {
    async let a: Int = fast()       // 100ms 후 throw
    async let b: Int = slow(1)       // 10초 작업 — cancel될 것
    async let c: Int = slow(2)
    let _ = try await (a, b, c)
}

do { try await parent() }
catch { print("caught \(error)") }
// 출력:
// slow cancelled
// slow cancelled
// caught E.boom
// → fast의 throw로 slow 두 개 cancel
```

### 실험 3: unstructured Task는 cancel 전파 안 함

```swift
func parent() async {
    let unstructured = Task {
        do {
            try await Task.sleep(for: .seconds(10))
            print("unstructured finished")
        } catch {
            print("unstructured cancelled")
        }
    }
    
    try? await Task.sleep(for: .milliseconds(100))
    // parent 종료 — unstructured는 계속 진행
    _ = unstructured  // 살아있음
}

let t = Task { await parent() }
try? await Task.sleep(for: .milliseconds(50))
t.cancel()
try? await Task.sleep(for: .seconds(11))
// 출력: unstructured finished
// → parent cancel에도 unstructured는 살아남음
```

### 실험 4: 함수 종료 전 자식 완료 대기

```swift
func parent() async {
    async let x = slowWork()
    // x를 await 안 하고 함수 종료하려고 하면 컴파일 에러
    _ = await x   // 명시적 await
}

// 컴파일러가 자식 누수를 막아준다
```

### 실험 5: Task local 상속

```swift
enum Context {
    @TaskLocal static var userId: String = "anonymous"
}

func childWork() async -> String {
    return Context.userId
}

func parent() async {
    await Context.$userId.withValue("alice") {
        async let result = childWork()
        let v = await result
        print("child got: \(v)")   // "alice"
    }
}

await parent()
```

---

## 📊 측정

### Task 트리 메모리 비용

```
부모 + 자식 N개:
  부모 객체: ~수백 B
  각 자식: ~수백 B
  부모.children 리스트: ~수십 B + 자식 수 × 8B 포인터

총 메모리:
  부모(500B) + 자식 10개(500B each) + 리스트(50B + 80B) = ~5.6 KB
  → 일반적인 비동기 그래프는 KB 단위
```

### cancel 전파 지연

```
부모 cancel → 자식이 인지하는 시점:
  - 자식의 다음 suspend point: ~수~수십 ms
  - withTaskCancellationHandler 등록 시: 즉시
  - try Task.checkCancellation()이 빈번하면: 거의 즉시

→ 협력적 cancel — 자식 코드의 협력이 필요
```

### throw 전파 vs 수동 cancel

```
async let 3개 중 1개 throw 시:
  다른 2개 자동 cancel: ~수십 ms 후
  
GCD에서 같은 시나리오 수동 구현:
  명시적 cancel token 전달 + 검사 코드
  ~수십 줄, 휴먼 에러 가능

→ 구조적이 *코드 양 + 안전성* 둘 다 우월
```

---

## 🤔 트레이드오프

```
구조적 동시성의 이점:
  ✅ 누수 0 보장 (컴파일러)
  ✅ 자동 cancel/throw 전파
  ✅ Task local 자동 상속
  ✅ 우선순위 자동 상속
  ✅ 시각적 명료성 (들여쓰기 = 수명)
  ❌ 함수 스코프 밖으로 못 나감 (의도된 제약)
  ❌ "fire-and-forget"이 어려움 (의도된 제약)

언제 unstructured (Task { })가 필요한가:
  - 이벤트 핸들러 (UIControl.addAction → 새 Task 시작)
  - 백그라운드 prefetch (실패해도 무관)
  - 외부 시스템과의 통합 (HTTP 서버의 request handler)
  - 화면 라이프사이클 외부의 작업

언제 절대 unstructured 쓰지 말 것:
  - 부모 함수의 결과에 영향을 주는 작업
  - 부모 종료 후에도 필요한 cleanup이 있는 작업
  - 우선순위/Task local 상속이 필요한 작업

성능:
  구조적 vs unstructured 비용 차이: 거의 무시 가능
  주요 비용: 트리 관리 (자식 등록/해제)
  대규모 자식 그래프(수만 개)에선 측정 가능
```

---

## 📌 핵심 정리

```
구조적 동시성 = "자식 수명 ≤ 부모 스코프 수명"

4가지 보장
  [1] 자식이 부모 종료 전에 완료/cancel (컴파일러)
  [2] 부모 cancel → 자식 cancel (자동)
  [3] 자식 throw → 형제 cancel + 부모 throw (자동)
  [4] Task local/priority 자동 상속

Task 트리
  부모 Task가 자식 리스트 보유
  cancel은 트리를 따라 전파
  부모 종료 시 모든 자식 정리

구조적 자식의 3가지 방법
  async let — 정적 N개
  withTaskGroup — 동적 N개
  actor 메서드 호출 — 격리 안에서 자연스럽게

unstructured 자식
  Task { } 또는 Task.detached
  부모 트리에서 분리
  명시적 cancel/wait 필요

Kotlin 동형
  coroutineScope { } ↔ async 함수 본문
  supervisorScope { } ↔ withTaskGroup의 부분 실패 처리

다음 챕터 예고
  02 → Task의 정체 + unstructured의 위험
  03 → TaskGroup
  04~05 → 취소와 전파
  06 → 우선순위와 QoS
```

---

## 🤔 생각해볼 문제

**Q1.** Kotlin의 `coroutineScope`와 Swift의 async 함수 본문이 동형이라고 했다. 동형이지만 *문법적으로* 어떻게 다르며 그 차이가 만드는 사용 패턴의 차이는?

**Q2.** GCD 코드를 구조적 동시성으로 마이그레이션할 때 *가장 위험한* 패턴은? 그것을 안전하게 옮기는 방법은?

**Q3.** "구조적 동시성은 코드 스타일이다"라는 주장에 어떻게 반박하는가? 컴파일러 강제가 *추가로* 보장하는 것은?

> 💡 **해설**
>
> **Q1.** Kotlin: `suspend fun foo() = coroutineScope { ... }` — *명시적으로* coroutineScope 블록을 만든다. 즉 함수 본문 전체가 아니라 *블록 안*만 구조적 스코프. 한 함수 안에 여러 coroutineScope 블록을 만들 수 있고, 블록 끝에서 자식 모두 완료를 기다린다. Swift: async 함수 본문 *전체*가 구조적 스코프. 별도 블록 구문이 없고 자식은 함수 종료까지 살아있다. 사용 패턴 차이: (a) Kotlin은 *함수 안에서 부분적 동시 영역*을 만들기 쉬움 — coroutineScope 블록 안에서만 자식 동시, 블록 종료 후 다음 작업. Swift도 가능하지만 함수를 쪼개거나 `await withTaskGroup { ... }` 같은 블록 구문을 명시적으로 사용. (b) Swift는 *함수 단위*로 동시성 스코프가 잡혀서 함수가 작아지는 경향 — 작은 함수 + async let. (c) Kotlin은 `supervisorScope`로 자식 실패 격리를 별도 표현. Swift는 TaskGroup의 try/catch 사용 패턴으로 비슷하게 표현. 본질은 같지만 *블록 vs 함수*라는 그라뉼래러티 차이가 작은 코드 스타일을 만든다.
>
> **Q2.** 가장 위험한 패턴: **delegate-based 작업 + 강한 self 참조**. 예시:
> ```swift
> // GCD/델리게이트 패턴 — 위험
> class DataLoader: URLSessionDelegate {
>     var pendingCompletion: ((Data) -> Void)?
>     
>     func load(completion: @escaping (Data) -> Void) {
>         pendingCompletion = completion
>         URLSession.shared.dataTask(with: url, delegate: self).resume()
>     }
> }
> ```
> 이 패턴이 위험한 이유: (a) 시작과 완료의 *소유 관계가 모호*. (b) 화면 닫힘 후에도 delegate 콜백이 도착해 dangling reference. (c) cancel 신호가 명확치 않음. *옮기는 방법*: (1) **withCheckedThrowingContinuation + withTaskCancellationHandler**로 1회용 콜백 변환 (Ch2-04 패턴 4). (2) 만약 *여러 이벤트*가 오는 패턴이면 **AsyncStream**으로 (Ch6-02). (3) 화면 라이프사이클에 묶인 작업이면 `@MainActor` 메서드 안의 `Task { }`로 시작 — 화면 dismiss 시 Task.cancel(). 핵심 원칙: *작업의 소유자가 명확*해야 함. 구조적 동시성에서 소유자 = 호출 스택 또는 명시적 Task 인스턴스.
>
> **Q3.** "코드 스타일"이라면 *사람이 따라야 할 규칙*이다. 컴파일러 강제가 추가로 보장하는 것: (a) **누락 불가능** — async let을 await 안 하면 컴파일 에러. 사람의 실수 봉쇄. (b) **throw 경로 검증** — try가 빠지면 컴파일 에러. (c) **격리 검사와 결합** — actor 격리 위반은 컴파일 에러. (d) **Sendable 강제** — 자식에 넘기는 값이 안전한지 컴파일 타임 검증. (e) **IDE 보조** — Xcode가 자식 trail을 그릴 수 있고, 디버거가 Task 트리를 시각화. (f) **호출자 디자인 안내** — 시그니처의 async/throws가 호출자에게 "이것은 일시정지 가능하고 실패 가능"이라는 *계약*. 만약 단지 스타일이었다면 PR 리뷰가 누락하면 끝. 컴파일러 강제는 *예외 없음*. 또 라이브러리 작성자가 안전한 API를 만들 수 있게 한다 — 사용자가 잘못 쓰면 컴파일 에러. 결국 컴파일러 강제 = *보장*, 코드 스타일 = *권장*. 안전성에서 차원이 다르다.

---

<div align="center">

**[⬅️ 이전: async let과 병렬](../async-await-internals/06-async-let.md)** | **[🏠 홈으로](../README.md)** | **[다음: Task ➡️](./02-task.md)**

</div>
