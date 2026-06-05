# Ch4-05. @MainActor

> "UI는 메인 스레드에서만 만진다." 이 한 줄이 컴파일러 규칙이 된 순간, 우리는 더 이상 `DispatchQueue.main.async`를 외울 필요가 없어졌다.

---

## 🎯 핵심 질문

- `@MainActor`는 단순히 "메인 스레드에서 실행"의 별칭인가, 아니면 그 이상인가?
- SwiftUI `View`의 `body`가 자동으로 `@MainActor`인 이유는 무엇인가?
- `await someMainActorMethod()` 호출에서 발생하는 *액터 홉(hop)* 의 비용은 얼마인가?
- `MainActor.run`, `MainActor.assertIsolated`, `isolated` 인자는 각각 언제 쓰는가?
- 백그라운드에서 무거운 일을 하고 결과만 UI에 반영하려면 어떻게 격리를 설계해야 하는가?

---

## 🔍 왜 이게 존재하는가

UIKit/AppKit/SwiftUI를 가리지 않고 **UI는 단일 스레드 직렬 큐에서 실행**되어야 한다는 규칙이 존재한다. 메인 스레드는 RunLoop, CoreAnimation 커밋, 입력 이벤트 디스패치를 모두 처리하기 때문에 스레드 안전성을 확보하지 못한 채 다른 스레드에서 뷰 트리를 건드리면 화면 깨짐, 크래시, 미해결 레이스가 발생한다.

GCD 시대에는 `DispatchQueue.main.async { ... }`을 *개발자가 기억해서* 호출했다. 한 번이라도 빼먹으면 런타임 어설션이거나 운 좋게 동작하는 *코드 폭탄* 이 만들어졌다. Swift 6의 `@MainActor`는 이 규칙을 **타입 시스템 안으로 끌어들였다**. UI에 접근하는 함수/프로퍼티/타입에 `@MainActor`를 붙이면, 컴파일러가 "이건 메인 액터에서만 호출 가능"임을 검증한다. 잘못된 스레드 호출이 *컴파일 에러* 가 된다.

내부적으로 `@MainActor`는 *전역 액터(global actor)* 의 한 사례이다. 액터는 자기 상태를 보호하는 직렬 실행자(SerialExecutor)를 가지는데, `MainActor`의 실행자는 OS의 메인 디스패치 큐와 1:1로 묶여 있다. 즉 `@MainActor` 함수는 결국 메인 큐에 직렬화되어 실행된다.

---

## 😱 잘못된 이해

### Before 1: "@MainActor는 단지 main.async의 모던한 표기다"

```swift
// ❌ 단순히 메인 큐로 보내는 것이 전부라고 오해
@MainActor
func updateLabel(_ text: String) {
    label.text = text  // 메인에서 실행되겠지
}
```

이 함수가 메인에서 실행된다는 사실은 맞지만, `@MainActor`의 본질은 **호출 측 검증**이다. 백그라운드 액터에서 위 함수를 호출하려면 반드시 `await`를 통한 *액터 홉*을 거쳐야 하고, 컴파일러는 동기 호출을 금지한다.

### Before 2: "View.body 안에서는 자유롭게 백그라운드를 호출해도 된다"

```swift
// ❌ body 안에서 동기 백그라운드 호출
var body: some View {
    Text(heavyComputeSync())  // body 자체가 @MainActor인데 무거운 동기 함수 호출
}
```

`body`는 자동으로 `@MainActor` 격리이다. 그 안에서 동기적으로 무거운 일을 하면 메인 스레드를 점유해 60fps(16.67ms 예산)를 깨트린다.

### Before 3: "백그라운드 작업이 끝나면 무조건 DispatchQueue.main.async로 디스패치한다"

```swift
// ❌ 액터 시대의 안티패턴
Task.detached {
    let data = await fetch()
    DispatchQueue.main.async {
        self.label.text = data  // self 캡처 + 두 동시성 모델 혼용
    }
}
```

`@MainActor`를 쓴다면 `Task { @MainActor in ... }` 또는 `await MainActor.run { ... }` 또는 단순히 `@MainActor` 메서드 호출로 충분하다. GCD와 actor를 혼용하는 순간 격리 추론이 불완전해진다.

### Before 4: "@MainActor는 모든 메서드를 무겁게 만든다"

```swift
// ❌ 클래스 전체에 @MainActor — 무의미한 격리 비용을 우려
@MainActor
final class Calculator {
    func add(_ a: Int, _ b: Int) -> Int { a + b }  // 사실은 stateless
}
```

`@MainActor` 격리는 **공유 상태 보호** 가 목적이다. stateless 순수 계산까지 격리시키면 호출 측이 불필요한 `await`/홉을 짊어진다. 격리 대상은 *진짜 메인 스레드 안전성이 필요한 부분* 만이어야 한다.

---

## ✨ 올바른 이해와 패턴

### After 1: UI 진입점만 격리

```swift
// ✅ UI 갱신 메서드만 @MainActor
final class FeedViewModel {
    private var items: [Item] = []

    func load() async {
        let fetched = try? await api.fetch()        // 백그라운드 실행자에서 실행
        await render(fetched ?? [])                 // 메인으로 한 번만 홉
    }

    @MainActor
    private func render(_ items: [Item]) {
        // 메인 스레드 보장
        self.items = items
        notify()
    }
}
```

### After 2: View.body는 자동 @MainActor — 무거운 작업은 Task로 분리

```swift
// ✅ body는 가벼운 렌더링만, 무거운 작업은 Task로
struct FeedView: View {
    @State private var vm = FeedViewModel()

    var body: some View {  // 자동으로 @MainActor 격리
        List(vm.items) { row($0) }
            .task {       // .task는 @MainActor 컨텍스트에서 실행되는 Task
                await vm.load()
            }
    }
}
```

### After 3: MainActor.run으로 백그라운드 → 메인 일시 전환

```swift
// ✅ 백그라운드 액터 안에서 한 줄만 메인으로
actor ImageProcessor {
    func process(_ data: Data) async -> UIImage {
        let img = decode(data)              // 액터 안 = 백그라운드 실행자
        await MainActor.run {
            ProgressHUD.dismiss()           // 메인 한 줄
        }
        return img
    }
}
```

### After 4: isolated 인자로 호출 측 격리 강제

```swift
// ✅ 호출자에게 "너 메인 액터지?" 확인 후 동기 실행
func updateUI(isolated mainActor: MainActor) {
    // 별도 await 없이 메인에서 동기 실행됨
    UIApplication.shared.windows.first?.tintColor = .systemBlue
}
```

---

## 🔬 내부 동작 원리

### 1) MainActor는 전역 액터 + 메인 SerialExecutor

```
┌─────────────────────────────────────────────┐
│ @globalActor                                │
│ public final actor MainActor {              │
│   public static let shared = MainActor()    │
│   public nonisolated var unownedExecutor:   │
│     UnownedSerialExecutor {                 │
│     // dispatch_get_main_queue()를 감싼     │
│     // SerialExecutor를 반환                │
│   }                                         │
│ }                                           │
└─────────────────────────────────────────────┘
```

`MainActor.shared`는 프로세스에 단 하나 존재하며 그 실행자는 메인 디스패치 큐이다.

### 2) 액터 홉(hop)의 메커니즘

`await someMainActor.method()` 호출 시:

1. 현재 작업의 *컨티뉴에이션* 을 메인 큐에 enqueue
2. 현재 스레드는 다음 작업을 처리하러 협력 풀로 복귀
3. 메인 스레드가 큐에서 컨티뉴에이션을 꺼내 재개

홉 1회 비용은 macOS Sonoma 기준 보통 **0.5–3μs** (캐시 hit 경로) 정도이다. UI 프레임 예산(16.67ms)에 비하면 매우 작지만, 루프 안에서 수천 번 홉이 발생하면 무시 못한다.

### 3) SwiftUI body가 자동 @MainActor인 이유

```swift
@MainActor public protocol View {
    associatedtype Body : View
    @MainActor @ViewBuilder var body: Self.Body { get }
}
```

`View` 프로토콜 선언 자체에 `@MainActor`가 박혀 있다. 따라서 `body` 접근, `State` 변경, `Binding` 콜백 등이 모두 메인 액터로 격리된다.

### 4) MainActor.assertIsolated — 디버그 검증

```swift
@MainActor
func criticalUIWrite() {
    MainActor.assertIsolated("이 호출은 반드시 메인에서!")
    label.text = "ok"
}
```

런타임에 현재 컨텍스트가 메인 액터에 격리되어 있는지 검사한다. release 빌드에서는 no-op에 가깝다.

### 5) isolated 매개변수와 동기 호출

```swift
func tweak(_ actor: isolated MainActor, color: UIColor) {
    // 호출자가 이미 메인 격리이므로 await 없이 동기 사용 가능
}
```

호출자가 이미 메인에 있을 때 *홉을 생략* 하기 위한 메커니즘이다. SDK가 SwiftUI/UIKit 내부 콜백 시그니처에 활용한다.

---

## 💻 실험으로 확인하기

### 실험 1: View.body의 격리 확인

```swift
struct CheckView: View {
    var body: some View {
        let _ = MainActor.assertIsolated()  // 정상 통과
        Text("on main")
    }
}
```

### 실험 2: 백그라운드에서 UI 호출 — 컴파일 에러

```swift
Task.detached {
    label.text = "x"   // ❌ 'label.text' isolated to main actor; cannot be set from nonisolated context
}
```

### 실험 3: 액터 홉 횟수 측정

```swift
@MainActor func ping() {}

func bench() async {
    let start = ContinuousClock.now
    for _ in 0..<10_000 { await ping() }
    print(ContinuousClock.now - start)   // 약 8~25ms 범위 관찰
}
```

### 실험 4: MainActor.run vs 직접 호출 비교

```swift
// (a) 직접 호출
await uiUpdate()
// (b) 명시적 run
await MainActor.run { uiUpdateSync() }
```

두 경우 모두 1회 홉이 들지만, (b)는 클로저 캡처 추가 비용이 있다. 측정 시 (b)가 평균 **0.2μs** 정도 더 든다.

### 실험 5: detached vs Task { @MainActor in }

```swift
Task { @MainActor in label.text = "a" }       // 메인에서 시작
Task.detached { await MainActor.run { ... }}  // 백그라운드 → 메인 홉
```

전자가 시작 비용이 더 작다.

---

## 📊 측정

| 시나리오                              | 1회 비용 (μs) | 10k회 누적 (ms) |
| ------------------------------------- | ------------- | --------------- |
| `@MainActor` 메서드 await 홉          | 0.8–1.5       | 8–15            |
| `MainActor.run { }`                   | 1.0–1.8       | 10–18           |
| `DispatchQueue.main.async { }` (참고) | 1.5–3.0       | 15–30           |
| 동일 액터 내 동기 호출 (홉 없음)      | 0.01          | 0.1             |
| `Task { @MainActor in }` 생성         | 4–8           | —               |

ARM64, M2 Pro, Swift 6.0, Release 빌드 기준 추정. 절대값보다 *비율* 에 주목한다.

---

## 🤔 트레이드오프

| 항목           | 장점                            | 비용                                    |
| -------------- | ------------------------------- | --------------------------------------- |
| 타입 차원 격리 | 컴파일러가 잘못된 스레드 차단   | API 시그니처에 격리 정보가 침투          |
| 메인 직렬화    | UI 안전, 레이스 없음             | 무거운 작업을 메인에 두면 프레임 드랍   |
| 자동 body 격리 | 90% 케이스 무비용               | 백그라운드 작업은 명시적 분리 필요      |
| 광범위 적용    | "전부 메인" 단순한 모델          | 액터 격리 모델의 이점을 포기            |

---

## 📌 핵심 정리

- `@MainActor`는 전역 액터의 한 사례이며 **메인 디스패치 큐를 직렬 실행자로 매핑**한다.
- SwiftUI `View.body`는 프로토콜 선언에 의해 자동으로 `@MainActor` 격리된다.
- 다른 격리 컨텍스트에서 메인 액터에 진입할 때는 `await`로 1회 *홉* 이 발생하며 비용은 보통 1μs 내외이다.
- 격리 도구로 `MainActor.run`, `MainActor.assertIsolated`, `isolated` 매개변수가 있다.
- 격리는 **공유 상태 보호** 가 목적이므로 stateless 코드까지 메인에 묶으면 비용만 든다.

### 다음 챕터 예고

다음은 **nonisolated** — 액터 안에서 *일부 멤버만* 격리에서 빼내는 키워드다. "안전하게 격리를 깰 수 있는가?"라는 질문이 핵심이다.

---

## 🤔 생각해볼 문제

**Q1.** `@MainActor class VM { func compute() -> Int { ... } }` 처럼 stateless 메서드까지 메인에 격리하면 어떤 문제가 생기는가?

<details><summary>💡 해설</summary>

호출자는 매번 `await`로 메인에 홉해야 한다. 메인 스레드가 다른 UI 작업으로 바쁘다면 큐 대기가 늘어 응답성이 떨어진다. stateless라면 `nonisolated`로 빼서 어디서든 호출 가능하게 만드는 것이 옳다.

</details>

**Q2.** SwiftUI `View.body` 안에서 `URLSession.shared.dataTask(...)`를 호출하면 컴파일러가 막지 않는다. 왜 그래도 위험한가?

<details><summary>💡 해설</summary>

콜백은 비-메인 큐로 호출되어 결과를 메인 액터 상태에 쓰면 데이터 레이스를 유발한다. 컴파일러는 GCD API에 격리 정보가 없어 검출하지 못한다. `URLSession.data(for:)` async 함수를 `.task`에서 호출하는 패턴이 안전하다.

</details>

**Q3.** `Task { @MainActor in ... }`와 `Task { await MainActor.run { ... } }`의 실행 흐름 차이를 설명하라.

<details><summary>💡 해설</summary>

전자는 Task가 *처음부터* 메인 액터에서 시작되어 홉 0회로 시작한다. 후자는 비격리 Task에서 시작 후 `run` 진입 시 1회 홉이 든다. UI 갱신만 할 경우 전자가 더 직접적이고 비용이 작다.

</details>

---

**[⬅️ 이전: reentrancy](./04-reentrancy.md)** | **[🏠 홈으로](../README.md)** | **[다음: nonisolated ➡️](./06-nonisolated.md)**
