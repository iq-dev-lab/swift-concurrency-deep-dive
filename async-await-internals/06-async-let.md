# async let과 병렬 — 정적 자식 Task와 컴파일러 강제 await

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `async let`은 정확히 무엇을 만드는가 — 변수인가 Task인가?
- async let과 `Task { }`의 정확한 차이는?
- async let 변수를 await하지 않으면 컴파일러는 어떻게 반응하는가?
- async let의 자식 Task는 부모의 cancel을 어떻게 받는가?
- async let은 언제 TaskGroup으로 바꿔야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 정적으로 N개 작업을 *구조적으로* 병렬 실행

```swift
// 직렬 await — 동시성 없음
let user = await fetchUser()      // 500ms
let orders = await fetchOrders()  // 500ms
let prefs = await fetchPrefs()    // 500ms
// 총 1500ms

// 어떻게 셋을 동시에?
//   [a] Task { }로 셋 만들기 — 가능하지만 unstructured (부모 트리에서 분리)
//   [b] TaskGroup — 동적 개수에 적합, 정적 3개는 과한 표현
//   [c] 무언가 더 단순한 구문이 필요

// 해답: async let
async let user = fetchUser()
async let orders = fetchOrders()
async let prefs = fetchPrefs()
let result = await (user, orders, prefs)   // ~500ms
```

### async let이 약속하는 것

```
async let X = expr:
  [1] expr를 별도 *구조적 자식 Task*로 즉시 시작
  [2] X는 그 결과를 가리키는 reference (await로만 값 얻음)
  [3] 부모 함수가 throws/cancel 시 자식도 자동 cancel
  [4] 부모 함수 종료 전 X를 *반드시 await*해야 함 (컴파일러 강제)

대조: Task { } (unstructured)
  - 부모 트리에서 분리 (cancel/우선순위 상속 X)
  - 부모 종료 후에도 살아 있을 수 있음
  - 명시적으로 .value 또는 .result로 받아야 함
```

---

## 😱 잘못된 이해

### Before: "async let은 단순히 더 짧은 Task { }"

```swift
// ❌ 잘못된 이해
async let x = fetchSomething()
// "Task { await fetchSomething() }와 같음, 그냥 짧을 뿐"

// ✅ 실제:
// async let은 *구조적 자식 Task*를 만든다 (다름!)
// Task { } = unstructured — 부모 트리에서 분리
// async let = structured — 부모와 자식 관계
//
// 차이:
//   - cancel 자동 전파 (async let만)
//   - 부모 종료 시 자동 대기/cancel (async let만)
//   - 우선순위 자동 상속 (async let만)
```

### Before: "async let 변수는 그냥 동기 변수다"

```swift
// ❌ 잘못된 이해
async let x = fetchSomething()
print(x)  // "그냥 값 출력"

// ✅ 실제:
// async let 변수는 *Task의 결과를 향한 핸들*
// 직접 값을 가져오려면 await 필수
// print(x)는 컴파일 에러
//
// 올바른 사용:
let value = await x
print(value)
```

### Before: "async let을 await하지 않으면 작업이 안 시작된다"

```swift
// ❌ 잘못된 이해
async let x = fetchSomething()  // "await 안 부르면 lazy"

// ✅ 실제:
// async let 선언 시점에 *즉시* 자식 Task가 시작됨
// await는 그저 *결과를 얻는* 시점
// → fetchSomething이 시간 걸리는 작업이면 백그라운드에서 진행 중
// → 함수가 throws로 빠져나가면? 자식 Task는 cancel됨
```

---

## ✨ 올바른 이해와 패턴

### After: async let의 4가지 핵심

```
[1] 선언 시점에 자식 Task 시작
    async let x = expr() ← 이 줄에서 자식 Task 즉시 출발

[2] await으로만 값 접근
    let v = await x     ← 결과 기다림
    let v = try await x ← throws 가능 시

[3] 부모 함수 종료 전 반드시 await
    func foo() async {
        async let x = work()
        // x를 await 안 하고 return하면? 컴파일 에러
        _ = await x   // 또는 명시적 무시
    }

[4] 자동 cancel 전파
    부모 cancel → 자식 cancel
    부모 throw → 자식 cancel
```

### After: async let과 Task { }의 비교

```swift
// async let — 구조적
func A() async throws {
    async let x = work1()
    async let y = work2()
    let (xv, yv) = try await (x, y)
    // A가 cancel되면 x, y 자식 Task 자동 cancel
    // A throw 시 x, y 자동 cancel + cleanup
}

// Task { } — unstructured
func B() async {
    let t1 = Task { await work1() }
    let t2 = Task { await work2() }
    let xv = await t1.value
    let yv = await t2.value
    // B가 cancel되어도 t1, t2는 *계속 진행*
    // 명시적 t1.cancel(), t2.cancel() 필요
}
```

### After: async let 사용 패턴

```swift
// [패턴 1] 독립적 두 fetch 병렬
func loadProfile() async throws -> Profile {
    async let user = fetchUser()
    async let orders = fetchOrders()
    return try await Profile(user: user, orders: orders)
}

// [패턴 2] 에러 처리
func loadOrThrow() async throws -> Profile {
    async let user = fetchUser()
    async let orders = fetchOrders()
    do {
        return try await Profile(user: user, orders: orders)
    } catch {
        // user, orders 자식 Task 자동 cancel
        throw error
    }
}

// [패턴 3] 일부만 사용
func loadFast() async -> User {
    async let user = fetchUser()
    async let prefetch = preloadCache()  // 백그라운드 prefetch
    // prefetch 결과는 안 쓰지만 일단 시작
    let u = await user
    _ = await prefetch  // 결과 무시
    return u
}

// [패턴 4] try와 결합
func loadMaybeFail() async throws -> (Data, Data) {
    async let a = fetchA()  // throws
    async let b = fetchB()  // throws
    // 둘 중 하나라도 throw 시 다른 쪽 자동 cancel
    return try await (a, b)
}
```

### After: async let의 한계와 TaskGroup으로 가는 시점

```
async let의 한계:
  [1] 컴파일 타임 정적 개수
  [2] 같은 스코프 안에서만
  [3] 결과 타입이 정확히 매칭되어야

TaskGroup으로 바꿔야 할 때:
  [1] 동적 개수 (런타임에 결정)
       for id in ids { async let ... } ← 못 함
  [2] 결과를 *들어오는 순서대로* 처리하고 싶을 때
  [3] 중간에 일부 cancel하고 싶을 때
  [4] 결과를 fold하면서 점진 합산
```

---

## 🔬 내부 동작 원리

### 1. 컴파일러가 async let을 변환하는 방식

```swift
// 원본
async let x = fetchA()
async let y = fetchB()
let (xv, yv) = await (x, y)
```

```
컴파일러가 생성하는 것 (개념):

// 자식 Task 생성 (구조적 — 부모 컨텍스트에 등록)
let childA = ChildTask.start { fetchA() }   // 부모에 등록
let childB = ChildTask.start { fetchB() }

// 결과 await
let xv = await childA.result
let yv = await childB.result

// 부모 함수 종료 시점:
//   모든 child가 완료/cancel 되었는지 확인
//   안 되어 있으면 컴파일러가 자동 await 또는 자동 cancel
```

### 2. 자동 cancel 전파

```
부모 Task A의 cancel 시:
  [1] A에 등록된 자식 Task들에 cancel 신호 전파
  [2] 자식들이 다음 suspend point에서 CancellationError 발견
  [3] 자식들이 cleanup 후 종료
  [4] A는 자식들의 종료를 기다린 후 자신도 throw

throw에 의한 빠른 종료:
  async let x = fetchA()   // 시작
  async let y = fetchB()   // 시작
  do {
      let xv = try await x
      let yv = try await y   // x가 throw 시 도달 안 함
  } catch {
      // y 자식 Task 자동 cancel
      throw error
  }
```

### 3. 컴파일러의 await 강제

```swift
func bad() async {
    async let x = work()
    // x를 await 안 함
    // 함수 종료
}
// → 컴파일 에러:
//   'async let' bound 'x' was not awaited before its scope exits

// 또는
func badReturn() async -> Int {
    async let x = work()
    return 42   // x 안 사용
}
// → 컴파일 에러

// 명시적 무시는 가능
func okIgnore() async {
    async let x = work()
    _ = await x   // 결과 무시
}
```

### 4. 메모리 모델

```
부모 함수의 상태 객체에:
  - async let의 자식 Task 참조들이 보존됨
  - 부모 종료 시점에 자식 cleanup
  - ARC로 자식 객체 관리

자식 Task가 시작될 때:
  - 부모의 *priority 상속*
  - 부모의 *Task local 값 상속*
  - 부모의 *cancel flag 공유* (전파를 위한)
```

---

## 💻 실험으로 확인하기

### 실험 1: 직렬 vs async let 시간

```swift
func slow(_ tag: String, _ ms: Int) async -> String {
    try? await Task.sleep(for: .milliseconds(ms))
    return "\(tag) done"
}

// 직렬
let s1 = ContinuousClock().now
let a1 = await slow("A", 1000)
let a2 = await slow("B", 1000)
let a3 = await slow("C", 1000)
print("serial: \(s1.duration(to: ContinuousClock().now))")  // ~3 sec

// async let
let s2 = ContinuousClock().now
async let b1 = slow("A", 1000)
async let b2 = slow("B", 1000)
async let b3 = slow("C", 1000)
let _ = await (b1, b2, b3)
print("parallel: \(s2.duration(to: ContinuousClock().now))")  // ~1 sec
```

### 실험 2: 컴파일러의 await 강제

```swift
func noAwait() async {
    async let x = expensiveWork()
    // ❌ 컴파일 에러
}

func explicitIgnore() async {
    async let x = expensiveWork()
    _ = await x   // ✅
}
```

### 실험 3: cancel 자동 전파

```swift
func slowWork(_ tag: String) async -> String {
    do {
        try await Task.sleep(for: .seconds(10))
        return "\(tag) finished"
    } catch {
        return "\(tag) cancelled"
    }
}

func parent() async {
    async let a = slowWork("A")
    async let b = slowWork("B")
    print(await (a, b))
}

let task = Task { await parent() }
try await Task.sleep(for: .milliseconds(100))
task.cancel()   // A와 B 자식 Task 모두 cancel
// 출력: ("A cancelled", "B cancelled")
```

### 실험 4: throw 시 다른 자식 cancel

```swift
enum E: Error { case failed }

func mayFail(_ i: Int) async throws -> Int {
    try await Task.sleep(for: .milliseconds(100 * UInt(i)))
    if i == 2 { throw E.failed }
    return i
}

func work() async throws -> Int {
    async let a = mayFail(1)
    async let b = mayFail(2)  // 200ms 후 throw
    async let c = mayFail(3)
    return try await (a + b + c)  // b throw 시 a, c 자동 cancel
}

do {
    let _ = try await work()
} catch {
    print("caught \(error)")
    // a, c 자식 Task 모두 cancel됨
}
```

### 실험 5: async let vs Task { }의 cancel 차이

```swift
// async let
func A() async {
    async let x = longWork()
    try? await Task.sleep(for: .milliseconds(100))
    // 함수 종료 시점 컴파일러가 자동 await
    _ = await x
}

// Task { }
func B() async {
    let t = Task { await longWork() }
    try? await Task.sleep(for: .milliseconds(100))
    // 함수 종료해도 t는 살아있음
    // 명시적으로 t.cancel() 또는 await t.value
}

// 부모 cancel 시:
Task { await A() }.cancel()   // x도 cancel됨
Task { await B() }.cancel()   // t는 계속 진행됨
```

---

## 📊 측정

### async let 오버헤드

```
async let 1개 vs await 호출 1개:
  ~수십 ns 추가 (자식 Task 생성)
  
async let 5개 vs 직렬 await 5개 (모두 100ms 대기):
  직렬: 500ms
  async let: 105ms
  → 약 5배 단축
```

### TaskGroup vs async let 메모리

```
3개 동시 작업:
  async let: ~상태 객체에 3개 자식 참조
  TaskGroup: ~별도 group 객체 + 동적 collection

→ async let이 약간 가볍지만 측정 어려움
→ 의미상 정적 N개에만 적합
```

### cancel 전파 지연

```
부모 cancel → 자식 cancel 감지:
  ~수~수십 ms (자식의 다음 suspend point까지)
  
즉시 멈추는 게 아님 — 협력적 cancel
자식 코드에 try Task.checkCancellation()이 있으면 더 빠름
```

---

## 🤔 트레이드오프

```
async let의 이점:
  ✅ 정적이고 안전 — 컴파일러가 await 강제
  ✅ 구조적 — cancel/throw 자동 전파
  ✅ 코드 간결 (변수 선언과 동일)
  ✅ 우선순위/Task local 자동 상속
  ❌ 정적 개수만 (런타임 가변은 TaskGroup)
  ❌ 같은 스코프 안에서만 선언

Task { }의 이점:
  ✅ 함수 스코프 밖에서 살아남음 (예: 이벤트 핸들러)
  ✅ 명시적 cancel/wait 가능
  ❌ unstructured — 누수 위험
  ❌ 우선순위 상속 X
  ❌ 명시적 .value 접근 필요

TaskGroup의 이점:
  ✅ 동적 개수
  ✅ 결과를 들어오는 순서대로 처리
  ✅ 부분 cancel 가능
  ❌ 코드 양 많음

선택 가이드:
  - 정적 N개 (≤ 6개): async let
  - 정적 N개 but 많음 (> 6개): TaskGroup (가독성)
  - 동적 개수: TaskGroup
  - 함수 스코프 밖: Task { }
  - 부모와 완전 독립: Task.detached
```

---

## 📌 핵심 정리

```
async let = 정적 자식 Task

4가지 핵심
  [1] 선언 시점에 자식 Task 시작
  [2] await으로만 값 접근
  [3] 부모 종료 전 반드시 await (컴파일러 강제)
  [4] 부모 cancel/throw 시 자식 자동 cancel

Task { }와의 차이
  Task { }: unstructured (부모 트리 분리)
  async let: structured (부모-자식 관계)

언제 async let
  정적 N개 병렬 작업
  같은 스코프
  결과를 모두 사용 (또는 명시적 무시)

언제 TaskGroup
  동적 개수
  결과 들어오는 순서대로
  중간 cancel
  fold/reduce 패턴

언제 Task { }
  함수 스코프 밖
  이벤트 핸들러
  명시적 수명 관리

컴파일러 강제
  await 누락 시 컴파일 에러
  부모 throw 시 자식 cleanup 보장

다음 챕터 예고 (Chapter 3)
  01 → 구조적 동시성의 원리
  02 → Task와 unstructured Task의 위험
  03 → TaskGroup
  ...
```

---

## 🤔 생각해볼 문제

**Q1.** `async let x = f()`를 *선언만* 하고 await 안 하면 컴파일러가 강제로 막는 이유는? 만약 막지 않았다면 어떤 함정이 생기는가?

**Q2.** async let 3개를 만들었는데 첫 번째만 await하고 두 번째, 세 번째는 `_ = await b; _ = await c`로 결과만 버린다면 *동시성 측면*에서 이득이 있는가?

**Q3.** `async let`은 *반드시 부모 함수가 async여야 한다*. 동기 함수에서 async let을 쓸 수 없는 이유는?

> 💡 **해설**
>
> **Q1.** 컴파일러가 await 누락을 막는 이유: (a) **자원 누수 방지** — async let은 *즉시 자식 Task를 시작*한다. 만약 await 없이 함수가 종료되면 그 자식이 메모리에 남고 결과 처리 흐름이 끊긴다. (b) **취소 의미 명확화** — 부모 함수가 정상 종료한다면 자식 결과가 *반드시 어딘가에 사용*되어야 한다. 사용 안 하려면 명시적 `_ = await x`로 의도를 보이게. (c) **에러 처리 강제** — async let이 throws면 await 시점에 try가 필요. await 안 하면 그 에러가 누락된다. *만약 막지 않았다면*: 자식 Task가 완료된 시점에 결과/에러가 어디로도 전달되지 않아 silent failure. 또 자식의 cleanup 시점이 모호해져 자원 누수. 더 나쁜 점: actor 격리된 자식의 효과가 보장 안 됨. 컴파일러 강제는 *구조적 동시성의 핵심 약속*인 "자식의 운명은 부모가 결정한다"를 지키는 메커니즘.
>
> **Q2.** 동시성 이득 *있음*. async let 선언 시점에 a, b, c 자식 Task가 *동시에* 시작된다. 첫 await만 부른 뒤 두 번째, 세 번째를 결과 무시로 await해도 *시작 시점이 같았기 때문에* 이미 백그라운드에서 셋이 진행 중이었다. 즉:
> ```swift
> async let a = slow(1000)
> async let b = slow(1000)
> async let c = slow(1000)
> let av = await a   // 1000ms 후
> _ = await b       // 거의 즉시 (이미 끝남)
> _ = await c       // 거의 즉시
> ```
> 총 시간 ~1000ms. 만약 동시성 이득이 없었다면 직렬과 같이 3000ms. *await의 순서*는 결과를 받는 시점일 뿐 *시작 시점*이 아니다. 단 한 가지 주의: 결과를 정말 안 쓸 거라면 시작도 안 하는 게 자원 절약. 하지만 어떤 경우는 의도적인 백그라운드 prefetch — 결과는 안 보지만 *부수효과*(캐시 갱신 등)가 가치 있을 때.
>
> **Q3.** async let은 *자식 Task를 만든다*. 자식 Task는 부모 Task의 트리에 등록되어야 하고, 부모는 *Task 컨텍스트*가 있어야 한다 — 즉 async 함수여야 한다. 동기 함수는 Task 컨텍스트가 없으므로 자식 Task를 등록할 곳이 없다. 또 async let은 *부모 함수가 await할 수 있어야* 의미가 있다. 동기 함수는 await가 불가능하므로 결과를 받을 방법이 없다. 만약 동기 함수에서 async let을 쓸 수 있게 했다면: (a) 자식 Task가 어디에 속하는지 모호해짐 — *오프란 자식*이 되어 unstructured Task가 됨, 구조적 동시성 깨짐. (b) 결과 await가 불가능하므로 사실상 fire-and-forget — async let의 *결과를 받아 합산*하는 본래 의미 상실. 동기 함수에서 비동기 작업을 시작하려면 `Task { ... }`(unstructured)가 정답이고, async let은 *구조적 자식*의 의미를 보존하기 위해 부모 컨텍스트를 요구한다.

---

<div align="center">

**[⬅️ 이전: 협력적 스레드 풀](./05-cooperative-thread-pool.md)** | **[🏠 홈으로](../README.md)** | **[다음: 구조적 동시성 ➡️](../structured-concurrency/01-structured-concurrency.md)**

</div>
