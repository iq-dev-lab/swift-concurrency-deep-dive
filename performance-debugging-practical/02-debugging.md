# Ch7-02. 디버깅

## 🎯 핵심 질문

`po self.value`로 변수를 들여다보는 시대는 끝났다. async/await 코드의 *stack trace*는 어디서 끊겨 있는가? *어떤 Task*가 어떤 actor에서 *언제 suspend*되었는가? 1만 개의 Task가 떠 있는 앱에서 *어느 Task가 메모리를 잡고 있는지* 어떻게 식별하는가? `print` 디버깅으로는 풀리지 않는 영역이다.

이 질문에 답할 도구는 세 가지다. *Instruments의 Swift Concurrency 템플릿*, *Xcode의 async stack 디버거*, 그리고 *LLDB의 Task 관련 명령*이다. 셋 모두를 정확히 다룰 수 있어야 동시성 코드의 진단이 가능하다.

## 🔍 왜 이게 존재하는가

전통적 디버거는 *스레드 + 스택* 모델을 가정한다. 멈춰 있는 스레드를 보고 스택을 따라 올라가면 호출 경로를 알 수 있다. 그러나 async 함수는 *suspend 시점에 스택이 사라진다*. 컴파일러가 함수를 상태 기계로 변환하면서 *스택 프레임을 힙으로 옮긴다*. 디버거가 따라가야 할 *논리적* 호출 경로는 존재하지만, *물리적* 스택에는 남아 있지 않다.

Xcode 13.3부터 LLDB는 *async stack reconstruction*을 지원한다. suspend된 Task의 *논리적 호출 체인*을 힙 데이터에서 복원해 보여준다. Instruments 14의 *Swift Concurrency* 템플릿은 한 단계 더 나아가 *모든 Task의 생애주기*와 *actor hop*을 시각화한다.

## 😱 잘못된 이해

가장 흔한 오해는 *"Xcode 콘솔의 stack trace가 곧 호출 경로다"*이다. 일부 컨텍스트에서는 *물리적 스택*만 보여주고 *논리적 호출자*가 빠져 있다. *Async backtrace* 옵션을 켜야 한다.

두 번째 오해는 *"Task가 영원히 살아 있는지 어떻게 확인하지?"*에 대한 답으로 `Task` 변수를 보관해 두는 것이다. 보관해도 LLDB가 자동으로 그 Task의 상태를 따라가지 않는다. *Instruments의 Tasks instrument*가 정답이다.

세 번째 오해는 *"Main Thread Checker만 켜두면 안전하다"*이다. Main Thread Checker는 *Main이 아닌 곳에서 UIKit을 부르는*경우만 잡는다. *MainActor 격리 위반*을 컴파일러가 잡아주지만, *런타임 위반*(예: `@unchecked Sendable` 우회) 은 별도 도구로 봐야 한다.

네 번째 오해는 *"Instruments는 무거우니까 마지막에 쓴다"*이다. 오히려 *초기에 baseline*을 측정해 두는 것이 회귀를 빨리 잡는 비결이다.

## ✨ 올바른 이해

도구는 세 층위로 분류된다.

**층위 1: 컴파일러/런타임 진단.** 빌드 설정과 런타임 옵션으로 활성화한다.

- `-strict-concurrency=complete`(Swift 6 기본). 데이터 레이스를 *컴파일 타임*에 잡는다.
- `-warn-concurrency`: Swift 5 모드에서 동시성 경고를 켠다.
- `Main Thread Checker`: Scheme → Diagnostics → Runtime API Checking.
- `Thread Sanitizer (TSan)`: `@unchecked Sendable` 등으로 우회된 race를 런타임에 잡는다.

**층위 2: Xcode 디버거 + LLDB.**

- *Debug Navigator*의 *View Process By Queue / Task* 모드.
- *Async stack* 옵션. Edit Scheme → Run → Diagnostics → "Show Async Stack".
- LLDB 명령:
  - `bt` — 일반 백트레이스 (async stack 포함).
  - `language swift task` — 현재 Task 정보.
  - `language swift task select <id>` — 특정 Task로 컨텍스트 전환.
  - `language swift task continuation` — suspend point 확인.

**층위 3: Instruments.**

- *Swift Concurrency* 템플릿:
  - **Tasks** instrument — Task 생성·완료·취소를 시간순으로.
  - **Hops** instrument — actor hop을 시각화. *어떤 actor가 hop을 받는가, 평균 대기 시간은 얼마인가*.
  - **Suspend Points** — 어디서 가장 자주 suspend되는가.
- *Time Profiler*와 *System Trace*를 함께 본다.

## 🔬 내부 원리

async 함수는 컴파일러가 *partial functions*로 쪼갠 상태 기계가 된다. suspend 지점마다 *async frame*이 힙에 할당되고, *parent async frame* 포인터로 연결된다. 이 *연결 리스트*가 논리적 호출 체인이다.

LLDB는 *task allocator* 영역을 스캔해 frame을 찾는다. 각 frame에는 *resume function pointer*와 *async context*가 들어 있다. 이를 따라가며 함수 이름과 인자 일부를 복원한다. 인라이닝되거나 최적화로 사라진 frame은 표시되지 않을 수 있다.

Instruments는 *signpost*를 활용한다. Swift 런타임이 Task 생성·완료, actor enter/exit, suspend/resume마다 시그널을 보낸다. Instruments는 이를 수집해 *그래프*로 그린다. 시그널 자체의 비용은 약 100 ns이며 *release 빌드*에서도 활성화되어 있다.

`Task.current` (정확히는 `withUnsafeCurrentTask`)로 *런타임에 현재 Task 정보*를 얻을 수 있다. `priority`, `isCancelled`, 식별을 위한 `id` 등을 얻는다. 디버그용 로깅에 유용하다.

```swift
withUnsafeCurrentTask { task in
    print("Task priority: \(task?.priority ?? .medium)")
    print("Cancelled: \(task?.isCancelled ?? false)")
}
```

## 💻 실험: Instruments로 hop 추적

actor 두 개를 두고 의도적으로 *과도한 hop*을 만든다.

```swift
actor Producer {
    let consumer: Consumer
    init(consumer: Consumer) { self.consumer = consumer }
    func produce() async {
        for i in 0..<10_000 {
            await consumer.consume(i) // hop
        }
    }
}

actor Consumer {
    private var sum = 0
    func consume(_ x: Int) { sum += x }
}

@main
struct App {
    static func main() async {
        let c = Consumer()
        let p = Producer(consumer: c)
        await p.produce()
    }
}
```

Instruments → New → Swift Concurrency 템플릿으로 실행하면 *Hops* 트랙에 `Consumer.consume` hop이 10,000회 찍힌다. 평균 hop latency가 약 800 ns, 총 8 ms 정도다.

배치 버전으로 바꾸면:

```swift
extension Consumer {
    func consume(_ batch: [Int]) {
        sum += batch.reduce(0, +)
    }
}
// await c.consume(Array(0..<10_000)) — 1 hop
```

hop이 1번으로 줄고 총 시간이 약 0.05 ms가 된다. Instruments는 *전후 비교*를 명확히 보여준다.

Xcode 디버거에서 *Task tree*를 보려면 *Debug Navigator*에서 *View Process By → Tasks* 선택. 현재 살아 있는 모든 Task가 *부모-자식* 트리로 표시된다.

```swift
// 직접 Task 정보 출력
func diagnose() async {
    await withTaskGroup(of: Void.self) { group in
        for i in 0..<5 {
            group.addTask(priority: .userInitiated) {
                withUnsafeCurrentTask { task in
                    print("Task \(i) priority: \(task?.priority ?? .unspecified)")
                }
                try? await Task.sleep(for: .milliseconds(100))
            }
        }
    }
}
```

LLDB에서 중단점을 걸고 `language swift task` 명령을 실행하면 부모/자식 관계와 우선순위가 출력된다.

## 📊 측정

*Instruments 측정 오버헤드*(M2 Pro):

| Trace 종류 | 오버헤드 |
|---|---|
| Time Profiler | ~5% |
| Swift Concurrency (Tasks + Hops + Suspends) | ~12% |
| System Trace | ~25% |
| Thread Sanitizer | 5~10배 (메모리 2~3배) |

*Async stack 복원* 비용은 디버거 attach 상태에서만 발생하며 release 빌드 성능에는 영향이 없다.

*signpost 시그널* 자체는 100 ns 미만으로 release에서도 안전하다. 다만 Instruments 미실행 시 수집되지 않는다.

대표적 진단 시나리오와 도구 매칭:

| 증상 | 첫 도구 |
|---|---|
| UI 끊김 | Time Profiler + Hangs Instrument |
| 메모리 증가 | Allocations + Tasks(생성 누적) |
| 데드락/멈춤 | Debug Navigator → Tasks 트리 |
| race condition | Thread Sanitizer + 컴파일 경고 |
| 응답 없는 Task | LLDB `language swift task` |
| 과도한 hop | Swift Concurrency → Hops |
| 우선순위 역전 | Swift Concurrency → Tasks priority 컬럼 |

## 🤔 트레이드오프

*Async stack 옵션*은 디버깅이 풍부해지지만 *컴파일 시간*과 *binary 크기*에 약간의 영향이 있다. 보통 Debug 빌드에서만 켠다.

*Thread Sanitizer*는 race를 거의 확실히 잡지만 *5~10배 느려진다*. CI에서 별도 잡으로 돌리는 것이 권장된다.

*Instruments + Release 빌드*. 정확한 성능 측정은 *Release* 빌드에서 해야 한다. Debug 빌드의 측정값은 5~10배 느릴 수 있어 *비율*조차 왜곡된다.

*Print 디버깅*은 여전히 유효하지만 async 컨텍스트에서는 *어디서 출력되는지*가 모호해진다. `os_log`/`Logger`로 *subsystem + category*를 명시하면 Console.app에서 필터링이 쉽다.

```swift
import os
let log = Logger(subsystem: "com.app", category: "feed")
log.debug("Loading feed for user \(userId)")
```

## 📌 핵심 정리

- 컴파일 진단 → 디버거 → Instruments 순으로 *층위*를 활용한다.
- *Async stack* 옵션을 켜야 LLDB 백트레이스가 *논리적 호출 체인*을 보여준다.
- *Instruments의 Swift Concurrency 템플릿*은 Task tree, Hops, Suspend Points를 시각화한다.
- *Hops가 많은 위치*는 batch 메서드로 줄인다. Instruments가 전후를 정확히 보여준다.
- *Main Thread Checker, Thread Sanitizer*는 컴파일러가 못 잡는 *런타임 위반*을 보조한다.
- `withUnsafeCurrentTask`로 *현재 Task의 우선순위/취소*를 런타임 출력할 수 있다.

## 🤔 생각해볼 문제

**문제 1.** Xcode 디버거 콘솔에서 `po self`를 했더니 *값이 잘못된 actor 상태*를 보여준다. 왜 그런가?

<details>
<summary>해설</summary>

LLDB의 `po`는 *현재 스레드*에서 *동기적*으로 평가한다. actor의 격리 상태를 무시하고 메모리를 직접 읽기 때문에, 다른 Task가 actor 메서드 *중간 상태*일 때 *불완전한 스냅샷*을 보여줄 수 있다. 또한 변수는 *async context*에 묶여 있어 *suspend 지점 사이의 임시 상태*가 표시되기도 한다. 정확한 actor 상태는 *actor 메서드를 통해 접근*해야 한다. 디버그 전용 `func _debugSnapshot() -> Snapshot` 메서드를 두고 `await` 호출 후 확인하는 패턴이 안전하다.

</details>

**문제 2.** Instruments의 *Hops* 트랙에서 `MainActor`로 향하는 hop 평균 latency가 4.5 ms로 나온다. 정상 범위는 1.5~3 µs인데 1000배 느리다. 원인은?

<details>
<summary>해설</summary>

MainActor hop의 *latency*는 *MainActor 위에 다른 작업이 얼마나 큐잉되어 있는가*에 비례한다. 4.5 ms면 MainActor에 *무거운 작업이 누적*된 상태다. 가능성 셋. 첫째, *대규모 SwiftUI 갱신*이 메인 런루프를 점유. 둘째, *애니메이션 + 무거운 layout*. 셋째, *MainActor로 잘못 격리된 계산*. Time Profiler를 함께 보고 MainActor 위 *가장 무거운 함수*를 찾는다. 보통 *데이터 변환*이나 *이미지 디코딩*이 범인이다. nonisolated 함수로 옮기면 hop latency가 정상으로 돌아온다.

</details>

**문제 3.** 1만 개의 Task가 살아 있는 앱에서 *어느 Task가 메모리 누수의 원인인지* 어떻게 찾는가?

<details>
<summary>해설</summary>

Instruments의 *Allocations* + *Tasks* instrument 조합. 첫째, *Generation*을 찍어 시점을 분리하고 *살아남은 객체*를 본다. 둘째, *Tasks instrument*의 *Live Tasks* 열에서 생성 후 *완료되지 않은* Task를 찾는다. *Initiator*(어떤 코드가 만든 Task인지)를 보고 *부모 객체와 자식 Task의 strong 캡처*를 확인한다. 가장 흔한 원인은 *Task 클로저가 self를 강하게 캡처*해 *retain cycle*을 만드는 것이다. `[weak self]` 캡처 + Task가 *부모 객체 생애주기*에 묶이도록 `cancelTaskInDeinit` 패턴을 적용한다.

</details>

---

**[⬅️ 이전: 성능](./01-performance.md)** | **[🏠 홈으로](../README.md)** | **[다음: 흔한 함정 ➡️](./03-common-pitfalls.md)**
