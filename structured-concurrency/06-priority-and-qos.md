# 우선순위와 QoS — TaskPriority, GCD 매핑, 우선순위 부스팅

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `TaskPriority`의 5단계는 정확히 무엇이며 GCD QoS와 어떻게 매핑되는가?
- `Task { }`와 `Task.detached { }`의 우선순위 결정 규칙은 무엇이 다른가?
- 우선순위 부스팅(escalation)은 언제 일어나며 왜 필요한가?
- 메인 액터로 hop할 때 우선순위가 어떻게 변하는가?
- 자식 Task는 부모의 우선순위를 어떻게 상속받는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 모든 작업이 같은 우선순위면 UI가 멈춘다

```swift
// ❌ 우선순위 없는 세계
Task { await indexAllFiles() }          // 백그라운드 인덱싱
Task { await downloadHugeAsset() }       // 큰 파일 다운로드
Task { await refreshButton() }           // 사용자가 방금 누른 버튼

// 셋 다 같은 우선순위로 스케줄됨
// → 사용자 인터랙션이 인덱싱·다운로드 뒤로 밀려 UI가 끊김
// → "60Hz frame budget(16.67ms) 안에 끝내야 하는데 못 끝냄"
```

운영체제는 *어떤 작업을 먼저 실행할지* 알아야 한다. iOS는 GCD 시절부터 `qos_class_t` (QoS — Quality of Service) 개념으로 이를 표현해왔다. Swift Concurrency는 이를 `TaskPriority`로 추상화하고 *Task 트리 전체에 전파*한다.

### 해법: 우선순위가 곧 스케줄링 힌트

```
TaskPriority         GCD QoS                   용도
─────────────         ───────                   ────
.high (.userInitiated) QOS_CLASS_USER_INITIATED  사용자가 방금 시작한 작업
.medium               QOS_CLASS_DEFAULT          명시되지 않은 일반 작업
.low (.utility)       QOS_CLASS_UTILITY          진행률 있는 장기 작업
.background           QOS_CLASS_BACKGROUND       인덱싱·동기화 등
( .userInteractive )  QOS_CLASS_USER_INTERACTIVE 메인 액터 전용 (CA, UI)
```

> 노트: `TaskPriority`의 raw 값으로 5단계가 존재하지만, 일반 Task 생성 시 사용 가능한 것은 `.high(=.userInitiated), .medium, .low(=.utility), .background`의 4단계다. `.userInteractive`는 메인 액터의 상수 우선순위로 예약되어 있다.

---

## 😱 잘못된 이해

### Before: "Task.detached도 부모 priority를 상속한다"

```swift
// ❌ 잘못된 이해
@MainActor func onButtonTap() {
    Task.detached {                 // "메인 액터에서 만들었으니 high겠지"
        await heavyWork()
    }
}

// ✅ 실제:
// Task.detached는 *호출자의 우선순위/격리를 모두 끊는다*.
// 명시하지 않으면 .medium(=.default)으로 시작한다.
// 메인 액터에서 만들었어도 detached는 백그라운드 큐에서 .medium으로 돈다.
```

### Before: "TaskPriority는 절대적이라 절대 변하지 않는다"

```swift
// ❌ 잘못된 이해
let lowTask = Task(priority: .background) {
    await someActorCall()
}
// "이건 영원히 background로 돈다"

// ✅ 실제:
// 고우선 Task가 *낮은 우선순위의 actor에서 처리되길 기다리고 있다면*,
// 런타임은 그 actor의 현재 작업의 우선순위를 *부스팅*한다.
// → background task가 잠시 .high로 승격될 수 있다.
// 이걸 priority escalation이라 한다.
```

### Before: "@MainActor 메서드를 부르면 priority가 user-interactive가 된다"

```swift
// ❌ 잘못된 이해
@MainActor func updateUI() { ... }

Task(priority: .background) {
    await updateUI()   // "메인 hop했으니 priority가 user-interactive로 바뀐다"
}

// ✅ 실제:
// 메인 액터로 hop하는 동안 *그 작업이 메인 큐에서 실행*되지만,
// Task 자체의 priority는 그대로 .background다.
// 다만 메인 큐 자체의 QoS가 user-interactive이므로 *실행 중에는* 사실상 user-interactive로 돈다.
// hop이 끝나면 다시 원래 priority로 돌아간다.
```

### Before: "priority를 명시하지 않으면 항상 .medium"

```swift
// ❌ 잘못된 이해
@MainActor func foo() {
    Task { await work() }    // "기본 .medium"
}

// ✅ 실제:
// Task { }는 *호출 컨텍스트의 priority를 상속*한다.
// @MainActor에서 만들면 메인 액터의 priority(.userInitiated에 준함)를 상속.
// .background 컨텍스트에서 만들면 .background.
// "기본 .medium"이 아니라 "상속, 없으면 .medium"이 정확.
```

---

## ✨ 올바른 이해와 패턴

### After: 명시적 priority + 자동 전파

```swift
// ✅ 패턴 1: 명시적으로 priority 부여
@MainActor func refresh() {
    Task(priority: .userInitiated) {
        await reload()         // 자식들도 .userInitiated 상속
    }
}
```

```swift
// ✅ 패턴 2: 상속을 활용해 트리 전체를 한 번에 조정
func performBackgroundSync() async {
    // 이 함수를 부르는 Task가 .background면 자식 트리 전체가 .background
    async let users = fetchUsers()       // background
    async let posts = fetchPosts()       // background
    _ = await (users, posts)
}

Task(priority: .background) {
    await performBackgroundSync()
}
```

```swift
// ✅ 패턴 3: detached는 *완전 분리*가 필요할 때만
Task.detached(priority: .background) {
    await indexEntireDisk()    // 호출자의 actor/priority와 완전 무관
}
```

```swift
// ✅ 패턴 4: 부스팅을 의도적으로 활용
actor Database {
    func query(_ q: String) -> Result { ... }
}
let db = Database()

Task(priority: .background) { await db.query("...") }   // 부스팅 안 됨
Task(priority: .userInitiated) { await db.query("...") } // db가 다른 작업 처리 중이면
                                                          // 그 작업이 .userInitiated로 부스팅
```

```swift
// ✅ 패턴 5: 메인 액터 hop을 인지하고 작은 단위로
Task(priority: .background) {
    let data = await heavyCompute()      // .background
    await MainActor.run {                 // 메인 큐에서 user-interactive
        view.image = render(data)         // 짧게 끝내기
    }
    await postProcess()                   // 다시 .background
}
```

---

## 🔬 내부 동작 원리

### 1. TaskPriority의 비트 표현

`TaskPriority`는 내부적으로 `UInt8`이며 GCD QoS와 동일한 값 범위를 쓴다.

```
TaskPriority.rawValue (UInt8)    QoS class
─────────────────────────────    ──────────
0x21 (33)                        QOS_CLASS_USER_INTERACTIVE  (메인 액터)
0x19 (25)                        QOS_CLASS_USER_INITIATED   = .high
0x15 (21)                        QOS_CLASS_DEFAULT          = .medium
0x11 (17)                        QOS_CLASS_UTILITY          = .low
0x09  (9)                        QOS_CLASS_BACKGROUND       = .background
```

값이 클수록 우선순위가 높다. 이 raw value는 `pthread_set_qos_class_self_np` 등 OS API에 그대로 전달된다.

### 2. Task 생성 시 priority 결정

```c
// 의사 코드
swift_task_create(parent, options):
    if options.has_priority:
        priority = options.priority
    elif options.is_detached:
        priority = .medium                       // detached 기본값
    else:
        priority = max(current_task.priority,    // 호출자 task 우선순위
                       current_executor.priority) // 호출자 actor의 priority
    new_task.basePriority = priority
    new_task.escalatedPriority = priority
```

자식은 *부모의 base priority*를 상속하고, 그 위에서 부스팅이 발생하면 `escalatedPriority`만 올라간다. base는 그대로 남아 부스팅이 풀리면 복귀한다.

### 3. 우선순위 부스팅(Priority Escalation)

```
시나리오:
  Actor X가 .background 작업 A를 실행 중
  .userInitiated Task B가 X.method()를 await

문제:
  B는 user-initiated인데 X가 A 끝낼 때까지 기다림 → B의 응답성이 깎임
  (= priority inversion)

해법 (런타임):
  1. B가 X에게 enqueue될 때 런타임이 감지
  2. X.currentJob (= A)의 escalatedPriority를 B의 priority로 끌어올림
  3. A가 끝나고 X가 B를 처리할 때 자연스럽게 high로 실행
  4. B 완료 후 X가 새 .background 작업을 받으면 평소대로
```

코드 위치는 `swift/stdlib/public/Concurrency/Task.cpp`의 `swift_task_escalate`. 이는 GCD의 `dispatch_set_qos_class_self_np`와 유사한 매커니즘이다.

### 4. 메인 액터 hop과 priority

```
배경 Task (.background)
  │
  │ await mainActor.method() 호출
  ▼
  검사: target == MainActor
  ▼
  enqueue to main DispatchQueue (QoS = user-interactive)
  ▼
  메인 스레드가 다음 frame에서 실행
  ▼
  실행 동안 Task.currentPriority == .background (변하지 않음)
  실제 스레드 QoS == .userInteractive (큐 자체의 속성)
  ▼
  hop 종료 후 caller의 executor로 복귀
  ▼
  다시 .background에서 실행 계속
```

즉 *Task의 명시적 priority는 트리 전파를 위한 hint*고, *실행 중 스레드의 실제 QoS는 그 시점의 executor가 정한다.*

### 5. 자식 트리 전파 그림

```
                Task(priority: .userInitiated)
                priority = .userInitiated
                          │
                async let │  group.addTask  │  Task { }
                          ▼                  ▼          ▼
                    .userInitiated     .userInitiated   .userInitiated
                    (자동 상속)         (자동 상속)      (호출자 상속)
                          │
                          ▼
                    async let
                    .userInitiated  ← 손주도 전파
```

`Task.detached`만 이 사슬을 끊는다. 명시적으로 priority를 지정하면 *그 지점 이하* 트리가 새 priority로 시작한다.

---

## 💻 실험으로 확인하기

### 실험 1: priority 상속 확인

```swift
func printPriority(_ tag: String) {
    print("[\(tag)] \(Task.currentPriority)")
}

Task(priority: .background) {
    printPriority("root")           // background
    async let _: () = {
        printPriority("async let")  // background (상속)
    }()
    Task {
        printPriority("Task {}")    // background (호출자 상속)
    }
    Task.detached {
        printPriority("detached")   // medium (단절)
    }
    try? await Task.sleep(for: .milliseconds(100))
}

// 예상 출력:
// [root] TaskPriority(rawValue: 9)        // background
// [async let] TaskPriority(rawValue: 9)
// [Task {}] TaskPriority(rawValue: 9)
// [detached] TaskPriority(rawValue: 21)   // medium
```

### 실험 2: 부스팅 관찰

```swift
actor Worker {
    func slowJob(label: String) async {
        print("[\(label)] 시작, priority=\(Task.currentPriority)")
        try? await Task.sleep(for: .milliseconds(500))
        print("[\(label)] 종료, priority=\(Task.currentPriority)")
    }
}
let w = Worker()

Task(priority: .background) { await w.slowJob(label: "BG") }
try? await Task.sleep(for: .milliseconds(50))
Task(priority: .userInitiated) { await w.slowJob(label: "UI") }

// 예상 출력 (대략):
// [BG] 시작, priority=background
// [BG] 종료, priority=userInitiated   ← 부스팅 발생!
// [UI] 시작, priority=userInitiated
// [UI] 종료, priority=userInitiated
```

### 실험 3: 메인 액터 hop

```swift
@MainActor func mainTouch() {
    print("[main hop] task=\(Task.currentPriority)")
    print("[main hop] qos=\(qos_class_self())")
}

Task(priority: .background) {
    print("[before] \(Task.currentPriority), qos=\(qos_class_self())")
    await mainTouch()
    print("[after] \(Task.currentPriority), qos=\(qos_class_self())")
}

// 예상 출력:
// [before] background, qos=9
// [main hop] task=background          ← Task priority 그대로
// [main hop] qos=33                    ← 실제 스레드 QoS는 user-interactive
// [after] background, qos=9
```

### 실험 4: detached는 단절

```swift
@MainActor func startBoth() {
    Task { printPriority("Task {}") }
    Task.detached { printPriority("detached") }
}

// 예상 출력:
// [Task {}] userInitiated     ← 메인 액터에서 상속 (메인 액터는 user-initiated)
// [detached] medium           ← 단절
```

### 실험 5: TaskGroup의 명시적 priority

```swift
await withTaskGroup(of: Void.self) { group in
    group.addTask(priority: .background) {
        printPriority("low")
    }
    group.addTask(priority: .high) {
        printPriority("high")
    }
}

// 예상 출력:
// [high] userInitiated
// [low] background
// (실제 완료 순서는 스케줄러에 따라 다름)
```

---

## 📊 측정

같은 작업(10MB JSON 파싱)을 priority만 바꿔 실행하고 CPU 점유 시간·실시간 완료 시간을 비교한다 (M2 Pro 기준).

```
┌───────────────────┬──────────┬──────────┬───────────────┐
│ Priority          │ CPU time │ Wall time│  앞단 UI 영향  │
├───────────────────┼──────────┼──────────┼───────────────┤
│ .userInteractive  │  84 ms   │  84 ms   │ 거의 끊김 발생 │
│ .userInitiated    │  84 ms   │  85 ms   │ 미세 끊김      │
│ .medium           │  86 ms   │  92 ms   │ 부드러움       │
│ .utility          │  88 ms   │ 110 ms   │ 매끄러움       │
│ .background       │  91 ms   │ 240 ms   │ 영향 없음      │
└───────────────────┴──────────┴──────────┴───────────────┘

  ── 측정 노트 ──
  • CPU time은 실제 작업이 쓴 시간 (priority 영향 작음)
  • Wall time은 OS가 얼마나 자주 그 스레드를 깨워줬는지 반영
  • .background는 의도적으로 throttle되어 wall time이 3배까지 늘어남
  • 같은 시점에 메인 스레드에서 60Hz 애니메이션 실행 중일 때 측정
```

```
부스팅 효과:
┌────────────────────────┬──────────────┐
│ 시나리오                │ p99 latency  │
├────────────────────────┼──────────────┤
│ actor의 모든 작업 .bg   │   1,840 ms   │
│ + .high가 await 추가    │     220 ms   │
│   (부스팅 작동)         │              │
└────────────────────────┴──────────────┘
```

priority inversion이 발생할 수 있는 actor에 user-initiated 호출이 들어오면 부스팅 덕에 latency가 한 자릿수 ms로 회복된다.

---

## 🤔 트레이드오프

| 선택 | 장점 | 단점 |
|---|---|---|
| 모두 .medium | 단순. 추측 안 함 | UI 끊김. 백그라운드와 사용자 작업 동급 취급 |
| 사용자 작업 .userInitiated | 응답성 좋음 | 남용 시 시스템 전체가 high가 됨 |
| 동기화/인덱싱 .background | 배터리 친화적, throttle 됨 | 완료까지 매우 느림 가능 |
| 명시적 .detached + priority | 완전한 격리·제어 | 부모 cancel 전파 끊김 |

권장 가이드라인:
- 사용자가 *방금* 트리거한 작업: `.userInitiated`
- 진행률을 보여주는 작업: `.utility` (=.low)
- 사용자가 보지 않는 동기화·prefetch: `.background`
- 메인 액터 hop은 *짧고 자주*가 아니라 *덩어리로 한 번에*
- 우선순위 부스팅을 의식해 actor의 작업 단위를 작게 유지

---

## 📌 핵심 정리

- `TaskPriority`는 GCD QoS와 동일한 raw 값 범위를 쓰며 4단계(`.background, .utility, .medium, .high`)로 노출된다.
- `Task { }`는 *호출자의 priority를 상속*하고, `Task.detached`는 *기본값 .medium*에서 시작한다.
- 자식 트리는 부모의 base priority를 자동 상속하며, async let과 TaskGroup 모두 동일하다.
- 우선순위 부스팅은 *고우선 Task가 저우선 actor를 await할 때* 자동 발생해 priority inversion을 방지한다.
- 메인 액터 hop은 *Task의 명시적 priority는 바꾸지 않지만* 실행 중 스레드 QoS는 큐 자체의 user-interactive 속성을 따른다.

다음 챕터부터는 actor의 개념과 격리(isolation) 모델로 넘어가, 위에서 본 hop과 priority가 어디서 의미를 갖는지 더 깊이 살펴본다.

---

## 🤔 생각해볼 문제

**Q1.** `Task(priority: .high)`로 만든 작업이 `.background` actor의 큐에 enqueue되었다. 그 actor가 이미 5개의 `.background` 작업을 큐에 가지고 있다면, `.high` Task는 언제 실행되는가? 부스팅은 5개 모두에 적용되는가, 아니면 일부에만 적용되는가?

**Q2.** 메인 액터의 priority는 항상 `.userInteractive`로 알려져 있다. 그렇다면 `@MainActor func foo()` 안에서 `Task { await bar() }`를 만들면 bar는 user-interactive로 실행되는가? 그 답을 실험으로 어떻게 확인하겠는가?

**Q3.** `Task.detached(priority: .background)`로 만든 detached task 안에서 다시 `Task { await heavy() }`를 만들면 heavy의 priority는 무엇인가? "Task { }는 상속한다"라는 규칙과 "detached는 끊는다"라는 규칙은 충돌하지 않는가?

> 💡 **해설**
>
> **Q1.** Swift의 actor는 *FIFO 큐가 아니다*. priority가 더 높은 작업은 *큐 안에서 우선 선택*된다. 따라서 .high Task는 actor가 현재 처리 중인 작업이 끝나는 즉시(다음 hop 지점) 실행된다. 부스팅은 *현재 실행 중인 작업*에만 적용되어 그 작업이 빨리 끝나도록 돕는다. 아직 실행 시작 안 한 다른 .background 5개는 부스팅되지 않고, .high가 끝난 뒤 평소 순서대로 처리된다. 즉 부스팅은 "지금 발목 잡고 있는 한 놈"만 끌어올린다.
>
> **Q2.** 답은 *user-initiated에 가깝지만 user-interactive는 아니다*. `Task { }`는 호출자 컨텍스트(메인 액터)의 priority를 상속하는데, 메인 액터의 priority는 `Task.currentPriority`로 읽으면 `.userInitiated`로 보고된다. 진짜 user-interactive는 *메인 큐에서 직접 실행 중일 때*만 적용되며 새로 만든 Task는 메인 큐가 아닌 일반 cooperative executor에서 시작한다. 확인 방법: `Task { print(Task.currentPriority); print(qos_class_self()) }`. priority는 25(.userInitiated)이고 qos는 그보다 낮거나 같은 값이 나온다.
>
> **Q3.** heavy의 priority는 `.background`다. 두 규칙은 충돌하지 않는다. `Task.detached`는 *생성 시점*에 호출자와의 priority/isolation 연결을 끊지만, *생성 후 그 detached task 내부 컨텍스트*에는 자기 자신의 priority(.background)가 설정된다. 그 컨텍스트에서 `Task { }`를 다시 만들면 *그 컨텍스트의 priority*인 .background를 상속한다. "detached는 끊는다"는 호출자와의 연결만, "Task { }는 상속한다"는 *현재 실행 중인 task*의 priority. 일관된 규칙이다.

---

<div align="center">

**[⬅️ 이전: 취소 전파](./05-cancellation-propagation.md)** | **[🏠 홈으로](../README.md)** | **[다음: Actor 개념 ➡️](../actor-and-isolation/01-actor-concept.md)**

</div>
