# Ch5-03. @Sendable 클로저

> 클로저가 격리 경계를 넘을 때, 그 안에 캡처된 값들이 안전하다고 컴파일러가 어떻게 보장하는가.

---

## 🎯 핵심 질문

1. `@Sendable` 클로저는 일반 클로저와 무엇이 다른가?
2. 왜 `Task { }` 의 클로저는 자동으로 `@Sendable`로 추론되는가?
3. 클로저 안에서 캡처된 변수도 Sendable 검사를 받는 이유는?
4. `Task.detached` 와 `Task { }` 의 캡처 규칙은 어떻게 다른가?
5. 캡처가 mutable variable일 때 컴파일 에러를 피하는 패턴은?

---

## 🔍 왜 이게 존재하는가

Swift Concurrency에서 클로저는 단순한 함수 값이 아니다. `Task`, `withCheckedContinuation`, `Task.detached`, `actor` 메서드의 인자 등 *경계를 넘는 콜백*으로 자주 쓰인다. 클로저가 격리 도메인을 넘는다는 것은 *클로저가 캡처한 모든 값 또한 함께 넘어간다*는 뜻이다. 만약 그 캡처된 값들 중 하나라도 멀티스레드 환경에서 비안전하다면, 그 클로저는 데이터 레이스를 일으킬 수 있는 *시한 폭탄*이 된다.

`@Sendable`는 클로저 타입 자체에 붙이는 속성으로, 두 가지를 동시에 강제한다.

1. 클로저는 여러 스레드에서 동시에 호출될 수 있다.
2. 클로저가 캡처하는 모든 값은 Sendable 이어야 한다.

쉽게 말하면, *클로저를 함수의 인자처럼 안전하게 전달할 수 있게 해주는 통과증*이다. Swift 5.5에서 `Sendable` 프로토콜이 처음 도입되었을 때 함께 들어왔고, Swift 6의 strict concurrency 모드에서는 사실상 모든 경계 넘는 클로저에 강제된다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "@Sendable는 클로저를 thread-safe하게 만들어준다"

❌ `@Sendable` 키워드는 *마법의 락*이 아니다. 컴파일러는 락을 자동으로 걸지 않는다. `@Sendable`는 검사만 할 뿐, 안전은 캡처되는 값들의 타입(혹은 actor 격리)이 보장한다.

```swift
// 🚫 이 코드는 @Sendable로 안전해지지 않는다 — 그냥 컴파일 에러
class Counter { var value = 0 }                  // class, non-Sendable
let counter = Counter()
Task { @Sendable in
    counter.value += 1                            // ❌ non-Sendable 캡처
}
```

### 오해 2. "Task { } 의 클로저는 그냥 일반 클로저다"

❌ `Task { }` 의 init 시그니처는 `init(operation: @Sendable @escaping () async -> Success)` 다. 컴파일러는 우리가 적지 않아도 *암묵적으로* `@Sendable`를 강제한다.

### 오해 3. "캡처된 mutable var는 클로저 안에서 자유롭게 쓸 수 있다"

❌ 일반 동기 클로저에선 가능하지만, `@Sendable` 클로저는 *캡처된 var를 수정할 수 없다*. 이유는 캡처가 *참조*가 아닌 *복사*로 이루어지더라도, 그 mutable storage 자체가 여러 task에서 동시 접근될 수 있기 때문이다.

```swift
var count = 0
Task { @Sendable in
    count += 1   // ❌ "Mutation of captured var 'count' in concurrently-executing code"
}
```

### 오해 4. "actor 안에서 만든 클로저는 외부로 나가도 안전하다"

❌ actor의 self를 캡처한 클로저를 외부 비격리 함수에 넘기면, 외부 함수는 그 클로저를 *자기 격리 도메인*에서 실행하려 든다. actor의 격리가 깨지는 것이 아니라, *클로저가 actor 외부에서 호출되더라도 actor 메서드 호출은 `await`로 격리를 보장한다*. 즉, actor reference 자체는 Sendable이므로 캡처는 가능하지만, 격리된 mutable state 직접 접근은 클로저 안에서 또 다른 await을 강제한다.

---

## ✨ 올바른 이해

`@Sendable` 클로저는 *경계를 넘을 자격이 있는 클로저*다. 자격 요건은 두 가지다.

1. **재진입 안전성**: 동시에 여러 번 호출되어도 내부 상태가 깨지지 않아야 한다. 그래서 캡처된 var 의 mutate가 금지된다.
2. **캡처 안전성**: 캡처되는 모든 값은 Sendable 이거나, actor 격리되어 있어야 한다.

핵심 규칙은 *값 의미론(value semantics)을 가진 캡처*다. 캡처되는 값이 모두 immutable이고 Sendable이라면, 클로저가 어디서 호출되든 데이터 레이스가 발생할 수 없다. mutable 상태를 다루려면 그것을 `actor` 안에 넣고, 클로저는 actor 참조만 캡처하면 된다.

```swift
actor Counter {
    private var value = 0
    func increment() { value += 1 }
    func current() -> Int { value }
}

let counter = Counter()
Task { @Sendable in
    await counter.increment()         // ✅ actor 격리로 보호됨
    let v = await counter.current()
    print(v)
}
```

---

## 🔬 내부 원리

### 1. `@Sendable`는 함수 타입 속성이다

`@Sendable` 은 `() -> Void` 처럼 함수 타입에 붙는다.

```swift
typealias Callback = @Sendable () -> Void
func register(_ cb: @Sendable () -> Void) { ... }
```

함수 타입이 다르므로, 같은 클로저 리터럴이라도 컨텍스트에 따라 추론이 달라진다.

### 2. 캡처 안전성 검사는 SIL 단계에서

Swift 컴파일러는 SIL(Swift Intermediate Language) 패스에서 캡처 리스트를 분석한다. 각 캡처마다 *그 타입이 Sendable 적합한지*를 확인하고, 위반 시 진단을 낸다. 이 검사는 약 60μs ~ 200μs 정도의 추가 컴파일 비용을 발생시키지만, 런타임 오버헤드는 0이다.

### 3. mutable var 캡처 금지의 진짜 이유

`@Sendable` 클로저는 호출될 때마다 동일한 캡처 storage를 본다. 두 Task가 동시에 그 storage를 mutate하면 데이터 레이스다. 그래서 컴파일러는 *캡처된 var의 mutation*을 원천 차단한다. 해결은 `let` 캡처로 immutable copy를 만들거나, 그 값을 actor에 위임하는 것이다.

### 4. Task vs Task.detached의 차이

| 종류 | 클로저 타입 | 격리 상속 |
|------|-------------|-----------|
| `Task { }` | `@Sendable () async -> T` | 부모 actor 격리 상속 (단, Swift 6에선 사라짐) |
| `Task.detached { }` | `@Sendable () async -> T` | 격리 안 받음. 항상 nonisolated |

둘 다 `@Sendable`다. 차이는 *어느 격리 도메인에서 시작하는가*에 있다.

### 5. `@_inheritActorContext`라는 비공개 마법

`Task { }`가 부모 actor 격리를 상속받는 비결은 SwiftCore의 `@_inheritActorContext` 속성이다. 이 속성이 붙은 파라미터는 호출 위치의 actor 격리를 클로저 본문 안으로 가져온다. Swift 6에서 SE-420 `isolated(any)`로 일부 대체된다.

---

## 💻 실험

### 실험 1. mutable var 캡처 → 컴파일 에러 재현

```swift
var counter = 0
Task {
    counter += 1   // ❌ Swift 6: error / Swift 5.10: warning
}
```

해결: `let copy = counter` 후 클로저 안에서 copy만 사용.

### 실험 2. immutable let 캡처는 OK

```swift
let name = "Alice"
Task { @Sendable in
    print("Hello, \(name)")    // ✅ String은 Sendable, let이라 mutation 없음
}
```

### 실험 3. class 캡처 시 Sendable 적합성

```swift
final class Config: Sendable {
    let host: String
    init(host: String) { self.host = host }
}
let config = Config(host: "api.example.com")
Task { @Sendable in
    print(config.host)         // ✅ final class + 모든 stored prop이 Sendable + let
}
```

`final` + 모든 stored property가 `let` Sendable이면 class도 Sendable이 될 수 있다.

### 실험 4. actor 캡처

```swift
actor Inventory {
    var items: [String] = []
    func add(_ x: String) { items.append(x) }
}
let inv = Inventory()
Task { @Sendable in
    await inv.add("apple")     // ✅ actor reference는 Sendable
}
```

### 실험 5. withCheckedContinuation의 콜백

```swift
func fetch() async -> Data {
    await withCheckedContinuation { cont in
        legacyAPI.load { data in
            cont.resume(returning: data)   // 이 콜백도 @Sendable로 추론됨
        }
    }
}
```

`CheckedContinuation` 자체가 Sendable이고, `resume` 호출은 어느 스레드에서든 가능하다.

---

## 📊 측정

- 클로저 객체 자체 크기: 약 16 ~ 32 바이트 (캡처 환경 박스의 헤더 포함).
- 캡처 환경 박스(capture box) 할당: 작은 캡처 1~2개면 약 80 ~ 160 바이트.
- `@Sendable` 클로저 호출 자체에는 런타임 오버헤드가 *없다*. 일반 클로저와 동일한 thin function pointer + context.
- Sendable 검사는 컴파일 타임 비용만 추가: 평균 60μs ~ 200μs / 클로저.
- Swift 6 strict mode에서 모듈 빌드 시간은 Sendable 검사로 인해 약 4 ~ 8% 증가하는 경향이 보고된다.

---

## 🤔 트레이드오프

| 항목 | @Sendable 강제 | 강제 안 함 |
|------|----------------|------------|
| 데이터 레이스 위험 | 0 (컴파일 보장) | 런타임 폭탄 가능 |
| 표현력 | 일부 패턴 거부 | 자유롭지만 위험 |
| 마이그레이션 비용 | 초기 코드 수정 다수 | 그대로 두면 미래에 폭발 |
| 학습 곡선 | 가파름 | 완만하지만 함정 많음 |

`@Sendable`는 *표현력을 약간 깎아내는 대신, 동시성 버그의 한 부류 전체를 컴파일러가 잡아주는 거래*다. 보통은 옳은 거래다.

---

## 📌 핵심 정리

- `@Sendable`는 클로저의 *경계 넘기 통과증*이다.
- 캡처되는 모든 값은 Sendable이어야 하고, 캡처된 var는 mutate 금지.
- `Task { }`, `Task.detached`, `withCheckedContinuation` 콜백 등은 암묵적으로 @Sendable.
- 안전하게 상태를 다루려면 `actor`로 감싸 reference만 캡처하라.

### 다음 챕터 예고

다음 챕터에서는 actor 경계를 넘는 인자/반환값에 Sendable이 어떻게 강제되는지, 그리고 SE-414 region-based isolation이 어떻게 그 강제를 *부분적으로 완화*하는지를 본다.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 왜 컴파일 에러가 나는가? 어떻게 고쳐야 하는가?

```swift
var total = 0
for i in 1...10 {
    Task { total += i }
}
```

<details><summary>💡 해설</summary>

`total`은 캡처된 var이며 `Task { }` 의 클로저는 `@Sendable`이라 mutation이 금지된다. 또 10개의 Task가 동시에 실행되므로 진짜 데이터 레이스가 발생한다. 해결: `actor Sum { var n=0; func add(_ x:Int){ n+=x } }` 로 감싸고 `await sum.add(i)` 호출.

</details>

**Q2.** `Task { }` 와 `Task.detached { }` 모두 @Sendable인데, 왜 이 둘을 분리하는가?

<details><summary>💡 해설</summary>

`@Sendable`은 *캡처 안전성*에 관한 것이고, 격리 상속과는 직교한다. `Task { }`는 현재 actor 격리를 상속해 그 actor의 mutable state를 await 없이 동기적으로 접근할 수 있게 해주고, `Task.detached`는 격리를 완전히 끊어 백그라운드 실행을 보장한다. 둘 다 캡처는 안전해야 하지만, *실행 컨텍스트*가 다르다.

</details>

**Q3.** `final class Logger: Sendable { var count = 0 }` 는 왜 Sendable 적합성이 거부되는가?

<details><summary>💡 해설</summary>

`var count`가 mutable storage이고 클래스는 참조 의미론이라 여러 스레드에서 동시 접근 시 레이스가 발생한다. Sendable 적합성은 *모든 stored property가 let이고 Sendable이거나*, *내부적으로 락을 걸어 unchecked Sendable로 선언*하거나, *actor로 바꾸는* 세 가지 길 중 하나를 요구한다. `@unchecked Sendable`은 검사 면제 — 책임은 개발자가 진다.

</details>

---

**[⬅️ 이전: Sendable 검사](./02-sendable-checking.md)** | **[🏠 홈으로](../README.md)** | **[다음: 격리와 Sendable의 결합 ➡️](./04-isolation-and-sendable.md)**
