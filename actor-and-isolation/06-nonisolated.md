# Ch4-06. nonisolated

> 액터는 모든 멤버를 격리한다 — *기본은 그렇다*. 하지만 진실로 안전한 멤버까지 격리해 두면 호출 측에 불필요한 비용을 떠넘긴다. `nonisolated`는 "이건 격리 없이도 안전하다"를 *증명* 하는 키워드다.

---

## 🎯 핵심 질문

- `nonisolated`는 정확히 무엇을 "격리에서 빼내는가"?
- 어떤 멤버가 안전하게 `nonisolated`일 수 있는가?
- `Hashable`, `CustomStringConvertible` 같은 프로토콜 준수에서 왜 `nonisolated`가 필요한가?
- `nonisolated`를 잘못 쓰면 어떤 데이터 레이스가 만들어지는가?
- `nonisolated(unsafe)`는 무엇이고 언제만 쓰여야 하는가?

---

## 🔍 왜 이게 존재하는가

액터는 자기 모든 인스턴스 멤버에 *암묵적 격리* 를 적용한다. `actor Bank { var balance: Int }` 라고만 써도 `balance` 접근은 외부에서 `await`를 요구한다. 안전을 위해 비용을 지불하는 것이다.

그러나 액터 안에도 **격리가 불필요한 멤버** 가 있다:

- `let` 상수 — 초기화 이후 변하지 않으므로 동시 읽기에 안전
- 순수 계산 함수 — 가변 상태에 접근하지 않음
- 프로토콜 요구사항 — `Hashable.hashValue`, `Equatable.==` 등은 `nonisolated` 컨텍스트에서 호출됨

이 멤버들까지 격리시키면:
1. 호출자는 `await` 비용을 떠안고
2. 프로토콜 시그니처와 충돌하며 (`Hashable`은 동기 요구사항)
3. 불필요한 액터 홉으로 인해 코드가 *과대 직렬화* 된다

`nonisolated`는 컴파일러에게 "이 멤버는 격리 없이도 데이터 레이스 없음을 증명할 수 있다"고 선언한다. 컴파일러는 이 선언을 받아들이되, *해당 멤버가 가변 상태에 접근하지 않음* 을 정적으로 검증한다.

---

## 😱 잘못된 이해

### Before 1: "nonisolated는 그냥 async를 안 써도 되게 해주는 키워드"

```swift
// ❌ 가변 상태를 읽는데 nonisolated를 붙임 → 컴파일 에러
actor Counter {
    var count = 0
    nonisolated func get() -> Int {
        return count  // ❌ 'count' isolated to Counter; cannot be accessed from nonisolated
    }
}
```

`nonisolated`는 격리를 풀어주는 *허락증* 이 아니라 *안전 증명* 이다. 가변 상태에 접근하면 컴파일러가 거절한다.

### Before 2: "let 프로퍼티는 항상 자동으로 nonisolated 아닌가?"

```swift
// ❌ 자동이라 착각하면 외부 동기 접근에서 에러
actor Player {
    let id: UUID = UUID()
}

func describe(_ p: Player) {
    print(p.id)  // ❌ 'id' isolated to Player
}
```

값 타입 `let`은 자동으로 nonisolated지만, **참조 타입(액터)의 `let` 프로퍼티는 명시적으로 `nonisolated`를 붙여야 한다**.

### Before 3: "내부 잠금(NSLock)으로 동기화하니 nonisolated 메서드 안에서 가변 상태 읽어도 OK"

```swift
// ❌ NSLock 기반 보호는 액터 격리 모델 밖
actor Cache {
    private var dict: [String: Data] = [:]
    private let lock = NSLock()

    nonisolated func read(_ key: String) -> Data? {
        lock.lock()
        defer { lock.unlock() }
        return dict[key]   // ❌ dict는 격리 상태, nonisolated에서 접근 불가
    }
}
```

액터 안의 상태를 외부 잠금으로 보호하는 것은 *모델 위반* 이다. 잠금을 쓸 거라면 액터가 아니라 `final class + @unchecked Sendable`로 가야 한다.

### Before 4: "Hashable 준수에 nonisolated 안 붙여도 SDK가 알아서 해주겠지"

```swift
// ❌ 격리된 hashValue는 Hashable 요구사항을 만족 못함
actor User: Hashable {
    let id: UUID
    var name: String

    func hash(into hasher: inout Hasher) { hasher.combine(id) }  // ❌
    static func ==(l: User, r: User) -> Bool { l.id == r.id }     // ❌
}
```

`Hashable`은 동기 요구사항이므로 격리된 메서드로 충족할 수 없다. `nonisolated`를 붙이고 `let` 멤버만 사용해야 한다.

---

## ✨ 올바른 이해와 패턴

### After 1: 불변 멤버만 다루는 nonisolated 메서드

```swift
// ✅ let id, 순수 계산만 — 안전
actor Player: Hashable {
    let id: UUID

    nonisolated func hash(into hasher: inout Hasher) {
        hasher.combine(id)
    }
    nonisolated static func ==(l: Player, r: Player) -> Bool {
        l.id == r.id
    }
}
```

### After 2: nonisolated let 프로퍼티

```swift
// ✅ 액터 외부에서 동기로 읽을 수 있는 메타데이터
actor Session {
    nonisolated let id: UUID
    nonisolated let createdAt: Date
    private var messages: [Message] = []   // 이건 격리됨

    init() {
        id = UUID()
        createdAt = Date()
    }
}
```

### After 3: Sendable 준수와 결합

```swift
// ✅ actor는 자동으로 Sendable, nonisolated 멤버는 외부 sync 접근 가능
actor Token: Sendable {
    nonisolated let raw: String
    private var lastUsedAt: Date = .now

    nonisolated var description: String { "Token(\(raw.prefix(4))...)" }
}
```

### After 4: nonisolated 비동기 메서드로 다시 자기 액터에 await

```swift
// ✅ 외부에서 동기 진입점 → 내부에서 비동기 격리 진입
actor BankAccount {
    private var balance: Int = 0

    nonisolated func makeWithdrawalTask(amount: Int) -> Task<Void, Never> {
        Task {
            await self.withdraw(amount)
        }
    }

    private func withdraw(_ amount: Int) { balance -= amount }
}
```

---

## 🔬 내부 동작 원리

### 1) 격리 검사기 — 컴파일러의 결정 트리

```
멤버 선언 시:
  ┌─────────────────────────────────────┐
  │ 1. nonisolated 어노테이션 있는가?    │
  └─────┬───────────────────────────────┘
        │
   yes  ├── 2. 메서드 본문이 self의 가변 멤버 접근하는가?
        │       ├── yes → ❌ 컴파일 에러
        │       └── no  → ✅ nonisolated 컨텍스트
        │
    no  └── → 액터 격리 컨텍스트 (기본)
```

### 2) let 프로퍼티가 자동 nonisolated가 *아닌* 이유

값 타입의 `let`은 복사되므로 안전하지만, 액터의 `let` 프로퍼티가 **참조 타입**(예: `let cache: SharedCache`)을 담는다면 해당 참조의 가변성이 노출된다. 그래서 Swift는 명시적 `nonisolated`를 요구하여 *개발자가 한 번 더 보게* 만든다.

### 3) nonisolated와 Sendable의 결합

```swift
actor X {
    nonisolated let data: SomeType  // SomeType이 Sendable이어야 함
}
```

nonisolated 멤버는 외부에서 동시 접근될 수 있으므로 그 타입이 `Sendable`이어야 한다. 컴파일러가 이를 검사한다.

### 4) nonisolated(unsafe) — 책임 전가

```swift
actor Y {
    nonisolated(unsafe) var counter: Int = 0
}
```

이 선언은 "내가 외부에서 동기화한다"는 *명시적 책임* 이다. 컴파일러는 더 이상 안전성 검사를 하지 않는다. NSLock, Atomics 등으로 직접 보호할 때만 쓰며 *극히 드문* 경우다.

### 5) 격리 추론과 프로토콜 요구사항

`Hashable`, `Equatable`, `CustomStringConvertible`, `CustomDebugStringConvertible` 등은 모두 *동기 요구사항* 이다. 액터가 이런 프로토콜을 준수하려면 해당 멤버를 `nonisolated`로 표시해야 한다. Swift 6에서는 일부 표준 프로토콜에 대해 *자동 nonisolated 추론* 이 적용되지만, 안전을 위해 명시 권장된다.

---

## 💻 실험으로 확인하기

### 실험 1: 가변 상태 접근 시 컴파일 에러

```swift
actor Box {
    var x = 0
    nonisolated func read() -> Int { x }  // ❌ 에러: 'x' isolated
}
```

### 실험 2: let 프로퍼티의 nonisolated 동기 접근

```swift
actor User {
    nonisolated let id: UUID = UUID()
}
let u = User()
print(u.id)  // ✅ await 없이 동기 접근
```

### 실험 3: Hashable 준수로 Set에 담기

```swift
actor Item: Hashable {
    nonisolated let key: String
    init(_ k: String) { key = k }
    nonisolated func hash(into h: inout Hasher) { h.combine(key) }
    nonisolated static func ==(l: Item, r: Item) -> Bool { l.key == r.key }
}

let set: Set<Item> = [Item("a"), Item("b")]   // ✅ 정상 컴파일
```

### 실험 4: nonisolated 메서드가 self 액터에 다시 await

```swift
actor Logger {
    private var lines: [String] = []
    nonisolated func enqueueAsync(_ s: String) {
        Task { await self.append(s) }
    }
    private func append(_ s: String) { lines.append(s) }
}
```

### 실험 5: nonisolated 메서드 호출 비용 측정

```swift
actor A { nonisolated func noop() {} }

let a = A()
let t0 = ContinuousClock.now
for _ in 0..<1_000_000 { a.noop() }  // 동기 호출 — 홉 없음
print(ContinuousClock.now - t0)      // ≈ 수 ms 수준
```

동기 호출은 액터 홉 비용이 0이다. 일반 격리 메서드 await의 1μs 대비 **약 50–100배 빠르다**.

---

## 📊 측정

| 호출 형태                            | 1회 비용 (ns) | 적합 사용 사례               |
| ------------------------------------ | ------------- | ---------------------------- |
| 격리된 동기 메서드 (`await x()`)     | 800–1500      | 가변 상태 접근                |
| `nonisolated func` 동기 호출         | 10–30         | 불변 데이터, 프로토콜 요구    |
| `nonisolated let` 프로퍼티 접근      | 5–15          | id, createdAt 같은 메타데이터 |
| `nonisolated(unsafe)` 직접 접근      | 5–10          | 외부 동기화된 카운터 등       |
| `await actor.property` 격리 접근     | 800–1500      | 일반 가변 프로퍼티            |

---

## 🤔 트레이드오프

| 결정                | 이점                            | 위험                                    |
| ------------------- | ------------------------------- | --------------------------------------- |
| 적극적 `nonisolated` | 호출 측 비용 감소, API 자연스러움 | 잘못 쓰면 데이터 레이스 가능성          |
| 모두 격리 유지       | 가장 안전, 추론 단순             | await 비용 누적                         |
| `nonisolated(unsafe)` | 최후의 탈출구                   | 컴파일러 보호 없음, 개발자 책임 전적    |

---

## 📌 핵심 정리

- `nonisolated`는 액터 안에서 **격리 없이도 안전한 멤버** 를 컴파일러에게 *증명* 하는 키워드다.
- 안전한 사용 사례: `let` 상수, 순수 계산, `Sendable` 멤버만 다루는 메서드, `Hashable`/`Equatable` 같은 동기 프로토콜 요구사항.
- 가변 상태에 접근하면 컴파일러가 거절한다 — `nonisolated`는 *우회 수단이 아니다*.
- `nonisolated(unsafe)`는 외부 동기화를 직접 책임진다는 명시적 선언이며 극히 신중하게 사용한다.
- 호출 비용은 일반 격리 메서드 대비 **50배 이상** 빠르다.

### 다음 챕터 예고

다음은 **전역 액터(global actor)** — `@MainActor`처럼 *프로세스 전역에서 단 하나의 직렬 실행자* 를 공유하는 도메인 격리 메커니즘이다. 데이터베이스, 네트워크, 캐시 같은 도메인 단위 직렬화에 어떻게 쓰는지 다룬다.

---

## 🤔 생각해볼 문제

**Q1.** `actor X { let cache: NSCache<...> }`에서 `cache`를 `nonisolated`로 노출하면 어떤 위험이 있는가?

<details><summary>💡 해설</summary>

`NSCache`는 내부적으로 스레드 안전하므로 외부 동시 접근 자체는 OK다. 다만 `NSCache`가 `Sendable`이 아니라면 컴파일러가 막는다. 또한 캐시가 액터의 *논리적 상태* 와 연관된다면 nonisolated 노출이 모델 경계를 깨뜨릴 수 있다.

</details>

**Q2.** `Hashable` 준수에서 모든 멤버가 `nonisolated`인 액터를 만들면 격리의 의미가 사라지지 않는가?

<details><summary>💡 해설</summary>

해시 계산에 쓰이는 멤버만 nonisolated이면 충분하다 — 보통 식별자 한 개다. 나머지 가변 상태는 격리된 채로 남는다. 격리는 *멤버 단위* 이므로 의미가 사라지지 않는다.

</details>

**Q3.** `nonisolated(unsafe)`를 써야 한다는 욕구가 들 때, 대안은 무엇인가?

<details><summary>💡 해설</summary>

- 그 부분만 별도 `final class + @unchecked Sendable + NSLock`으로 분리한다.
- 또는 액터 모델을 재설계해 격리된 비동기 인터페이스로 노출한다.
- 정말로 atomic 한 카운터라면 `Synchronization.Atomic<Int>` (Swift 6.0+)를 사용한다.

</details>

---

**[⬅️ 이전: @MainActor](./05-main-actor.md)** | **[🏠 홈으로](../README.md)** | **[다음: global actor ➡️](./07-global-actor.md)**
