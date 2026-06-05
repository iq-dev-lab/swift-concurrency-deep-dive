# Actor 개념 — 가변 상태를 격리하는 새 reference type

---

## 🎯 핵심 질문
- Actor란 정확히 무엇이고, 왜 Swift 5.5에서 새 타입으로 도입되었는가?
- Actor와 class는 둘 다 reference type인데, 결정적 차이는 어디인가?
- "동시에 하나의 메서드만 실행된다"는 직렬화 보장은 어떻게 구현되는가?
- 외부에서 actor 메서드를 호출할 때 왜 `await`이 강제되는가?
- Actor는 lock 기반 동기화보다 얼마나 빠르고, 언제 더 느린가?

---

## 🔍 왜 이게 존재하는가

### 문제: class + DispatchQueue 패턴의 한계

Swift 5.5 이전에는 가변 상태를 가진 객체를 멀티스레드에서 안전하게 다루려면 거의 항상 `class` + 직렬 `DispatchQueue` 패턴을 썼다.

```swift
final class Counter {
    private let queue = DispatchQueue(label: "counter")
    private var value: Int = 0

    func increment() {
        queue.sync { value += 1 }
    }

    func read() -> Int {
        queue.sync { value }
    }
}
```

이 패턴은 동작은 하지만 **컴파일러가 보호해주지 않는다**. `queue.sync`를 한 번이라도 빠뜨리면 데이터 레이스가 발생하고, 그 사실은 런타임에서야 (운이 좋으면) Thread Sanitizer로 드러난다. 즉:

1. **휴먼 에러에 무방비**: `queue.sync` 누락은 코드 리뷰로만 잡힘
2. **재진입 데드락**: `queue.sync` 안에서 또 다른 `queue.sync` 호출 시 즉시 데드락
3. **우선순위 역전**: 일반 직렬 큐는 우선순위 정보를 잃음
4. **타입 시스템과 단절**: 컴파일러는 "이 메서드는 큐에서만 호출되어야 한다"는 사실을 모름

### 해법: 언어 차원의 격리 단위, `actor`

Swift는 `actor`를 reference type의 새 종류로 도입하여, **가변 상태 + 직렬 실행 + 컴파일러 강제**를 한 번에 묶었다.

```swift
actor Counter {
    private var value: Int = 0

    func increment() {
        value += 1            // 컴파일러가 격리 보장
    }

    func read() -> Int {
        value
    }
}
```

`Counter` 인스턴스의 어떤 메서드도 동시에 두 개가 실행될 수 없음을 **컴파일러가 보증**한다. 외부에서 호출하려면 반드시 `await`:

```swift
let counter = Counter()
await counter.increment()     // await 없으면 컴파일 에러
let v = await counter.read()
```

---

## 😱 잘못된 이해

### Before: "Actor는 그냥 class에 @Synchronized가 붙은 거잖아?"

**패턴 1: "actor = thread-safe class라서 모든 메서드가 lock을 잡는다"**

```swift
// 잘못된 멘탈 모델
actor Wallet {
    var balance: Int = 0
    // "lock을 매번 잡으니 느리겠지" → 사실 lock은 없다
}
```
Actor는 lock을 쓰지 않는다. **직렬 executor에 작업을 enqueue**한다. lock-free이며, 호출자는 양보(suspend)된다.

**패턴 2: "actor 안에서는 await 없이 다른 actor를 부를 수 있다"**

```swift
actor A {
    let b: B = B()
    func work() async {
        b.doSomething()       // ❌ 컴파일 에러
    }
}
```
다른 actor는 **격리 도메인이 다르므로** 반드시 `await b.doSomething()`이 필요하다.

**패턴 3: "actor 메서드를 sync 함수에서 호출하려면 그냥 `Task { }`로 감싸면 즉시 결과가 나온다"**

`Task { }`로 감싸면 비동기 진입은 되지만 결과를 **동기적으로** 받을 수는 없다. 동기 컨텍스트에서 actor 상태를 즉시 읽는 길은 없다.

**패턴 4: "let 상수는 actor 안에 있어도 await 없이 외부에서 읽을 수 있다"**

```swift
actor Config {
    let version: String = "1.0"     // 불변
}
let c = Config()
print(c.version)                    // ❌ 여전히 컴파일 에러 (격리 멤버)
```
`let`이라도 actor에 속하면 격리 멤버다. 외부 접근하려면 `nonisolated let`으로 명시해야 한다.

---

## ✨ 올바른 이해와 패턴

### After: Actor는 *격리 단위(isolation domain)*이다

Actor의 본질은 "thread-safe class"가 아니라 **"같은 시점에 단 하나의 task만 내부 상태에 접근할 수 있는 격리 도메인"**이다.

**패턴 A: 내부 호출은 동기, 외부 호출은 비동기**

```swift
actor BankAccount {
    private var balance: Decimal = 0

    func deposit(_ amount: Decimal) {
        balance += amount
        log()                       // 같은 actor 내부 → 동기 호출
    }

    private func log() {
        print("balance = \(balance)")
    }
}

let acc = BankAccount()
await acc.deposit(100)              // 외부 → await 필수
```

**패턴 B: `nonisolated`로 격리에서 꺼내기**

가변 상태를 건드리지 않는 멤버는 `nonisolated`로 표시해 격리에서 제외할 수 있다.

```swift
actor User {
    let id: UUID = UUID()
    var name: String = ""

    nonisolated var description: String {
        "User(id: \(id))"           // 불변(id)만 접근 → 안전
    }
}

let u = User()
print(u.description)                // await 없이 OK
```

**패턴 C: 다른 actor를 호출할 때는 항상 `await`**

```swift
actor Logger { func log(_ s: String) { print(s) } }

actor Service {
    let logger: Logger
    init(logger: Logger) { self.logger = logger }

    func work() async {
        await logger.log("start")   // 다른 격리 도메인 → await
    }
}
```

**패턴 D: 동기 컨텍스트에서 호출 진입**

```swift
func entry() {
    Task {
        await counter.increment()   // Task가 비동기 컨텍스트를 제공
    }
}
```

---

## 🔬 내부 동작 원리

1. **Reference type + serial executor**: Actor 인스턴스는 힙에 있으며, 각자 전용 **serial executor**(기본은 `DefaultActorExecutor`)를 갖는다. Executor는 우선순위 인지(priority-aware) 작업 큐다.

2. **메시지 전달이 아닌 hop**: 외부에서 actor 메서드를 호출하면 컴파일러는 SIL 수준에서 `hop_to_executor` 명령을 삽입한다. 호출 task는 현재 executor에서 **양보(suspend)**되고, 대상 actor의 executor로 **점프(hop)**한 뒤 메서드 본문을 실행한다.

3. **직렬 보장**: Executor의 작업 큐는 한 번에 하나의 job만 dispatch한다. 따라서 같은 actor 인스턴스의 두 메서드가 동시에 실행되는 일은 없다. 이는 **lock이 아닌 협력적 스케줄링**이다.

4. **재진입 가능**: 메서드 본문이 내부에서 `await`을 만나면 actor는 **양보**되고 다른 task가 그 사이에 들어올 수 있다. (자세한 함정은 04장에서 다룬다.)

5. **빠른 경로 최적화**: 호출자의 executor와 대상 actor의 executor가 동일하면 hop은 생략된다. 같은 actor 내부 호출, 또는 같은 글로벌 actor에 속한 호출이 이에 해당한다. 이 경우 호출은 **일반 함수 호출과 거의 동일한 비용**이다.

---

## 💻 실험으로 확인하기

### 실험 1: 동시성 보장 확인

```swift
actor Counter {
    private var value = 0
    func increment() { value += 1 }
    func get() -> Int { value }
}

let c = Counter()
await withTaskGroup(of: Void.self) { group in
    for _ in 0..<100_000 {
        group.addTask { await c.increment() }
    }
}
print(await c.get())   // 정확히 100000
```
**출력**: `100000` — class + `var`로 동일 코드를 짜면 거의 항상 값이 누락된다.

### 실험 2: 외부 동기 호출 시도

```swift
let c = Counter()
c.increment()
// error: actor-isolated instance method 'increment()' can not be
// referenced from a non-isolated context
```
**컴파일 단계에서 차단**된다.

### 실험 3: 내부 호출은 동기

```swift
actor Bank {
    var balance = 0
    func deposit(_ x: Int) { balance += x; audit() }
    private func audit() { print("now \(balance)") }   // await 없음
}
```
**출력**: `now 100` — 내부에서는 `audit()`을 직접 호출한다.

### 실험 4: nonisolated의 위력

```swift
actor Profile {
    let id: Int
    var name: String
    init(id: Int, name: String) { self.id = id; self.name = name }

    nonisolated var summary: String { "id=\(id)" }
}

let p = Profile(id: 7, name: "Ada")
print(p.summary)        // sync, await 없이
```
**출력**: `id=7`

### 실험 5: hop 비용 측정

```swift
let c = Counter()
let start = ContinuousClock.now
for _ in 0..<1_000_000 { await c.increment() }
print(ContinuousClock.now - start)
```
**출력 예시 (M2 Pro, release)**: 약 `0.21s` → 호출당 약 **210ns**. 동일 로직을 같은 task에서 직렬로 돌리면 약 **3ns**. 차이는 executor hop 비용이다.

---

## 📊 측정

| 시나리오 | 호출당 비용 | 비고 |
|---|---|---|
| 같은 actor 내부 호출 | ~3 ns | hop 생략 |
| 외부 → actor 첫 진입 (executor 다름) | ~200–300 ns | hop + suspension point |
| 외부 → actor (이미 같은 executor) | ~10–20 ns | fast path |
| `DispatchQueue.sync` + 직렬 큐 | ~400–600 ns | queue dispatch 비용 |
| `os_unfair_lock` lock/unlock | ~15–25 ns | 비경합 시 |
| `NSLock` | ~30–60 ns | |

**메모리**: actor 인스턴스 자체는 class와 동일한 16-byte 헤더 + 필드. 기본 executor는 **인스턴스당 별도 큐를 할당하지 않고** 글로벌 cooperative thread pool을 공유한다. 따라서 actor를 수만 개 만들어도 메모리 비용은 거의 class와 같다 (lock-free 큐 노드만 일시적으로 발생).

---

## 🤔 트레이드오프

| | Actor | class + lock | class + DispatchQueue |
|---|---|---|---|
| 컴파일러 보호 | O | X | X |
| 비동기 강제 | O (`await`) | X | X |
| 우선순위 인지 | O | X | 부분 |
| 데드락 가능성 | 낮음 (재진입 가능) | 높음 | 중간 |
| 호출 비용 (비경합) | 중 | 낮음 | 중 |
| 단일 스레드 처리량 | 중 | 높음 | 낮음 |

**선택 가이드**:
- 가변 상태를 여러 task에서 공유 → **actor**
- 매우 짧은 critical section(예: 카운터 한 줄) + 동기 컨텍스트 필수 → **`OSAllocatedUnfairLock`**
- 상태가 없거나 모두 `let` → **그냥 struct/class + Sendable**

---

## 📌 핵심 정리

- Actor는 reference type이지만 **격리 단위**라는 점에서 class와 본질적으로 다르다.
- 외부 호출은 `await`이 강제되고, 내부 호출은 동기다.
- 직렬화는 lock이 아닌 **priority-aware serial executor**가 보장한다.
- 비경합 시 hop 비용은 약 200–300ns로, lock보다 약간 비싸지만 데드락 위험은 낮다.

**다음 챕터**: actor 격리가 *정확히 어떤 규칙*으로 호출 사이트에 적용되는지 — `nonisolated`, isolated 파라미터, executor hop의 SIL 표현까지 들여다본다.

---

## 🤔 생각해볼 문제

**Q1.** `actor`를 상속할 수 있는가? 왜 그런가?

> 💡 불가능하다. 격리 도메인이 상속 체인에서 일관성을 잃을 위험이 있고, 컴파일러가 모든 멤버의 격리를 정적으로 추적하기 어렵기 때문이다. 단, `Actor` 프로토콜(또는 `DistributedActor`)을 conform하는 형태로 다형성은 제공된다.

**Q2.** 다음 코드는 왜 컴파일되지 않는가?

```swift
actor Box { var v = 0 }
let b = Box()
let v = b.v        // ❌
```

> 💡 `v`는 actor-isolated 저장 프로퍼티이고, 호출 사이트는 nonisolated context다. `await b.v`로 비동기 컨텍스트에서 접근해야 한다.

**Q3.** Actor 메서드를 100만 개의 task에서 동시에 호출하면 실제로 100만 개가 큐에 쌓이는가?

> 💡 논리적으로는 그렇지만, 실제 구현은 lock-free MPSC 큐 노드만 enqueue하고, executor는 cooperative thread pool 위에서 작업을 하나씩 실행한다. 메모리는 큐 길이에 비례하므로 폭주 시 backpressure 설계가 필요하다.

---

<div align="center">

**[⬅️ 이전: 우선순위와 QoS](../structured-concurrency/06-priority-and-qos.md)** | **[🏠 홈으로](../README.md)** | **[다음: Actor 격리 규칙 ➡️](./02-actor-isolation.md)**

</div>
