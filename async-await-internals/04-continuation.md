# continuation — 저수준 일시정지/재개 객체와 콜백 브리징

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `CheckedContinuation`과 `UnsafeContinuation`은 무엇이고 언제 어떤 것을 쓰는가?
- `withCheckedContinuation`과 `withUnsafeContinuation`의 차이는?
- continuation을 두 번 resume하면 정확히 어떤 일이 일어나는가?
- 콜백 API를 async로 감쌀 때 가장 흔한 실수 5가지는?
- `withTaskCancellationHandler`는 왜 필요한가?

---

## 🔍 왜 이게 존재하는가

### 문제: 콜백 기반 API를 async 세계로 데려오기

```swift
// 외부 라이브러리가 제공하는 콜백 API
func legacyFetch(completion: @escaping (Data?, Error?) -> Void) {
    DispatchQueue.global().async {
        // ... 작업 ...
        completion(Data(), nil)
    }
}

// async/await 세계에서 쓰고 싶다
// 직접 호출은 안 됨 (콜백 API는 async가 아님)
// 어떻게 감쌀 것인가?

// 해법: continuation 객체로 일시정지 후 콜백에서 resume
func fetchAsync() async throws -> Data {
    try await withCheckedThrowingContinuation { cont in
        legacyFetch { data, error in
            if let e = error { cont.resume(throwing: e) }
            else if let d = data { cont.resume(returning: d) }
            else { cont.resume(throwing: NetworkError.empty) }
        }
    }
}

// continuation은 "지금 일시정지된 함수를 다시 깨우는 토큰"
// 콜백 안에서 resume을 부르면 → 호출자가 다음 줄부터 재개
```

### continuation이 표현하는 것

```
continuation = "이 일시정지된 함수의 다음 부분을 어떻게 실행할지를 캡슐화한 토큰"

저수준 일시정지 객체:
  - 호출자의 상태머신 컨텍스트를 참조
  - resume(returning:) 또는 resume(throwing:) 호출 시 호출자 재개
  - 정확히 1번 resume되어야 함 (계약)

용도:
  [1] 콜백 API → async 변환 (가장 흔함)
  [2] 델리게이트 패턴 → async (1회성인 경우)
  [3] 시스템 API와 async 사이의 다리 (Notification 등)
  [4] 매우 저수준의 일시정지 제어 (성능 hot path)
```

---

## 😱 잘못된 이해

### Before: "UnsafeContinuation이 더 빠르니까 무조건 unsafe"

```swift
// ❌ 잘못된 이해
withUnsafeContinuation { cont in
    legacyAPI { result in
        cont.resume(returning: result)
    }
}
// "checked보다 빠름. 최적화됨"

// ✅ 실제:
// unsafe는 resume 횟수를 *검사하지 않는다*.
// 두 번 resume = 정의되지 않은 동작 (crash 또는 메모리 손상)
// resume 누락 = 영원한 일시정지 (Task 누수, ARC retain 영구)
// checked는 디버그 빌드에서 fatalError로 잡아준다 (release는 무시)
// 권장: 거의 모든 경우 checked. unsafe는 hot path에 *검증된 후*에만.
```

### Before: "resume을 두 번 부르면 두 번째는 무시된다"

```swift
// ❌ 잘못된 이해
withCheckedContinuation { cont in
    cont.resume(returning: 1)
    cont.resume(returning: 2)  // "두 번째는 무시되겠지"
}

// ✅ 실제:
// CheckedContinuation: 두 번째 resume에서 fatalError
//   "SWIFT TASK CONTINUATION MISUSE: Continuation called more than once"
// UnsafeContinuation: 정의되지 않은 동작 (crash, 메모리 손상, 좋은 운 가능)
// → 두 번 부르지 않는 것을 *호출자가 보장*해야 함
```

### Before: "콜백을 그대로 넘기면 cancellation도 자동"

```swift
// ❌ 잘못된 이해
func fetch() async -> Data {
    await withCheckedContinuation { cont in
        legacy { d in cont.resume(returning: d) }
    }
}
// "Task.cancel() 하면 알아서 멈춘다"

// ✅ 실제:
// legacy 함수는 *Task.cancel을 모른다*.
// withCheckedContinuation만으로는 cancellation이 전달 안 됨.
// → withTaskCancellationHandler 사용해 명시적으로 legacy를 멈추는 로직 추가.
```

---

## ✨ 올바른 이해와 패턴

### After: 4가지 continuation 함수

```swift
// 1) 결과 있음, 에러 없음
withCheckedContinuation { cont in
    cont.resume(returning: value)
}

// 2) 결과 있음, 에러 있음
withCheckedThrowingContinuation { cont in
    if success { cont.resume(returning: value) }
    else       { cont.resume(throwing: error) }
}

// 3) 결과 없음 (Void)
withCheckedContinuation { (cont: CheckedContinuation<Void, Never>) in
    cont.resume(returning: ())
}

// 4) unsafe 버전 (검사 없음, 더 빠름)
withUnsafeContinuation { ... }
withUnsafeThrowingContinuation { ... }
```

### After: 콜백 → async 변환 5가지 패턴

```swift
// [패턴 1] 단순 Result 콜백
func legacy(_ completion: @escaping (Result<Int, Error>) -> Void) { ... }

func async1() async throws -> Int {
    try await withCheckedThrowingContinuation { cont in
        legacy { cont.resume(with: $0) }   // resume(with:) — Result 그대로
    }
}

// [패턴 2] Optional + Error 콜백 (전통 ObjC 스타일)
func legacy2(_ completion: @escaping (Data?, Error?) -> Void) { ... }

func async2() async throws -> Data {
    try await withCheckedThrowingContinuation { cont in
        legacy2 { data, err in
            if let e = err { cont.resume(throwing: e) }
            else if let d = data { cont.resume(returning: d) }
            else { cont.resume(throwing: URLError(.badServerResponse)) }
        }
    }
}

// [패턴 3] 성공/실패 분리 콜백
func legacy3(onSuccess: @escaping (Data) -> Void,
             onFailure: @escaping (Error) -> Void) { ... }

func async3() async throws -> Data {
    try await withCheckedThrowingContinuation { cont in
        legacy3(
            onSuccess: { cont.resume(returning: $0) },
            onFailure: { cont.resume(throwing: $0) }
        )
    }
}

// [패턴 4] cancellable 작업
func cancellableLegacy(completion: @escaping (Data) -> Void) -> CancellableHandle { ... }

func async4() async throws -> Data {
    let handleBox = HandleBox()  // 외부 참조
    return try await withTaskCancellationHandler(
        operation: {
            try await withCheckedThrowingContinuation { cont in
                let h = cancellableLegacy { cont.resume(returning: $0) }
                handleBox.set(h)
            }
        },
        onCancel: {
            handleBox.get()?.cancel()
        }
    )
}

// [패턴 5] 한 번만 호출되는 노티피케이션 대기
func waitForNotification(_ name: Notification.Name) async {
    await withCheckedContinuation { cont in
        var token: NSObjectProtocol?
        token = NotificationCenter.default.addObserver(forName: name, object: nil, queue: nil) { _ in
            if let t = token { NotificationCenter.default.removeObserver(t) }
            cont.resume()
        }
    }
}
```

### After: resume의 올바른 사용 규칙

```
[규칙 1] 정확히 1번만 resume
  더 적게 → 영원한 일시정지 (Task 누수)
  더 많이 → fatalError (checked) 또는 정의되지 않은 동작 (unsafe)

[규칙 2] 모든 분기에서 resume 보장
  if/else, switch, guard 모든 경로에서 resume 호출
  
[규칙 3] 콜백이 여러 번 호출 가능하면 wrap 필요
  플래그 + 락으로 첫 호출만 resume
  또는 AsyncStream으로 전환

[규칙 4] cancellation을 명시
  withTaskCancellationHandler로 외부 작업 중단 신호
  
[규칙 5] resume 직전 메모리 안전
  caller의 컨텍스트가 destroyed될 수 있음
  resume 후에 caller 변수에 의존하지 말 것
```

---

## 🔬 내부 동작 원리

### 1. Checked vs Unsafe의 차이

```
CheckedContinuation:
  - 내부 플래그(resumed: Bool)
  - resume 호출 시 플래그 검사 → 이미 true면 fatalError
  - destroy 시 false면 경고 (Task가 영원히 일시정지된 채 끝남)

UnsafeContinuation:
  - 플래그 없음
  - 두 번 resume = 두 번째 호출이 메모리 손상 가능
  - destroy 시 검사 없음 — 누수 가능

차이:
  Checked는 디버그 빌드에서 misuse 잡아줌
  Release에서도 약간의 비용 (플래그 검사)
  → 거의 모든 경우 Checked 권장
```

### 2. resume 시 호출자의 흐름

```
caller 함수:
  let x = await withCheckedContinuation { cont in
      callback { value in
          cont.resume(returning: value)   // ← 여기
      }
  }
  // ↓ 재개 후
  use(x)

내부 동작:
  [1] withCheckedContinuation 호출 시 호출자의 상태머신 frame을 caputre
  [2] continuation 객체에 그 frame 참조 저장
  [3] caller는 일시정지 (frame 보존 상태)
  [4] callback이 cont.resume(returning: V) 호출
  [5] 런타임이 caller의 frame을 협력적 풀 큐에 enqueue
  [6] 풀의 워커가 frame을 pop → "use(x)" 부터 실행
  [7] x = V로 설정됨
```

### 3. withTaskCancellationHandler의 구조

```swift
withTaskCancellationHandler(
    operation: { /* 실제 비동기 작업 */ },
    onCancel: { /* 외부 시스템에 cancel 신호 */ }
)
```

```
동작:
  [1] 현재 Task에 onCancel 핸들러 등록
  [2] operation 본문 실행
  [3] 만약 작업 중 Task.cancel() 호출되면:
      → onCancel이 *즉시* 호출 (operation은 그대로 계속)
      → onCancel에서 외부 작업을 멈추는 신호 (예: URLSession dataTask.cancel())
      → 그 결과 콜백에서 resume(throwing: CancellationError())
  [4] operation 완료 또는 throw 시 핸들러 자동 해제

핵심:
  onCancel은 cancel 즉시 호출 — operation의 cleanup이 아님
  *외부 시스템에 "멈춰라" 신호 보내는 역할*
```

### 4. 메모리 안전

```
continuation 자체는 강한 참조
  → ARC가 관리
  → resume까지 살아 있음

caller frame:
  resume 이후 caller가 다시 실행되며 frame은 다음 part로 진행
  resume 전에 caller가 cancel/destroy 되면?
  → continuation은 여전히 살아있으나
  → caller frame은 이미 cleanup됨
  → resume 호출 시 검사 — checked는 fatalError
```

---

## 💻 실험으로 확인하기

### 실험 1: 가장 단순한 콜백 → async

```swift
func legacy(completion: @escaping (Int) -> Void) {
    DispatchQueue.global().asyncAfter(deadline: .now() + 0.1) {
        completion(42)
    }
}

func newer() async -> Int {
    await withCheckedContinuation { cont in
        legacy { v in cont.resume(returning: v) }
    }
}

Task {
    let x = await newer()
    print("got \(x)")  // 약 100ms 후 "got 42"
}
```

### 실험 2: 두 번 resume — fatalError 재현

```swift
func bad() async {
    await withCheckedContinuation { (cont: CheckedContinuation<Void, Never>) in
        cont.resume()
        cont.resume()   // ← 두 번째 resume
    }
}

Task { await bad() }
// 출력:
// SWIFT TASK CONTINUATION MISUSE: bad() tried to resume its continuation more than once
// 또는 fatalError 발생
```

### 실험 3: resume 누락 — Task 누수

```swift
func leak() async {
    await withCheckedContinuation { (cont: CheckedContinuation<Void, Never>) in
        // resume 호출하지 않음
    }
}

Task {
    await leak()   // ← 영원히 일시정지
    print("never reached")
}
// 출력: 아무것도 안 나옴 (Task가 살아 있고 cleanup 안 됨)
// 런타임 경고: continuation was destroyed without resume
```

### 실험 4: cancellation 처리

```swift
func cancellableFetch() async throws -> Data {
    let task = URLSession.shared.dataTask(with: URL(string: "https://example.com")!)
    return try await withTaskCancellationHandler(
        operation: {
            try await withCheckedThrowingContinuation { cont in
                task.resume()
                // 콜백 등록은 dataTask completionHandler에서 (별도 처리)
                // 여기서는 단순화 — task의 결과를 받아 resume
            }
        },
        onCancel: {
            task.cancel()  // URLSession에 cancel 신호
        }
    )
}

let t = Task { try await cancellableFetch() }
try await Task.sleep(for: .milliseconds(50))
t.cancel()   // → onCancel 호출 → URLSession이 cancel → 콜백에서 throw
```

### 실험 5: 콜백이 여러 번 호출되는 경우

```swift
// 잘못된 코드 — 라이브러리가 콜백을 여러 번 호출
func weird(completion: @escaping (Int) -> Void) {
    completion(1)
    completion(2)
    completion(3)
}

// 안전하게 첫 호출만 사용
func safe() async -> Int {
    await withCheckedContinuation { (cont: CheckedContinuation<Int, Never>) in
        let resumed = OSAllocatedUnfairLock(initialState: false)
        weird { v in
            resumed.withLock { isResumed in
                guard !isResumed else { return }
                isResumed = true
                cont.resume(returning: v)
            }
        }
    }
}

Task { print(await safe()) }   // 1
```

---

## 📊 측정

### Checked vs Unsafe 비용

```
1억 회 호출 (단순 콜백 → async):
  withCheckedContinuation:    ~12 sec
  withUnsafeContinuation:     ~10 sec

→ ~20% 차이
→ hot path가 아니면 무시 가능
→ 안전성을 위한 비용으로 거의 항상 checked 권장
```

### Continuation 생성/해제 비용

```
오퍼레이션              비용 (release)
continuation 생성     ~50~100 ns
resume                ~50~200 ns (디스패치 포함)
cleanup               ~50 ns

총 ~200~400 ns/round trip
→ 직접 함수 호출(~10 ns)의 20~40배
→ 그러나 콜백 자체의 오버헤드와 비슷
```

### Cancellation handler 비용

```
withTaskCancellationHandler:
  추가 비용 ~수십 ns (handler 등록/해제)
  cancel 호출 시 onCancel 즉시 실행
  → cancellation의 정확성 위해 거의 무료
```

---

## 🤔 트레이드오프

```
CheckedContinuation의 가치:
  ✅ resume 횟수 검사로 misuse 즉시 발견
  ✅ destroy 시 미사용 경고
  ✅ 디버깅 시간 단축
  ❌ ~20% 성능 비용

UnsafeContinuation:
  ✅ 약간 빠름
  ❌ misuse 시 정의되지 않은 동작 (crash, 메모리 손상)
  ❌ 디버깅 매우 어려움

권장:
  - 거의 모든 경우 Checked
  - hot path 마이크로벤치에서 측정 후 검증된 코드만 Unsafe

withTaskCancellationHandler 필수:
  - 외부 시스템(URLSession, file IO 등)에 cancel 신호가 필요할 때
  - 그렇지 않으면 Task.cancel() 해도 외부 작업이 계속 진행
  - 메모리/네트워크 자원 누수 가능

콜백 → async 변환 함정:
  - 콜백이 여러 번 호출 가능
  - 콜백이 호출 안 될 수 있음 (절대 안 됨!)
  - 콜백이 동기적으로 호출 (즉시 resume) — 보통 OK
  - 콜백이 메인 스레드에서 호출되는데 caller는 다른 actor

언제 continuation을 안 쓰나:
  - 콜백이 *여러 이벤트*를 보내면 → AsyncStream
  - 라이브러리가 이미 async 버전 제공 → 그걸 사용
  - 단일 한 번의 이벤트가 아니면 continuation 부적합
```

---

## 📌 핵심 정리

```
continuation = 일시정지된 함수를 깨우는 토큰

4가지 함수
  withCheckedContinuation       (결과만, 에러 없음)
  withCheckedThrowingContinuation (결과 + 에러)
  withUnsafeContinuation         (검사 없음, 빠름)
  withUnsafeThrowingContinuation (검사 없음 + 에러)

resume 규칙
  정확히 1번 호출
  모든 분기에서 보장
  여러 번 호출되는 콜백은 wrap 또는 AsyncStream
  resume 직전 메모리 안전 주의

cancellation
  withTaskCancellationHandler로 외부 시스템 신호
  onCancel에서 외부 작업 중단 (예: URLSession.cancel)
  결과 콜백에서 throw CancellationError

Checked vs Unsafe
  거의 항상 Checked
  Unsafe는 hot path 검증 후

콜백 → async 변환 5가지 패턴
  Result 콜백 → resume(with:)
  Optional + Error → 분기 처리
  성공/실패 분리 → 두 클로저
  cancellable → withTaskCancellationHandler
  알림/노티 → addObserver + cleanup

다음 챕터 예고
  05 → 협력적 스레드 풀 내부 동작
  06 → async let과 병렬
```

---

## 🤔 생각해볼 문제

**Q1.** 콜백이 호출되지 않을 수도 있는 라이브러리를 안전하게 async로 감싸려면?

**Q2.** `withCheckedContinuation` 안에서 동기적으로 resume을 부르는 게 안전한가? 비동기적으로만 불러야 하나?

**Q3.** `withTaskCancellationHandler`의 onCancel은 정확히 *어느 스레드/액터*에서 실행되는가? 그 안에서 무엇을 할 수 있고 무엇을 못 하는가?

> 💡 **해설**
>
> **Q1.** "콜백이 호출 안 될 수도 있다"는 가장 위험한 상황 — 영원한 일시정지로 이어지기 때문에. 해결책: (a) **타임아웃 추가**: `try await withThrowingTaskGroup(of: T.self) { group in group.addTask { try await wrapped() }; group.addTask { try await Task.sleep(for: .seconds(30)); throw TimeoutError() }; let first = try await group.next(); group.cancelAll(); return first! }`. 타임아웃이 먼저 만료되면 throw → continuation은 그대로 일시정지 상태로 leak되지만 *호출 트리는* 정리됨. 더 깔끔한 해결: (b) **타임아웃 + cancellation handler 결합**: cancellation handler에서 외부 라이브러리에 강제 중단을 보내고, continuation을 일종의 fallback으로 직접 throw. (c) **라이브러리 수정**: 가능하면 원본 라이브러리에 "콜백 보장"을 요청. (d) **wrapping 자체 회피**: 라이브러리가 신뢰할 수 없다면 별도 프로세스로 격리 또는 다른 라이브러리로 교체.
>
> **Q2.** 안전하다. `withCheckedContinuation`의 본문에서 *동기적으로* `cont.resume(...)`을 부르면 *동기 fast path*로 처리되어 caller가 워커 스레드를 양보하지 않고 그대로 다음 줄로 진행한다. 즉 suspend가 실제로 일어나지 않음. 예시:
> ```swift
> let x = await withCheckedContinuation { cont in
>     cont.resume(returning: 42)   // 동기 호출
> }
> // → 거의 동기 함수처럼 동작, suspend 없음
> ```
> 단 주의: 본문에서 *비동기 작업을 시작한 뒤* 그 작업의 콜백에서 resume을 부르는 게 일반적 패턴. 동기 resume이 가능하다는 것은 fast path 최적화로 활용 가능하다는 의미. *비동기로만* 부를 필요는 없다. 단 동일 함수 안에서 동기/비동기 resume이 *둘 다* 일어날 수 있는 코드는 race 가능성이 있어 주의.
>
> **Q3.** `onCancel`은 `Task.cancel()`을 호출한 *그 스레드/액터*에서 동기적으로 실행된다. 즉 호출자의 컨텍스트로 즉시 호출. 함의: (a) **operation은 여전히 다른 actor/스레드에서 진행 중일 수 있음** — onCancel과 operation이 동시 실행. (b) **race condition 주의** — onCancel에서 operation이 사용 중인 자원을 만지면 데이터 레이스. (c) **할 수 있는 일**: 외부 시스템에 cancel 신호 (URLSession.cancel(), DispatchSourceTimer.cancel(), file handle close 등). 이것들은 thread-safe하게 설계되어 있음. (d) **하지 못하는 일** (또는 위험한 일): operation의 actor에 속한 상태를 직접 만지기 — 격리 위반. 또 무거운 작업을 onCancel에서 하면 cancel 호출자(Task.cancel 호출 위치)가 막힘. 권장: onCancel은 *짧고 thread-safe*해야 함. 외부 자원에 atomic flag를 세팅하거나 cancellation token을 시그널링하는 정도. 실제 정리는 operation 본문에서 throw 시 catch block이나 defer로 처리.

---

<div align="center">

**[⬅️ 이전: 상태머신 변환](./03-state-machine.md)** | **[🏠 홈으로](../README.md)** | **[다음: 협력적 스레드 풀 ➡️](./05-cooperative-thread-pool.md)**

</div>
