# Ch5-01. Sendable

> 액터 격리가 "어디서 실행되는가"를 정한다면, `Sendable`은 "이 값을 다른 격리 영역으로 *건네줘도 안전한가*"를 정한다. 마커 하나로 컴파일러는 모든 격리 경계마다 같은 질문을 던진다.

---

## 🎯 핵심 질문

- `Sendable`은 왜 *마커 프로토콜(marker protocol)* 인가?
- 컴파일러가 액터 경계에서 정확히 어느 시점에 `Sendable` 준수를 요구하는가?
- 어떤 타입이 *자동으로* Sendable인가? 어떤 타입이 명시 선언을 요구하는가?
- 참조 타입이 Sendable이 되려면 어떤 조건이 필요한가?
- `@Sendable` 클로저와 `Sendable` 타입의 차이는?

---

## 🔍 왜 이게 존재하는가

액터는 자기 상태를 격리해 동시 접근으로부터 보호한다. 그러나 액터끼리 또는 액터-Task 사이에 *값을 주고받지* 않으면 시스템이 작동하지 않는다. 문제는 이것이다:

> "이 값을 다른 스레드로 옮긴 뒤에도, 양쪽이 데이터 레이스 없이 다룰 수 있는가?"

값 타입이라도 내부에 가변 참조를 담고 있다면 위험하다. `struct Box { var ref: MutableClass }` 같은 형태에서 `ref`는 양쪽에서 동시 변이 가능하다. 그래서 단순히 "값 타입이니 안전"이 아니라 *재귀적* 안전성 검사가 필요하다.

`Sendable`은 이 질문에 *타입 시스템 수준* 의 답을 부여하는 마커다. 어떤 타입이 `Sendable`을 준수하면 컴파일러는 그 값을 **액터 경계 너머로 넘기는 호출** 을 통과시킨다. 준수하지 않으면 *컴파일 에러*. `Sendable`은 런타임에 아무런 코드도 생성하지 않으므로 *zero-cost* 안전 표시다.

---

## 😱 잘못된 이해

### Before 1: "값 타입이면 무조건 Sendable"

```swift
// ❌ struct 안에 가변 참조가 숨어 있음
final class Counter { var count = 0 }
struct Wrapper { var counter: Counter }      // counter는 참조

func sendToActor(_ w: Wrapper) async {
    await someActor.consume(w)  // ❌ Wrapper conforms to Sendable? No.
}
```

`Wrapper`는 값 타입이지만 *Sendable이 아닌 멤버* 를 가져 자동 합성이 거부된다.

### Before 2: "클래스는 절대 Sendable이 될 수 없다"

```swift
// ❌ 모든 class를 Sendable 불가로 단정
final class Token {
    let value: String          // 모두 let, 불변
    init(_ s: String) { value = s }
}
```

사실 `final class + 불변 저장 프로퍼티 + 모든 멤버 Sendable` 조건을 만족하면 Sendable로 선언할 수 있다.

### Before 3: "Sendable은 그냥 형식적 표시이므로 아무 데나 붙이면 된다"

```swift
// ❌ 가변 상태를 가진 class에 강제 Sendable
final class Cache: @unchecked Sendable {
    var dict: [String: Data] = [:]   // 보호 없음!
}
```

`@unchecked Sendable`은 *컴파일러 검사를 끄는* 선언이다. 외부 동기화(NSLock 등)를 직접 제공해야 한다. 표시만으로 안전해지지 않는다.

### Before 4: "Sendable은 런타임 검사를 한다"

```swift
// ❌ 마커 프로토콜에는 witness table이 없음
if value is Sendable { ... }   // 사실상 동작 안 함, 경고 발생
```

마커 프로토콜은 *컴파일 타임 전용* 이라 런타임 캐스팅 의미가 없다. 그래서 `protocol Sendable` 옆에 `@_marker` 어트리뷰트가 붙는다.

---

## ✨ 올바른 이해와 패턴

### After 1: 값 타입이 멤버까지 모두 Sendable일 때 자동 준수

```swift
// ✅ Int, String, UUID는 모두 Sendable → User도 자동 Sendable
struct User {
    let id: UUID
    let name: String
    let age: Int
}

func use(_ u: User) async {
    await actor.consume(u)   // ✅ 경계 통과 OK
}
```

### After 2: 불변 final class를 Sendable로 선언

```swift
// ✅ final + 모두 let + 모든 멤버 Sendable → 안전
final class Config: Sendable {
    let baseURL: URL
    let timeoutSeconds: Int
    init(baseURL: URL, timeoutSeconds: Int) {
        self.baseURL = baseURL
        self.timeoutSeconds = timeoutSeconds
    }
}
```

### After 3: actor는 자동 Sendable

```swift
// ✅ actor는 정의상 격리 → 자동 Sendable
actor Repository { var users: [User] = [] }

func pass(_ r: Repository) async {
    await otherActor.use(r)  // ✅ 별 처리 없이 통과
}
```

### After 4: @Sendable 클로저 — 격리 경계를 넘는 클로저

```swift
// ✅ Task에 넘기는 클로저는 @Sendable이어야 함
func schedule(_ work: @Sendable () -> Void) {
    Task { work() }
}

schedule {
    print("hello")  // 캡처가 모두 Sendable이어야 컴파일 통과
}
```

`@Sendable` 클로저는 *캡처된 모든 값* 이 Sendable임을 컴파일러가 검사한다.

---

## 🔬 내부 동작 원리

### 1) 마커 프로토콜 — witness table 없음

```swift
@_marker public protocol Sendable {}
```

일반 프로토콜은 *witness table* (동적 디스패치용 메서드 테이블)을 가진다. 마커 프로토콜은 메서드가 없어 테이블이 없다. 그래서:

- 런타임 캐스팅(`as? Sendable`) 불가
- `Self` 제약으로만 사용
- *zero-cost* — 코드 크기/실행 시간 영향 0

### 2) 컴파일러가 Sendable을 요구하는 지점

```
┌─────────────────────────────────────────────────┐
│ 액터/격리 경계를 넘는 호출 지점                  │
│   - await actor.method(value)  → value: Sendable │
│   - Task { capture }            → capture: Send  │
│   - withCheckedContinuation     → result: Send   │
│   - AsyncStream.yield(value)    → value: Sendable│
│   - @MainActor function 인자    → 인자: Sendable │
└─────────────────────────────────────────────────┘
```

### 3) 자동 합성 규칙

| 타입 종류                | 자동 Sendable 조건                              |
| ------------------------ | ----------------------------------------------- |
| `struct` / `enum`        | 모든 저장 멤버(연관 값 포함)가 Sendable          |
| `actor`                  | 항상 Sendable                                    |
| `final class`            | 모든 저장 멤버가 `let` + Sendable, 상속 없음     |
| 비-final `class`         | 자동 합성 불가 (서브클래스 가변성 미정)           |
| 함수 타입                | `@Sendable` 어트리뷰트 명시 시                   |
| 튜플                     | 모든 요소가 Sendable                             |

### 4) 제네릭 타입의 조건부 Sendable

```swift
// 표준 라이브러리 예시
extension Array: Sendable where Element: Sendable {}
extension Optional: Sendable where Wrapped: Sendable {}
extension Dictionary: Sendable where Key: Sendable, Value: Sendable {}
```

`Array<Int>`는 Sendable이지만 `Array<MutableClass>`는 아니다. 컴파일러가 정확히 추적한다.

### 5) 표준 타입의 Sendable 여부 (대표 사례)

```
✅ Sendable
   Int, Double, Bool, String, UUID, URL, Date,
   Data, IndexPath, CharacterSet, NSObject 일부(불변),
   Optional<Sendable>, Array<Sendable>, Dictionary<S,S>

❌ 기본 Sendable 아님
   NSMutableArray, NSMutableDictionary, NSMutableString,
   class 기반 가변 컬렉션,
   사용자 정의 가변 class (별도 @unchecked Sendable 필요)
```

---

## 💻 실험으로 확인하기

### 실험 1: 값 타입 자동 Sendable

```swift
struct Point { var x: Double; var y: Double }

func passToActor(_ p: Point) async {
    await actor.consume(p)  // ✅
}
```

### 실험 2: 비-Sendable 멤버 검출

```swift
final class Mut { var x = 0 }
struct Wrap { var m: Mut }

func send(_ w: Wrap) async {
    await actor.consume(w)
    // ❌ 'Wrap' is not Sendable; 'Mut' is not Sendable
}
```

### 실험 3: final + let class → Sendable 가능

```swift
final class Settings: Sendable {
    let theme: String
    let fontSize: Int
    init(theme: String, fontSize: Int) {
        self.theme = theme; self.fontSize = fontSize
    }
}
```

### 실험 4: @Sendable 클로저 검사

```swift
var counter = 0
let work: @Sendable () -> Void = {
    counter += 1   // ❌ 'counter' is mutable; cannot be captured by @Sendable
}
```

### 실험 5: 마커 프로토콜의 한계

```swift
let v: Any = 42
if v is Sendable {            // ⚠️ 경고: marker protocol 런타임 검사 의미 없음
    print("won't be reached")
}
```

---

## 📊 측정

| 측정 항목                                    | 값            | 비고                          |
| -------------------------------------------- | ------------- | ----------------------------- |
| `Sendable` 적합성 검사 (컴파일 타임)         | 0ns 런타임    | zero-cost 마커                |
| `Sendable` witness table 크기                | 0 byte        | 마커 프로토콜은 테이블 없음   |
| 값 타입 액터 경계 전달 (`Int`)               | ≈ 0           | 레지스터/스택 복사            |
| 큰 struct 전달 (`User` 64B)                  | 약 8–15ns     | 메모리 복사                   |
| `@Sendable` 클로저 캡처 검사 (컴파일)         | 수십 ms 단위   | 빌드 시간에만 영향            |

`Sendable`은 **런타임 비용 0** 이며 모든 비용은 컴파일 타임에 흡수된다.

---

## 🤔 트레이드오프

| 결정                       | 이점                            | 비용                              |
| -------------------------- | ------------------------------- | --------------------------------- |
| Sendable 적극 채택          | 컴파일 타임 데이터 레이스 차단   | 기존 가변 class API 리팩토링 필요 |
| `@unchecked Sendable` 사용  | 빠른 마이그레이션                | 개발자가 동기화 책임              |
| 값 타입 우선 설계           | 자동 합성, 안전                  | API 표현 제약                     |
| 클래스 기반 모델 유지       | 기존 코드 호환                   | 경계마다 손수 검증 필요            |

---

## 📌 핵심 정리

- `Sendable`은 *마커 프로토콜* 로 **컴파일 타임에만** 검사된다. 런타임 비용은 0이다.
- 컴파일러는 액터 경계, Task 캡처, AsyncStream 전송 등 *경계 통과 지점마다* `Sendable` 준수를 요구한다.
- 자동 합성: `struct`/`enum`은 모든 멤버가 Sendable이면 자동, `actor`는 항상, `final class`는 모두 `let`일 때 가능.
- 표준 라이브러리는 `Array`, `Optional`, `Dictionary` 등을 **조건부 Sendable** 로 확장한다.
- `@Sendable` 클로저는 *캡처된 모든 값* 이 Sendable임을 강제한다.

### 다음 챕터 예고

다음은 **Sendable 적합성 검사의 세부 규칙** — 컴파일러가 *어떻게* 자동 합성하는가, `@unchecked Sendable`로 수동 선언할 때 *무엇을 책임지는가* 를 다룬다.

---

## 🤔 생각해볼 문제

**Q1.** `final class Holder { let array: [Int] }`는 자동 Sendable인가? 이유는?

<details><summary>💡 해설</summary>

`final` + `let` + 멤버 `[Int]`가 Sendable. 세 조건 모두 만족하므로 *Sendable로 선언만 하면* 컴파일러가 받아준다. 자동 합성은 클래스에는 적용되지 않으므로 명시적 `: Sendable` 선언이 필요하다.

</details>

**Q2.** `Sendable`이 마커 프로토콜인 덕분에 얻는 구체적 이득은 무엇인가?

<details><summary>💡 해설</summary>

(1) 런타임 비용 0 — witness table 없음. (2) 바이너리 크기 증가 없음. (3) 적합성 검사가 컴파일 타임으로 한정되므로 런타임 동작 변경 없음. 만약 일반 프로토콜이었다면 모든 Sendable 타입에 빈 vtable이 추가되어 코드 크기가 부풀었을 것이다.

</details>

**Q3.** SDK에서 받은 *비-Sendable* 타입을 액터 경계로 넘겨야 한다. 어떤 선택지가 있는가?

<details><summary>💡 해설</summary>

(1) 값을 직렬화/복사해 Sendable 형태로 변환 — 가장 안전. (2) `@unchecked Sendable` 래퍼 타입을 만들고 내부 동기화 책임지기 — 단기 해결. (3) SDK에 PR을 보내 Sendable 적합성을 추가. (4) 비동기 인터페이스 대신 액터 내부에서 직접 생성·소유하도록 설계 변경.

</details>

---

**[⬅️ 이전: global actor](../actor-and-isolation/07-global-actor.md)** | **[🏠 홈으로](../README.md)** | **[다음: Sendable 검사 ➡️](./02-sendable-checking.md)**
