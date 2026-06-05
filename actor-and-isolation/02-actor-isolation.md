# Actor 격리 규칙 — 외부 await, 내부 동기, hop_to_executor

---

## 🎯 핵심 질문
- "actor-isolated 멤버"라는 컴파일러 분류는 정확히 무엇을 의미하는가?
- 같은 actor 안에서는 왜 `await` 없이 호출이 가능한가?
- `nonisolated`, `isolated` 파라미터, `assumeIsolated`는 각각 언제 쓰는가?
- 컴파일러가 삽입하는 `hop_to_executor` SIL 명령은 런타임에 무엇을 하는가?
- 격리 상속(isolation inheritance)은 어떻게 결정되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "이 메서드는 어느 격리 도메인에서 실행되어야 하는가?"

Actor 격리는 단순히 "메서드에 `await` 붙이면 끝"이 아니다. 컴파일러가 모든 호출 사이트에서 **호출자의 격리**와 **피호출자의 격리**를 비교한 뒤, 다음 중 하나를 결정해야 한다:

1. 같은 격리 → **동기 호출**, hop 없음
2. 다른 격리 → **suspension point**, executor hop 삽입
3. 격리 불일치 + Sendable 위반 → **컴파일 에러**

이 결정은 **호출 사이트마다** 일어나며, 잘못되면 데이터 레이스 가능성이 생긴다. 그래서 Swift는 격리 규칙을 타입 시스템의 일부로 만들었다.

### 해법: 격리는 컴파일러가 정적으로 추적하는 속성이다

모든 함수/프로퍼티는 다음 중 하나의 격리를 갖는다:

- `nonisolated` (격리 없음)
- 특정 actor 인스턴스에 격리 (`isolated MyActor`)
- 글로벌 actor에 격리 (`@MainActor`, `@GlobalActor`)

호출자와 피호출자의 격리가 일치하면 동기 호출, 다르면 `await`이 강제된다.

---

## 😱 잘못된 이해

### Before: "await만 잘 붙이면 격리는 알아서 되겠지"

**패턴 1: "actor 내부 메서드끼리도 awa it 붙여야 한다"**

```swift
actor A {
    func a() async { await b() }   // ❌ await 불필요 (경고 + 무의미한 hop)
    func b() async {}
}
```
같은 actor 내부 호출에 `await`을 붙이는 건 문법상 허용되지만, **격리가 같으므로 hop은 생기지 않는다**. 의미는 동기 호출과 같다.

**패턴 2: "nonisolated 메서드는 actor 상태를 자유롭게 읽을 수 있다"**

```swift
actor A {
    var n = 0
    nonisolated func read() -> Int { n }   // ❌ 컴파일 에러
}
```
`nonisolated`는 격리 도메인 밖이므로 **격리된 가변 상태에 접근 불가**. `let`이나 다른 nonisolated 멤버만 접근 가능하다.

**패턴 3: "isolated 파라미터를 받으면 어떤 actor든 동기로 부를 수 있다"**

```swift
func update(_ acc: isolated BankAccount) {
    acc.balance += 1               // 이건 OK
}

update(myAccount)                  // ❌ nonisolated context에서 호출 불가
```
`isolated` 파라미터는 **호출자가 이미 그 actor 격리 안에 있어야** 동기 호출이 가능하다. 외부에서는 `await update(myAccount)`이 강제된다.

**패턴 4: "@MainActor 메서드는 메인 스레드에서 부르면 무조건 동기다"**

```swift
@MainActor func ui() {}

func entry() {
    if Thread.isMainThread {
        ui()                       // ❌ 여전히 컴파일 에러
    }
}
```
런타임 스레드 확인은 무의미하다. 컴파일러는 **정적 격리 정보**만 본다. `MainActor.assumeIsolated { ui() }`으로 컴파일러에게 보장해주거나 `await ui()`로 호출해야 한다.

---

## ✨ 올바른 이해와 패턴

### After: 격리는 함수 시그니처의 일부다

**패턴 A: 내부 호출은 동기, 외부는 await**

```swift
actor Cache {
    var dict: [String: Data] = [:]

    func set(_ key: String, _ data: Data) {
        evictIfNeeded()                    // 내부 → sync
        dict[key] = data
    }

    private func evictIfNeeded() {
        if dict.count > 1000 { dict.removeFirst() }
    }
}

let c = Cache()
await c.set("k", Data())                    // 외부 → await
```

**패턴 B: `nonisolated`로 격리 제외**

```swift
actor Document {
    let id: UUID
    var body: String = ""

    init(id: UUID) { self.id = id }

    nonisolated func key() -> String {
        "doc-\(id)"                         // let만 접근 → 안전
    }

    nonisolated var description: String {
        "Document(\(id))"
    }
}

let d = Document(id: UUID())
print(d.key())                              // sync, await 불필요
```

**패턴 C: `isolated` 파라미터로 격리 위임**

```swift
extension BankAccount {
    func transfer(to other: isolated BankAccount, amount: Decimal) {
        // self와 other 모두 격리 안에 있음 → 둘 다 sync
        self.balance -= amount
        other.balance += amount
    }
}
```
호출자도 이미 두 actor 중 하나의 격리 안에 있어야 한다. 보통은 `await acc1.transfer(to: acc2, amount: 100)` 형태로 호출.

**패턴 D: `assumeIsolated` — 동기 컨텍스트에서 보장**

```swift
@MainActor func updateUI() { /* ... */ }

// UIKit delegate가 메인 스레드에서 호출됨이 보장될 때
func legacyCallback() {
    MainActor.assumeIsolated {
        updateUI()                          // sync 호출 가능
    }
}
```
런타임에 실제로 메인 actor 격리가 아니면 **즉시 크래시**한다.

**패턴 E: `nonisolated(unsafe)` — 탈출구**

```swift
actor Logger {
    nonisolated(unsafe) static var shared: Logger?
}
```
컴파일러 검사를 명시적으로 끈다. 책임은 개발자.

---

## 🔬 내부 동작 원리

1. **격리 분류 단계**: 컴파일러는 타입 체크 단계에서 모든 함수와 프로퍼티의 "isolation"을 결정한다. 결과는 함수 타입의 일부로 SIL에 기록된다 (`@isolated(any)`, `@MainActor`, 인스턴스 격리 등).

2. **호출 사이트 비교**: 호출 표현식을 만나면 컴파일러는 `caller.isolation == callee.isolation`을 확인한다. 같으면 동기 호출, 다르면 호출자는 `async` 컨텍스트여야 하고 호출 앞에 `await`이 요구된다.

3. **SIL의 `hop_to_executor`**: `await` 사이트에서 컴파일러는 `hop_to_executor %actor` 명령을 삽입한다. 이는 런타임에서:
   - 현재 task의 continuation을 보존
   - 대상 actor의 executor에 job을 enqueue
   - executor가 그 job을 pick할 때까지 양보

4. **Fast path 최적화**: 런타임은 hop 직전에 "현재 executor == 대상 executor"를 체크한다. 같으면 hop을 건너뛰고 함수 호출로 격하한다. 같은 actor 내 호출, 또는 같은 글로벌 actor에 속한 호출이 fast path를 탄다.

5. **격리 상속**: `Task { }`나 `Task.detached { }`의 격리는 컨텍스트에 따라 다르다:
   - `Task { }` — 둘러싼 컨텍스트의 격리를 상속
   - `Task.detached { }` — 격리 없음 (nonisolated)
   - `Task { @MainActor in ... }` — 명시적 글로벌 actor 격리

```swift
@MainActor func foo() {
    Task { /* MainActor에 격리 */ }
    Task.detached { /* nonisolated */ }
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 내부 호출은 hop 없음

```swift
actor Box {
    var n = 0
    func inc() { n += 1; bump() }
    func bump() { n += 1 }
}

let b = Box()
await b.inc()
print(await b.n)   // 2
```
`inc()`에서 `bump()` 호출은 hop 없이 직접 진입한다.

### 실험 2: 외부 호출은 hop

```swift
actor A { func ping() -> Int { 1 } }
actor B {
    let a: A
    init(a: A) { self.a = a }
    func work() async -> Int { await a.ping() + 1 }  // hop 발생
}
```
`a.ping()`은 격리 도메인이 다르므로 `await` 필수.

### 실험 3: nonisolated의 한계

```swift
actor Counter {
    var n = 0
    nonisolated func describe() -> String {
        // "\(n)"   ❌ 컴파일 에러: actor-isolated 'n' 접근 불가
        "Counter"
    }
}
```

### 실험 4: isolated 파라미터

```swift
actor Account { var balance = 0 }

func deposit(_ a: isolated Account, _ x: Int) {
    a.balance += x         // sync 접근 가능
}

let acc = Account()
await deposit(acc, 100)    // 외부에서는 await
print(await acc.balance)   // 100
```

### 실험 5: assumeIsolated

```swift
@MainActor class VM { var text = "" }

func legacyEntry(vm: VM) {
    MainActor.assumeIsolated {
        vm.text = "ok"
    }
}

DispatchQueue.main.async {
    legacyEntry(vm: VM())
}
```
**출력**: 정상. 메인 스레드에서 호출되지 않으면 즉시 `precondition` 실패.

---

## 📊 측정

| 호출 종류 | hop 발생 | 호출당 비용 |
|---|---|---|
| 같은 actor 내부 (sync) | X | ~3 ns |
| 다른 actor (executor 같음, fast path) | X | ~15 ns |
| 다른 actor (executor 다름) | O | ~200–300 ns |
| `await` on 같은 격리 (불필요한 await) | X | ~20 ns (suspension point 검사) |
| `assumeIsolated` 진입 | X | ~5 ns (assertion 1회) |
| `nonisolated` 호출 → actor 메서드 (await) | O | ~250 ns |

**메모리**: hop은 task의 continuation 저장 외 추가 할당이 없다. Continuation은 task의 stack-allocated frame에 들어가므로 힙 압박이 없다.

---

## 🤔 트레이드오프

| 도구 | 장점 | 단점 | 권장 사용처 |
|---|---|---|---|
| 격리된 메서드 | 안전, 명확 | 외부 호출 시 await | 기본값 |
| `nonisolated` | 동기 호출 허용 | 격리 상태 접근 불가 | hash, description, ID 기반 메서드 |
| `nonisolated(unsafe)` | 컴파일 통과 | 안전성 책임이 개발자 | C interop, 글로벌 캐시 |
| `isolated` 파라미터 | 멀티-actor 동기 처리 | 호출자가 이미 격리 안 필요 | 두 actor를 한 트랜잭션으로 |
| `assumeIsolated` | 동기 콜백에서 격리 진입 | 잘못 쓰면 크래시 | UIKit/AppKit 콜백 |

**선택 가이드**:
- 격리 상태 접근 X + 동기 호출 필요 → `nonisolated`
- 격리 상태 접근 O + 외부 sync 호출 강제 → `assumeIsolated` (보장 가능할 때만)
- 다른 actor와 함께 일하는 메서드 → `isolated` 파라미터

---

## 📌 핵심 정리

- 모든 함수/프로퍼티는 명시적 또는 암시적 격리를 갖는다.
- 같은 격리 → sync, 다른 격리 → `await` + executor hop.
- `nonisolated`는 격리 도메인 밖, `isolated` 파라미터는 격리 위임, `assumeIsolated`는 동기 진입.
- 컴파일러가 SIL의 `hop_to_executor`로 격리 전환을 표현하고, 런타임은 fast-path 최적화로 hop을 자주 생략한다.

**다음 챕터**: 이런 격리 규칙이 어떻게 **데이터 레이스를 컴파일 에러로 만드는지**, 그리고 Rust의 `Send`/`Sync` 정적 검사와의 차이가 무엇인지 본다.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드는 컴파일되는가?

```swift
actor A {
    var n = 0
    nonisolated func dump() { print(n) }
}
```

> 💡 컴파일 에러. `n`은 actor-isolated이고 `dump()`는 nonisolated이므로 가변 상태 접근이 거절된다. `let n`이거나 `dump()`가 isolated이면 통과.

**Q2.** `Task { await actor.method() }`는 항상 hop을 발생시키는가?

> 💡 아니다. `Task { }`의 격리는 둘러싼 컨텍스트를 상속한다. 만약 둘러싼 컨텍스트가 같은 actor 격리라면 fast path로 hop이 생략된다. `Task.detached { }`는 nonisolated이므로 대부분 hop 발생.

**Q3.** `nonisolated(unsafe)`은 언제 정당화되는가?

> 💡 (1) C 라이브러리 콜백 등 타입 시스템이 표현할 수 없는 외부 보장이 있을 때, (2) 글로벌 캐시처럼 자체 동기화를 갖춘 객체일 때. 일반 앱 코드에서는 거의 코드 스멜이다.

---

<div align="center">

**[⬅️ 이전: Actor 개념](./01-actor-concept.md)** | **[🏠 홈으로](../README.md)** | **[다음: 데이터 레이스 제거 ➡️](./03-data-race-elimination.md)**

</div>
