# Task — 작업의 단위, 생성, 그리고 unstructured Task의 위험

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Task` 타입은 정확히 무엇을 표현하는가?
- `Task { }`와 `Task.detached { }`의 차이는 무엇인가?
- 부모로부터 상속되는 것 5가지 (priority, locals, executor, ...)
- unstructured Task가 적합한 시나리오는?
- unstructured Task가 일으키는 4가지 실전 사고는?

---

## 🔍 왜 이게 존재하는가

### 동기 함수에서 비동기 세계로 들어가는 입구

```swift
// 동기 함수에서 async 호출은 불가능
func buttonPressed() {
    let user = await fetchUser()  // ❌ 동기 함수
}

// Task가 다리 역할 — 비동기 컨텍스트 생성
func buttonPressed() {
    Task {
        let user = await fetchUser()   // ✅ 자유롭게 await
        await MainActor.run { showUser(user) }
    }
}

// Task의 역할:
//   [1] 동기 → async 진입점
//   [2] 비동기 작업의 핸들 (결과 await, cancel)
//   [3] 우선순위/격리/local 상속의 단위
```

### 두 종류의 Task

```
[A] Task { ... }  (structured-attached)
  - 현재 컨텍스트의 우선순위/격리/locals 상속
  - 부모 트리에 *완전히 등록되지는 않음* (실제로는 unstructured)
  - 그러나 현재 actor 격리에서 시작 (호출 위치의 격리)

[B] Task.detached { ... }
  - 모든 상속 끊음 (priority/locals/격리 default)
  - 완전히 독립된 root Task
  - 강력하지만 보통 *피해야* 함

주의: 둘 다 *기술적으로 unstructured*다.
  async let / TaskGroup만이 *구조적*.
  Task { }는 격리/locals를 상속하지만 부모-자식 트리에는 등록 안 됨.
```

---

## 😱 잘못된 이해

### Before: "Task { }는 구조적 동시성이다"

```swift
// ❌ 잘못된 이해
func parent() async {
    Task {
        await childWork()   // "이건 구조적 자식"
    }
}

// ✅ 실제:
// Task { }는 unstructured.
// parent()가 종료되어도 Task의 작업은 계속.
// parent cancel되어도 Task는 *상속 받은 cancel 상태*는 인지하나
// 자동 cleanup의 보장은 없음.
//
// 구조적이 되려면:
//   async let / withTaskGroup / actor 메서드 호출
```

### Before: "Task.detached가 더 가벼우니까 항상 detached"

```swift
// ❌ 잘못된 이해
Task.detached { await work() }
// "상속 안 받으니 더 빠름"

// ✅ 실제:
// 생성 비용은 거의 같다.
// 차이는 *상속의 의미*:
//   Task { }: 현재 actor 격리 상속 — 안전
//   Task.detached: 격리 끊음 — 데이터 레이스 위험 ↑
//
// 정당한 detached 사용은 매우 드물다.
// 99% 케이스는 Task { }가 안전한 선택.
```

### Before: "Task의 결과는 await하지 않아도 된다"

```swift
// ❌ 잘못된 이해
func handler() {
    Task { await uploadFile() }
    // "fire and forget — 신경 안 써도 됨"
}

// ✅ 실제:
// Task의 결과를 await 안 하면 *throw가 silent*.
// uploadFile이 실패해도 누구도 모름.
// 또 Task가 살아있는 동안 self 캡처 → 누수.
//
// 권장:
//   결과/에러를 어딘가에서 처리해야 함 (Task에 cancel 가능 보존, 또는 .result 검사)
```

---

## ✨ 올바른 이해와 패턴

### After: 상속의 5가지

```
Task { } 사용 시 현재 컨텍스트에서 상속되는 것:

[1] Priority — 호출자 priority
[2] Actor isolation — 호출자가 @MainActor면 자식도 @MainActor에서 시작
[3] Task local values — 모든 @TaskLocal 변수
[4] Executor — 현재 executor (격리에 따라)
[5] Cancellation 신호 — 부모 cancel 시 자식도 isCancelled 보임
    (단 자동 전파는 *부분적* — 명시적 검사 필요)

Task.detached { } 사용 시:
  모두 default 값
  Priority: .medium
  격리: nonisolated
  Locals: 비어있음
  완전히 독립
```

### After: Task 사용 패턴

```swift
// [패턴 1] 이벤트 핸들러에서 async 호출
@MainActor
class VC: UIViewController {
    @IBAction func tapped() {
        Task {
            // @MainActor 격리 상속
            let data = try await fetchData()
            label.text = data
        }
    }
}

// [패턴 2] cancel 가능한 작업
class Loader {
    private var task: Task<Void, Never>?
    
    func start() {
        task = Task {
            await work()
        }
    }
    
    func cancel() {
        task?.cancel()
        task = nil
    }
}

// [패턴 3] 결과 받기
let t = Task<String, Error> {
    try await fetchUser()
}
let user = try await t.value  // 결과 await

// [패턴 4] detached — 격리 끊기 (드물게)
Task.detached(priority: .background) {
    // 메인 액터 격리에서 호출되었지만 백그라운드로
    await heavyWork()
}
```

### After: unstructured Task의 4가지 실전 사고

```
[사고 1] self capture로 ViewController 누수
  func tapped() {
      Task {
          let r = await fetch()
          self.update(r)   // self를 60초 동안 retain
      }
  }
  → 화면이 dismiss되어도 self 살아있어 메모리/CPU 낭비

[사고 2] 실패가 silent
  Task { try await upload() }
  → upload가 throw → 아무도 모름 → 사용자 데이터 손실

[사고 3] cancel 전파 누락
  let t = Task { await longWork() }
  // 어딘가에서 t.cancel() 호출 빠뜨림 → 작업 계속

[사고 4] 우선순위 역전
  // 메인 액터에서
  Task.detached {  // detached → priority default(.medium)
      await veryUrgentWork()   // 메인 액터의 priority 못 상속
  }
  → 백그라운드 큐에 묻혀서 늦게 실행
```

---

## 🔬 내부 동작 원리

### 1. Task 객체의 구조

```
Task<Success, Failure> 객체:
  ┌──────────────────────────┐
  │  내부 UnownedJob 포인터    │
  │  → Job 객체 (실제 작업)    │
  ├──────────────────────────┤
  │  실제 메서드: value, cancel│
  └──────────────────────────┘

Job 객체:
  ┌──────────────────────────┐
  │  메타데이터               │
  │  - task ID               │
  │  - priority              │
  │  - cancellation flag     │
  ├──────────────────────────┤
  │  task local values       │
  ├──────────────────────────┤
  │  사용자 함수 (closure)    │
  ├──────────────────────────┤
  │  Result / Error          │
  ├──────────────────────────┤
  │  result continuations   │
  │  (.value를 await하는 사람) │
  └──────────────────────────┘
```

### 2. Task { } 생성 시 흐름

```
Task { closure }
  ↓
[1] 현재 컨텍스트 정보 수집
   - priority = currentTask?.priority ?? .medium
   - locals = currentTask?.locals (복사)
   - executor = currentExecutor
[2] Job 객체 할당 (heap)
[3] closure를 Job에 저장
[4] Job을 executor의 큐에 enqueue
[5] Task<S, F> 객체 반환 (사용자가 cancel/value용)

reading .value:
  [a] continuation 등록
  [b] Job 완료 시 continuation에 결과 전달
```

### 3. Task.detached의 차이

```
Task.detached { closure }
  ↓
[1] 현재 컨텍스트 *무시*
   - priority = .medium (인자로 변경 가능)
   - locals = 빈 dict
   - executor = global default executor
[2] Job 객체 할당
[3] 격리 없음으로 시작
[4] enqueue

→ 부모와 *완전 독립*
→ 우선순위/격리/locals 상속 끊음
```

### 4. Task value 접근

```swift
let t = Task { computation() }
let r = await t.value
```

```
동작:
  [1] t.value 호출 시 Job 상태 검사
  [2] 이미 완료 → 즉시 결과
  [3] 아직 진행 중 → continuation 등록 후 suspend
  [4] Job 완료 시 등록된 continuation resume
```

### 5. cancel의 전달

```
t.cancel():
  [1] Job의 cancellation flag = true
  [2] withTaskCancellationHandler의 onCancel 즉시 실행
  [3] 다음 suspend point에서 Task.isCancelled 또는
       try Task.checkCancellation()로 인지

특이점:
  Task { }로 만든 자식은 *부모 트리에 등록되지 않음*
  → 부모 cancel이 자동으로 자식 cancel하지 *않음*
  → 명시적으로 t.cancel() 호출하거나
  → withTaskCancellationHandler로 외부 시스템 신호
```

---

## 💻 실험으로 확인하기

### 실험 1: Task { } 격리 상속

```swift
@MainActor
class Foo {
    func start() {
        Task {
            // 메인 액터 격리 상속
            print(Thread.isMainThread)  // true
        }
    }
}
```

### 실험 2: Task.detached vs Task { }

```swift
@MainActor
class Bar {
    func start() {
        Task {
            print("structured: main? \(Thread.isMainThread)")  // true
        }
        Task.detached {
            print("detached: main? \(Thread.isMainThread)")    // false
        }
    }
}
```

### 실험 3: 부모 cancel이 자동 전파 안 됨

```swift
func parent() async {
    let unstructured = Task {
        do {
            try await Task.sleep(for: .seconds(5))
            print("unstructured finished")
        } catch {
            print("unstructured cancelled")
        }
    }
    
    try? await Task.sleep(for: .milliseconds(100))
    // parent 종료 — unstructured 계속
    
    // 자동 cleanup 보장 X — 명시적 처리 필요:
    // unstructured.cancel()  ← 이렇게 명시
}

let t = Task { await parent() }
try? await Task.sleep(for: .milliseconds(50))
t.cancel()
try? await Task.sleep(for: .seconds(6))
// 출력: unstructured finished
// → parent의 cancel이 unstructured에 전달 안 됨 (부분적)
```

### 실험 4: Task local 상속

```swift
enum Ctx {
    @TaskLocal static var traceId: String = "none"
}

func work() async {
    print("traceId: \(Ctx.traceId)")
}

await Ctx.$traceId.withValue("trace-1") {
    Task {
        await work()   // "trace-1" — Task { }는 상속
    }
    Task.detached {
        await work()   // "none" — detached는 상속 X
    }
    try? await Task.sleep(for: .milliseconds(100))
}
```

### 실험 5: 결과 await

```swift
func compute() async -> Int {
    try? await Task.sleep(for: .milliseconds(100))
    return 42
}

let t = Task { await compute() }
let r = await t.value
print(r)  // 42

// throws Task
let t2 = Task<Int, Error> {
    try await mayFail()
}
do { print(try await t2.value) }
catch { print("err \(error)") }
```

---

## 📊 측정

### Task 생성 비용

```
오퍼레이션         단일 호출
Task { }          ~3~8 μs
Task.detached     ~3~8 μs (거의 같음)
함수 호출 (sync)   ~10 ns

→ Task는 ~수백 배 비싸지만 절대값은 작음
→ 1만 Task 생성 ~30~80 ms
→ hot path가 아니면 무시 가능
```

### Task 메모리

```
Job 객체: ~수백 B
+ locals (있을 시): 변동
+ closure capture: 변동

기본 Task ~수백 B
1만 Task ~수 MB
```

### value await 비용

```
이미 완료된 Task.value: ~수십 ns
아직 진행 중 Task.value: continuation 비용 (~100~500 ns) + IO 대기
```

---

## 🤔 트레이드오프

```
Task { } 사용:
  ✅ 동기 → async 진입점
  ✅ 격리/locals/priority 상속 (안전)
  ✅ cancel 가능 (명시적)
  ❌ unstructured — 누수 위험
  ❌ self capture 시 retain cycle

Task.detached:
  ✅ 모든 상속 끊음 (완전 독립)
  ✅ priority 명시 설정
  ❌ 격리 끊음 → 데이터 레이스 위험
  ❌ 거의 항상 잘못된 선택

권장 가이드:
  - 이벤트 핸들러 → Task { } (격리 상속)
  - 백그라운드 prefetch → Task { } (상속 유지)
  - 메인 액터에서 무거운 백그라운드 작업 → Task.detached + 명시적 priority
  - 결과를 *반드시* 처리 → async let / TaskGroup (구조적)

위험 시그널:
  - Task { } 안에 self.* 사용 + cancel 처리 없음 → 누수 가능성
  - Task.detached 안에 격리된 객체 직접 접근 → 데이터 레이스
  - Task의 .value를 누구도 await 안 함 → silent failure
```

---

## 📌 핵심 정리

```
Task = 비동기 작업의 단위 + 핸들

두 종류
  Task { } — 격리/locals/priority 상속 (unstructured but inherits)
  Task.detached — 모두 끊음 (완전 독립)

생성 시 비용
  ~수 μs, ~수백 B 메모리
  hot path 아니면 무시

상속되는 5가지 (Task { }만)
  priority, isolation, locals, executor, cancellation 신호

unstructured의 위험
  [1] self capture로 누수
  [2] silent failure (에러 미처리)
  [3] cancel 누락
  [4] 우선순위 역전 (특히 detached)

언제 Task { }
  이벤트 핸들러
  동기 → async 진입
  명시적 수명 관리

언제 Task.detached
  거의 안 씀
  명시적 priority + 완전 독립 필요시만

언제 구조적 (async let / TaskGroup)
  결과를 부모 함수에서 사용
  부모 종료 시 자동 정리 필요

다음 챕터 예고
  03 → TaskGroup
  04 → 취소
  05 → 취소 전파
  06 → 우선순위와 QoS
```

---

## 🤔 생각해볼 문제

**Q1.** "Task { }는 unstructured지만 격리를 상속하니까 충분히 안전하다"는 주장에 어떻게 반박하는가?

**Q2.** Task.detached가 정당화되는 *유일한* 시나리오를 들어보라.

**Q3.** ViewController에서 `Task { ... self.update() }` 패턴이 메모리 누수를 만드는 정확한 메커니즘과 회피법은?

> 💡 **해설**
>
> **Q1.** 격리 상속이 *데이터 레이스 방지* 측면에선 안전을 더해주지만 unstructured의 핵심 문제는 *수명 관리*다. 격리는 *어디서 실행될지*를 정하지만 *언제 끝날지*를 정하지 않는다. Task { } 안의 작업은 부모 함수가 종료해도 계속 진행되고, 그 동안 (a) self/closure capture가 ARC retain을 유지해 *메모리 누수*. (b) Task가 완료된 결과/에러를 *아무도 처리 안 함* — silent failure. (c) 화면 라이프사이클을 넘어 계속 진행되며 *사용자가 보지 않는 상태에 결과를 쓰려 함* — 정합성 깨짐. (d) 시스템 자원(네트워크 연결, 파일 핸들)을 점유한 채 *cleanup 보장 없음*. 격리는 *공간*적 안전, 구조는 *시간*적 안전. 둘 다 있어야 진짜 안전. async let / TaskGroup이 둘 다 보장.
>
> **Q2.** 정당한 detached 시나리오: **메인 액터로부터 호출된 무거운 백그라운드 작업** + **완전히 독립된 라이프사이클**. 예: 앱 시작 시 로그 collector를 백그라운드에서 영원히 돌리고 싶은 경우.
> ```swift
> @MainActor
> class AppDelegate {
>     func didFinishLaunching() {
>         Task.detached(priority: .background) {
>             await LogCollector.shared.runForever()
>         }
>         // 메인 액터 격리에서 백그라운드로 완전히 분리
>     }
> }
> ```
> 또는 **분리된 모듈의 entry point**: 라이브러리 내부에서 다른 라이브러리의 콜백을 받아 자체 컨텍스트 시작. 그러나 이런 경우조차도 *오랜 시간 살아있는 detached*는 cleanup 책임을 명시적으로 가져야 한다. 즉 Task<...>를 보존하고 앱 종료 시 cancel. 대부분의 케이스는 Task { }가 충분.
>
> **Q3.** 메커니즘: ViewController가 `Task { let r = await fetch(); self.label.text = r }`를 호출. 이 Task는 unstructured — VC가 dismiss되어도 살아있다. Task의 closure는 `self`를 *강한 참조*로 캡처 → VC는 ARC retain count가 증가해 deinit 안 됨. fetch가 60초 걸리면 VC는 60초 동안 메모리에 남는다. 더 나쁜 점: 그 사이 사용자가 같은 화면을 여러 번 열고 닫으면 VC 인스턴스가 *겹쳐서 살아있음*. 회피법: (a) **weak self 명시**:
> ```swift
> Task { [weak self] in
>     guard let self else { return }
>     let r = await fetch()
>     self.label.text = r
> }
> ```
> (b) **Task 핸들 보존 + dismiss 시 cancel**:
> ```swift
> var currentTask: Task<Void, Never>?
> override func viewWillDisappear(_ animated: Bool) {
>     super.viewWillDisappear(animated)
>     currentTask?.cancel()
> }
> ```
> (c) **자식 작업을 *명시적 구조적 스코프*에 묶기**: ViewController의 lifecycle을 actor로 모델링하고 그 안의 async let / TaskGroup으로 작업 정리. 가장 깔끔한 패턴은 (b) + (a) 결합. weak self만으로는 작업이 끝까지 진행되며 자원 소모, cancel을 명시해야 진정한 정리.

---

<div align="center">

**[⬅️ 이전: 구조적 동시성](./01-structured-concurrency.md)** | **[🏠 홈으로](../README.md)** | **[다음: TaskGroup ➡️](./03-task-group.md)**

</div>
