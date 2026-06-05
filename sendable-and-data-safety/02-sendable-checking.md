# Ch5-02. Sendable 검사

> 컴파일러는 어떤 타입을 *자동으로* Sendable로 인정하고, 어떤 경우에는 *명시 선언* 을 요구하며, `@unchecked Sendable`은 어떤 책임을 개발자에게 전가하는가? 검사 규칙을 손끝까지 이해해야 데이터 레이스에서 자유로워진다.

---

## 🎯 핵심 질문

- 컴파일러는 어떤 알고리즘으로 `Sendable` 적합성을 *자동 추론* 하는가?
- 값 타입이 자동 Sendable로 인정되는 정확한 조건은?
- 클래스 타입을 Sendable로 만들려면 어떤 조건이 필요한가?
- `@unchecked Sendable`은 *무엇을* 끄고 *무엇을* 약속하는가?
- 클로저 캡처 검사에서 흔히 빠지는 함정은?

---

## 🔍 왜 이게 존재하는가

`Sendable`은 *모든 격리 경계 통과 지점* 에서 컴파일러가 강제하는 제약이다. 이걸 *수동으로* 모든 타입에 붙이라고 하면 코드베이스 전체를 망친다. 그래서 Swift 컴파일러는 **자동 추론(automatic synthesis)** 을 한다. "이 타입은 멤버 구성으로 보아 안전하다"고 판단되면 별도 선언 없이도 Sendable로 인정한다.

자동 추론에는 한계가 있다:
- 참조 타입(class)은 *상속과 가변성* 때문에 자동으로 판단하기 어렵다.
- C 포인터, `OpaquePointer`, Objective-C 가변 타입 등은 컴파일러가 안전성을 입증할 방법이 없다.
- 내부적으로 `NSLock`이나 `os_unfair_lock`으로 동기화하는 타입은 *겉으로 보면* 가변이지만 *실제로는* 안전하다.

`@unchecked Sendable`은 이때 *마지막 탈출구* 다. 컴파일러에게 "내가 직접 동기화한다, 검사 끄고 받아들여라"라고 선언한다. 강력하지만 안전성 책임이 전적으로 개발자에게 넘어간다.

---

## 😱 잘못된 이해

### Before 1: "모든 struct는 자동 Sendable"

```swift
// ❌ class 멤버 때문에 자동 Sendable이 거부됨
class Token { var value = "" }
struct Auth { var token: Token }   // Sendable 아님!

func use(_ a: Auth) async {
    await actor.consume(a)   // ❌ Auth is not Sendable
}
```

자동 합성은 *모든 저장 멤버가 Sendable* 일 때만 작동한다.

### Before 2: "@unchecked Sendable을 붙이면 데이터 레이스가 사라진다"

```swift
// ❌ 동기화 없는 @unchecked Sendable → 진짜 레이스
final class Counter: @unchecked Sendable {
    var count = 0   // 보호 없음
    func inc() { count += 1 }
}
```

`@unchecked`는 *컴파일러 검사를 끌 뿐* 이다. 동기화는 개발자가 NSLock/Atomic으로 직접 해야 한다.

### Before 3: "internal한 사용은 자동 Sendable 검사에서 제외된다"

```swift
// ❌ public/internal과 무관하게 검사 적용
internal struct Internal {
    var ref: SomeMutableClass   // 여전히 Sendable 자동 합성 거부
}
```

가시성과 Sendable 검사는 무관하다. 격리 경계를 넘으면 internal 타입도 검사 대상이다.

### Before 4: "클로저는 캡처가 적으면 @Sendable 검사가 너그럽다"

```swift
// ❌ self 캡처 한 개만 있어도 검사
class VM {
    var value = 0
    func schedule() {
        Task { @Sendable in
            self.value += 1   // ❌ class self는 Sendable 아님 (기본)
        }
    }
}
```

캡처가 단 하나여도 *모든* 캡처가 Sendable이어야 한다.

---

## ✨ 올바른 이해와 패턴

### After 1: 자동 합성 조건을 만족하는 값 타입

```swift
// ✅ 모든 멤버가 Sendable → 별도 선언 불필요
struct Profile {
    let name: String
    let age: Int
    let tags: [String]      // Array<String>는 Sendable
}

// ✅ Sendable로 자동 인정됨
```

### After 2: enum의 자동 합성

```swift
// ✅ 모든 연관 값이 Sendable
enum Event {
    case login(userId: UUID)
    case logout
    case error(message: String)
}
// ✅ 자동 Sendable
```

### After 3: final + immutable class로 Sendable 명시

```swift
// ✅ final + 모두 let → Sendable 선언만 추가
final class Snapshot: Sendable {
    let id: UUID
    let createdAt: Date
    let data: Data
    init(id: UUID, createdAt: Date, data: Data) {
        self.id = id; self.createdAt = createdAt; self.data = data
    }
}
```

### After 4: @unchecked Sendable과 내부 동기화

```swift
// ✅ 내부 NSLock으로 직접 동기화 — 책임지고 @unchecked
import Foundation

final class ThreadSafeCounter: @unchecked Sendable {
    private var _count = 0
    private let lock = NSLock()

    func increment() {
        lock.lock(); defer { lock.unlock() }
        _count += 1
    }
    var count: Int {
        lock.lock(); defer { lock.unlock() }
        return _count
    }
}
```

### After 5: @Sendable 클로저는 Sendable 캡처만

```swift
// ✅ 캡처를 값 복사로
func schedule(item: String) {
    let snapshot = item   // 값 캡처
    Task { @Sendable in
        print(snapshot)   // ✅ String은 Sendable
    }
}
```

---

## 🔬 내부 동작 원리

### 1) 자동 합성 알고리즘 (struct/enum)

```
input: T = struct/enum
output: T is Sendable?

for each stored property/associated value p of T:
    if p.type is not Sendable:
        return NO
return YES
```

이 검사는 *재귀적* 이다. `struct A { let b: B }`라면 `B`의 Sendable 여부도 검사된다.

### 2) 클래스에 자동 합성이 없는 이유

```
class C { let x: Int }
class D: C { var y: Int }
```

`C`는 표면적으로 안전해 보이지만 `D`처럼 *가변 서브클래스* 가 존재할 수 있다. 컴파일러는 미래의 모든 서브클래스를 알 수 없으므로 자동 합성을 거부한다. 그래서 **`final`** 키워드가 필수다. final이면 서브클래스가 없다.

### 3) Sendable 적합성 판정 표

| 타입                      | 자동? | 조건                          |
| ------------------------- | ----- | ----------------------------- |
| `Int`, `Double`, `Bool`   | ✅    | 표준 라이브러리 명시         |
| `String`, `UUID`, `URL`   | ✅    | 표준 라이브러리 명시         |
| `Array<T>`                | 조건부 | `T: Sendable`                 |
| `Dictionary<K, V>`        | 조건부 | `K: Sendable, V: Sendable`    |
| `Optional<T>`             | 조건부 | `T: Sendable`                 |
| `struct` (단순)           | ✅    | 모든 멤버 Sendable             |
| `enum`                    | ✅    | 모든 연관 값 Sendable          |
| `actor`                   | ✅    | 항상                           |
| `final class`             | ❌    | 명시 선언, 모두 `let`, 멤버 Sendable |
| 비-final `class`          | ❌    | `@unchecked Sendable` 만 가능 |
| 함수 타입                 | ❌    | `@Sendable` 어트리뷰트 명시   |

### 4) @unchecked Sendable이 끄는 것 / 약속하는 것

```
끄는 것:
- 멤버 Sendable 검사
- let/var 검사
- final 검사

약속하는 것:
- 외부에서 어떤 동시 호출이 들어와도 데이터 레이스 없음
- 그 동기화는 개발자가 직접 보장
- 그 보장이 잘못되면 런타임 미정 동작
```

### 5) 클로저 캡처 검사

```swift
@Sendable () -> Void
```

이 클로저는 다음을 보장해야 한다:
1. 캡처된 모든 변수가 Sendable
2. 캡처된 변수가 `var`라면 `inout`이 아니어야 함 (값 복사)
3. `self`가 캡처되면 self의 타입이 Sendable

컴파일러는 클로저 본문을 *정적 분석* 하여 모든 캡처를 추적한다.

---

## 💻 실험으로 확인하기

### 실험 1: 자동 합성의 재귀적 검사

```swift
struct Inner { let x: Int }    // ✅ 자동 Sendable
struct Outer { let i: Inner }  // ✅ 자동 Sendable (재귀)

class Ref { var x = 0 }
struct Bad { let r: Ref }      // ❌ 자동 합성 거부
```

### 2: enum 연관 값 검사

```swift
class Mut { var x = 0 }

enum Result1 { case ok(Int), fail(String) }   // ✅
enum Result2 { case ok(Int), fail(Mut) }       // ❌ (Mut 비-Sendable)
```

### 실험 3: final class Sendable 선언

```swift
final class Imm: Sendable {
    let value: Int
    init(_ v: Int) { value = v }
}
// ✅ 컴파일
```

### 실험 4: @unchecked Sendable + 동기화 누락

```swift
final class Bad: @unchecked Sendable {
    var arr: [Int] = []
    func add(_ x: Int) { arr.append(x) }   // 보호 없음
}

let b = Bad()
await withTaskGroup(of: Void.self) { g in
    for i in 0..<1000 { g.addTask { b.add(i) } }
}
// 결과: arr.count == 1000이 아닐 수 있음 (데이터 레이스)
```

### 실험 5: @Sendable 클로저의 self 캡처

```swift
final class VM: Sendable {
    let id: UUID = UUID()           // let + Sendable
    func sched() {
        Task { @Sendable in
            print(self.id)         // ✅ VM이 Sendable, id가 let Sendable
        }
    }
}
```

---

## 📊 측정

| 측정 항목                                    | 값             | 비고                          |
| -------------------------------------------- | -------------- | ----------------------------- |
| 자동 합성 검사 (컴파일 시간 1타입당)         | 마이크로초 단위 | 의존 그래프 깊이에 비례        |
| `@unchecked Sendable`의 런타임 비용          | 0              | 마커 + 검사 비활성화           |
| NSLock 기반 카운터 증가                      | 30–80ns        | 잠금/해제 비용                 |
| 액터 기반 카운터 증가 (`await actor.inc()`)  | 800–1500ns     | 액터 홉 포함                   |
| 잘못된 `@unchecked` 사용 → 데이터 레이스 비율 | 100%           | TSan 즉시 검출                 |

`@unchecked`는 *빠르지만* 동기화 누락 시 즉시 깨진다.

---

## 🤔 트레이드오프

| 결정                       | 이점                              | 위험                                |
| -------------------------- | --------------------------------- | ----------------------------------- |
| 자동 합성에 맡기기         | 코드 깔끔, 안전 보장               | 가변 멤버 한 개만 있어도 거부        |
| `final class + Sendable`   | 클래스 의미 + 안전                | 모든 멤버 `let` 강제                 |
| `@unchecked Sendable`      | 마이그레이션 빠름                  | 개발자 동기화 책임, 위험            |
| 액터로 변환                | 가장 안전한 모델                   | 비동기 인터페이스 강제, await 비용  |

---

## 📌 핵심 정리

- **자동 합성** 은 `struct`/`enum`에 적용된다. 모든 저장 멤버/연관 값이 Sendable이면 별도 선언 없이 인정.
- **클래스** 는 자동 합성되지 않는다. `final + 모든 let + 모든 멤버 Sendable` 조건을 만족하면 `: Sendable` 명시 가능.
- `@unchecked Sendable`은 컴파일러 검사를 끄는 *책임 선언* 이다. NSLock 등 외부 동기화를 직접 제공해야 한다.
- **클로저** 는 `@Sendable` 어트리뷰트로 표시되며 *모든 캡처가 Sendable* 임을 컴파일러가 검사한다.
- 자동 합성 검사는 *재귀적* 이다 — 멤버의 멤버까지 추적한다.

### 다음 챕터 예고

다음은 **`@Sendable` 클로저** 의 심층 분석이다. Task 생성, AsyncStream, withCheckedContinuation 등 *경계를 넘는 클로저* 가 어떤 캡처 규칙을 따르고, 컴파일러가 어떻게 검사하는지 자세히 본다.

---

## 🤔 생각해볼 문제

**Q1.** `struct Container<T> { let value: T }`는 항상 Sendable인가?

<details><summary>💡 해설</summary>

아니다. **조건부** Sendable이다. `extension Container: Sendable where T: Sendable {}` 형태로 표현된다. `T`가 Sendable일 때만 `Container<T>`가 Sendable로 인정된다. 표준 라이브러리의 `Array`, `Optional`이 동일 방식을 쓴다.

</details>

**Q2.** `@unchecked Sendable`을 붙인 클래스의 모든 메서드 진입점에 `lock.lock()`이 있다면 충분한가?

<details><summary>💡 해설</summary>

대부분의 경우 충분하지만 *함수 인자로 받은 클로저가 잠금 안에서 외부 코드를 호출* 하면 데드락 가능성이 있다. 또한 `let` 프로퍼티만 반환하는 메서드는 잠금이 불필요하므로 잠금이 모든 메서드에 *균일* 할 필요는 없다. 핵심은 *공유 가변 상태에 접근하는 모든 경로* 에 동기화가 있는가이다.

</details>

**Q3.** Objective-C SDK가 비-Sendable 콜백 객체를 넘긴다. 어떻게 Swift 6에 통합하는가?

<details><summary>💡 해설</summary>

(1) `@preconcurrency import`로 SDK의 Sendable 검사를 약화 — 단기 해결. (2) 콜백 객체를 *값으로 변환* 한 후 Swift 영역으로 진입. (3) SDK를 wrap한 actor를 만들고 비동기 인터페이스로 노출. (4) `@unchecked Sendable` 래퍼 클래스로 SDK 객체를 감싸고 외부 잠금 추가.

</details>

---

**[⬅️ 이전: Sendable](./01-sendable.md)** | **[🏠 홈으로](../README.md)** | **[다음: @Sendable 클로저 ➡️](./03-sendable-closure.md)**
