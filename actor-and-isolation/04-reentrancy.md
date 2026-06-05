# Reentrancy — await 사이에 상태가 바뀐다는 사실

---

## 🎯 핵심 질문
- Actor가 "재진입 가능하다(reentrant)"는 정확히 무슨 뜻인가?
- 왜 Swift는 actor를 non-reentrant로 만들지 않았는가?
- "check-then-act" 패턴은 actor에서 왜 깨지는가?
- await 사이에 상태가 바뀌었을 때 안전하게 처리하는 패턴은 무엇인가?
- Reentrancy로 인한 race condition은 데이터 레이스와 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: "직렬화 보장 = 한 메서드가 끝까지 원자적이다"라는 착각

Actor는 **동시에 두 메서드가 실행되지 않음**을 보장한다. 많은 개발자가 이것을 "한 메서드가 시작되면 끝까지 다른 호출이 못 들어온다"로 오해한다. 사실은 다르다:

> Actor 메서드 본문이 **`await`을 만나 양보(suspend)되는 순간**, executor는 큐의 다음 작업을 실행할 수 있다.

따라서 한 메서드가 `await` 도중에 다른 메서드(또는 자기 자신의 또 다른 호출)가 끼어들 수 있다. 그 결과:

```swift
actor Wallet {
    var balance: Decimal = 100

    func withdraw(_ amount: Decimal) async throws {
        guard balance >= amount else { throw InsufficientFunds() }
        try await network.send(amount)      // ← await 도중 양보
        balance -= amount                    // ← 그 사이 balance가 바뀌었을 수도
    }
}
```

`balance >= amount` 검사를 통과한 뒤 await에서 양보된 사이, 다른 task가 `withdraw`를 호출해 잔액을 0으로 만들 수 있다. 그 후 본 함수가 재개되어 `balance -= amount`를 실행하면 음수가 된다.

### 해법: 재진입은 의도된 설계, 패턴으로 다뤄야 한다

Swift 팀은 actor를 **재진입 가능**하게 만들었다. 이유:

1. **데드락 방지**: actor A가 actor B를 await으로 호출하고, 그 안에서 다시 A를 호출하는 시나리오가 흔하다. Non-reentrant면 즉시 데드락.
2. **응답성 유지**: 메서드가 네트워크 IO로 길게 대기하는 동안 다른 짧은 호출이 처리될 수 있어야 한다.
3. **priority inversion 해소**: 높은 우선순위 task가 낮은 우선순위 작업 뒤에 무한정 대기하지 않도록.

대신 개발자는 **"await 사이에 상태가 바뀐다"**는 사실을 항상 가정하고 코드를 짜야 한다.

---

## 😱 잘못된 이해

### Before: "actor 메서드는 원자적이다"

**패턴 1: check-then-act**

```swift
actor Cache {
    var dict: [String: Data] = [:]

    func loadIfMissing(_ key: String) async throws -> Data {
        if let cached = dict[key] { return cached }
        let data = try await network.fetch(key)     // ← await
        dict[key] = data                             // ← 그 사이 다른 호출이 같은 키를 fetch했을 수도
        return data
    }
}
```
같은 키로 동시에 호출되면 **네트워크 요청이 중복**되고, 둘 다 dict에 쓰면서 한 쪽 결과가 버려진다. 일관성은 깨지지 않지만 비효율 + 결과 불일치.

**패턴 2: read-modify-write**

```swift
actor Counter {
    var n = 0
    func incFromServer() async throws {
        let server = try await network.currentValue()  // await
        n = server + 1                                   // ← 그 사이 다른 호출이 n을 바꿨어도 덮어씀
    }
}
```
서로 다른 task가 동일한 `server` 값을 기반으로 `n = server + 1`을 하면 update 손실 (lost update).

**패턴 3: "self의 다른 메서드는 await 안 해도 되니까 안전하다"**

```swift
actor A {
    var step = 0
    func one() async {
        step = 1
        await heavyWork()    // suspend
        // 여기서 step이 여전히 1이라고 가정 → 틀림
        step = 2
    }
}
```
self의 다른 메서드가 await 사이에 들어와 step을 바꿨을 수 있다.

**패턴 4: "actor는 race condition이 없다"**

데이터 레이스(메모리 안전성 위반)는 없다. 하지만 **logical race condition** (예: 잔액이 음수가 됨)은 여전히 가능하다. 둘은 다른 개념이다.

---

## ✨ 올바른 이해와 패턴

### After: "await은 yield 지점이다"

**패턴 A: snapshot 후 검증**

```swift
actor Wallet {
    var balance: Decimal = 100

    func withdraw(_ amount: Decimal) async throws {
        try await network.send(amount)          // 먼저 외부 작업
        // 마지막에 atomic check + update
        guard balance >= amount else { throw InsufficientFunds() }
        balance -= amount
    }
}
```
가능하다면 **마지막 순간에 한 번에** 검사·변경. await 이후 상태를 다시 읽고 결정.

**패턴 B: in-flight 요청 공유 (단일화)**

```swift
actor Cache {
    var dict: [String: Data] = [:]
    var inflight: [String: Task<Data, Error>] = [:]

    func load(_ key: String) async throws -> Data {
        if let cached = dict[key] { return cached }
        if let task = inflight[key] { return try await task.value }

        let task = Task<Data, Error> {
            try await network.fetch(key)
        }
        inflight[key] = task
        defer { inflight[key] = nil }

        let data = try await task.value
        dict[key] = data
        return data
    }
}
```
같은 키 요청이 여러 개 들어와도 **하나의 Task만 네트워크를 친다**.

**패턴 C: 트랜잭션 ID로 검증**

```swift
actor Ledger {
    var balance: Decimal = 100
    var version: Int = 0

    func transfer(_ amount: Decimal) async throws {
        let snapshotVersion = version
        try await network.confirm(amount)
        guard version == snapshotVersion else {
            throw ConcurrentModificationError()
        }
        balance -= amount
        version += 1
    }
}
```
await 동안 다른 변경이 있었으면 명시적으로 실패 처리.

**패턴 D: await 전후 상태 재확인을 명시**

```swift
actor Downloader {
    var current: URL?

    func download(_ url: URL) async throws -> Data {
        current = url
        let data = try await fetch(url)
        guard current == url else { throw Cancelled() }  // 그 사이 바뀌었으면 폐기
        return data
    }
}
```

**패턴 E: serial한 처리 큐**

```swift
actor SerialQueue {
    private var pending: [() async -> Void] = []
    private var running = false

    func enqueue(_ job: @escaping () async -> Void) async {
        pending.append(job)
        await drain()
    }

    private func drain() async {
        guard !running else { return }
        running = true
        while !pending.isEmpty {
            let job = pending.removeFirst()
            await job()       // 한 번에 하나씩, 완료될 때까지
        }
        running = false
    }
}
```
정말로 메서드 사이에 끼어들기를 막아야 하면, actor 위에 **명시적 직렬 큐**를 만든다.

---

## 🔬 내부 동작 원리

1. **Suspension point는 yield point**: `await` 사이트마다 컴파일러는 task가 양보될 수 있는 지점을 표시한다. SIL의 `await_async_continuation` 등이 해당.

2. **Executor는 큐를 비운다**: 메서드가 양보되면 executor는 그 actor의 작업 큐에서 다음 job을 pick한다. 같은 actor의 다른 메서드 호출, self를 향한 재귀 호출, 외부 호출이 모두 후보.

3. **순서 보장 없음**: actor의 작업 큐는 우선순위 기반이지 FIFO가 아니다. 두 호출이 동시에 enqueue되었을 때 어느 쪽이 먼저 실행될지 보장되지 않는다. 우선순위가 같으면 일반적으로 FIFO지만, escalation이 일어나면 순서가 바뀐다.

4. **재진입 깊이 제한 없음**: actor 메서드 안에서 `await self.other()`를 호출하면 호출 스택이 깊어지지 않고 큐에 enqueue된 뒤 양보된다. 깊은 재귀도 stack overflow를 안 일으킨다.

5. **Cancellation interleaving**: await 지점은 cancellation check 지점이기도 하다. 따라서 await 도중 task가 취소되면 재개 시점에 `CancellationError`를 던질 수 있다.

---

## 💻 실험으로 확인하기

### 실험 1: 재진입 관찰

```swift
actor A {
    var log: [String] = []
    func step(_ name: String) async {
        log.append("\(name) start")
        try? await Task.sleep(for: .milliseconds(10))
        log.append("\(name) end")
    }
}

let a = A()
async let t1: Void = a.step("one")
async let t2: Void = a.step("two")
_ = await (t1, t2)
print(await a.log)
```
**출력 예시**:
```
["one start", "two start", "one end", "two end"]
```
"one"이 await으로 양보된 사이 "two"가 끼어들었다.

### 실험 2: check-then-act 깨짐

```swift
actor Wallet {
    var balance: Decimal = 100
    func withdraw(_ amount: Decimal) async throws -> Decimal {
        guard balance >= amount else { throw NSError(domain: "x", code: 1) }
        try await Task.sleep(for: .milliseconds(50))   // 외부 IO 흉내
        balance -= amount
        return balance
    }
}

let w = Wallet()
async let r1 = try w.withdraw(80)
async let r2 = try w.withdraw(80)
let (a, b) = try await (r1, r2)
print(a, b)
```
**출력 예시**: `20 -60` — 둘 다 검사 통과 후 양보, 둘 다 차감. 잔액 음수.

### 실험 3: in-flight 공유로 해결

위 실험 1의 Cache 패턴을 적용하면 동일 키 동시 요청이 **하나의 네트워크 호출**로 합쳐진다. 측정 시 네트워크 호출 횟수 = 1.

### 실험 4: 버전 검증

```swift
actor Ledger {
    var balance: Decimal = 100
    var version = 0

    func withdraw(_ amt: Decimal) async throws {
        let v = version
        try await Task.sleep(for: .milliseconds(20))
        guard version == v else { throw NSError(domain: "conflict", code: 0) }
        guard balance >= amt else { throw NSError(domain: "funds", code: 0) }
        balance -= amt
        version += 1
    }
}
```
두 동시 호출 중 하나는 `conflict` 에러로 거절된다.

### 실험 5: 재귀 호출이 stack을 쌓지 않음

```swift
actor R {
    func ping(_ n: Int) async -> Int {
        if n == 0 { return 0 }
        return 1 + (await ping(n - 1))
    }
}

print(await R().ping(100_000))  // stack overflow 없이 100000
```
각 await에서 task가 양보되므로 호출 스택이 평탄화된다.

---

## 📊 측정

| 시나리오 | 결과 | 비고 |
|---|---|---|
| check-then-act 두 호출 동시 | logical race, 잔액 음수 | 데이터 레이스 X, 논리 레이스 O |
| in-flight 공유 패턴 | 네트워크 호출 1회 | 중복 제거 |
| 버전 검증 패턴 | 두 번째 호출 reject | 명시적 충돌 |
| 명시적 직렬 큐 | 완전 순차 | 처리량 감소 |
| 재진입 비용 | suspension + resume ~200ns | 일반 await과 동일 |

---

## 🤔 트레이드오프

| 접근 | 장점 | 단점 |
|---|---|---|
| 무시 (await 후 상태 가정) | 코드 짧음 | logical race |
| Snapshot + 마지막 검증 | 안전, 효율적 | 외부 작업이 항상 실행됨 |
| In-flight 공유 | 중복 제거, 효율 | 구현 복잡, 캐시 무효화 주의 |
| 버전 검증 | 충돌 명시 | 재시도 로직 필요 |
| 명시적 직렬 큐 | 단순, 직관적 | 처리량 감소, 데드락 위험 |

**선택 가이드**:
- 같은 자원에 대한 중복 요청 합치기 → **in-flight 공유**
- 외부 부수 효과 있는 트랜잭션 → **버전 검증** 또는 마지막 atomic 검사
- 순서가 본질적인 작업 → **명시적 직렬 큐**
- 그 외 일반적 경우 → **snapshot 후 마지막 순간 검증**

---

## 📌 핵심 정리

- Actor는 **재진입 가능**하다. 메서드 본문은 `await` 지점에서 양보되고, 그 사이 다른 호출이 들어올 수 있다.
- 데이터 레이스는 없지만 **logical race condition**은 여전히 가능하다.
- `await` 전후의 상태가 같다고 절대 가정하지 말 것.
- 패턴: snapshot 후 마지막 검증, in-flight 공유, 버전 토큰, 명시적 직렬 큐.

**다음 챕터**: 모든 UI 상태를 단일 격리 도메인에 모으는 `@MainActor` — 글로벌 actor의 원리와 SwiftUI/UIKit 통합 방식을 본다.

---

## 🤔 생각해볼 문제

**Q1.** Actor가 non-reentrant였다면 어떤 문제가 생기는가?

> 💡 데드락. actor A가 `await b.method()`를 호출하고 method가 다시 A를 await로 호출하면, A는 이미 점유되어 있어 영구 대기. 우선순위 역전과 응답성 문제도 발생.

**Q2.** 다음 코드의 문제점은?

```swift
actor Loader {
    var loading = false
    func load() async throws -> Data {
        guard !loading else { throw NSError(domain: "x", code: 0) }
        loading = true
        let data = try await fetch()
        loading = false
        return data
    }
}
```

> 💡 `loading` 검사와 `loading = true` 사이에는 await이 없으니 안전해 보이지만, `try await fetch()` 동안 다른 호출이 들어와 loading == true를 보고 던지게 된다. "중복 요청 막기" 의도라면 in-flight Task 공유 패턴이 정답.

**Q3.** Reentrancy 함정을 피하려면 어떤 코드 리뷰 체크리스트가 좋은가?

> 💡 (1) 모든 `await` 다음 줄에서 "이 상태를 await 전과 같다고 가정하는가?" 질문, (2) check-then-act 패턴 발견 시 즉시 재설계, (3) 외부 IO를 갖는 메서드는 가능하면 입력 검증 → IO → 마지막 atomic 변경 순서로 정리, (4) cancellation을 await 후 확인.

---

<div align="center">

**[⬅️ 이전: 데이터 레이스 제거](./03-data-race-elimination.md)** | **[🏠 홈으로](../README.md)** | **[다음: @MainActor ➡️](./05-main-actor.md)**

</div>
