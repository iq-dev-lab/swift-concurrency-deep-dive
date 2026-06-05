# await의 의미 — suspend 지점, 스레드 양보, 재개

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `await`는 정확히 무엇을 수행하는가 — 그 한 단어 안에 어떤 일이 일어나는가?
- await 전과 후의 *Thread.current*가 다를 수 있다는 게 무슨 의미인가?
- 모든 await가 실제로 suspend를 일으키는가, 아니면 동기 완료될 수도 있는가?
- `try await`와 `await try`의 차이는?
- await가 *명시적으로 보여야 하는* 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: 일시정지 지점이 코드에서 보이지 않으면 추론이 깨진다

```swift
// 만약 await가 없었다면
func transfer(from: Account, to: Account, amount: Int) async {
    from.debit(amount)        // suspend?
    to.credit(amount)         // suspend?
    save(transaction)         // suspend?
}

// 모든 호출이 suspend일 수 있다면:
//   - 어디서 상태가 바뀔지 모름
//   - actor 재진입으로 invariant 깨질 수 있음
//   - 코드 리뷰 시 "여기서 일시정지하면 위험"을 잡을 수 없음

// 해법: 일시정지 지점을 *문법적으로 명시*
func transfer(from: Account, to: Account, amount: Int) async {
    await from.debit(amount)   // ← 명시적 suspend
    await to.credit(amount)    // ← 명시적 suspend
    await save(transaction)    // ← 명시적 suspend
}

// 코드를 읽는 사람이 즉시 알 수 있다:
//   - 정확히 3곳에서 일시정지 가능
//   - 그 사이 sequence는 보장 (await 전에 다른 코드 실행 X)
//   - 락 holding 같은 invariant 점검 위치를 알 수 있음
```

### await가 약속하는 것

```
await X():
  [1] 표현식 X()를 호출 (X는 async)
  [2] X가 동기 완료면 즉시 값 사용
  [3] X가 suspend면 현재 함수도 suspend
       - 워커 스레드를 즉시 풀에 반환
       - X 완료 시점에 continuation으로 재개
  [4] 재개 후 다음 줄 실행

명시적 약속:
  - 이 줄에서 suspend가 가능하다
  - 줄 사이에는 suspend 없다 (다른 Task가 들어올 수 없다)
  - 재개 후 스레드가 바뀔 수 있다
  - actor 격리가 바뀌었을 수 있다 (재진입)
```

---

## 😱 잘못된 이해

### Before: "await는 새 스레드를 시작한다"

```swift
// ❌ 잘못된 이해
let x = await fetchData()  // "이 줄에서 새 스레드 시작"

// ✅ 실제:
// await는 *현재 작업을 일시정지*하는 표시다.
// fetchData() 자체가 새 Task를 시작하는 것도 아니다.
// 그저 fetchData가 async 함수이므로 호출 시 일시정지 가능성이 있고,
// 그 가능성을 *명시*하는 것이 await의 역할.
// 실제 동시 실행을 원하면 async let / TaskGroup / Task { }
```

### Before: "await가 있으면 무조건 suspend된다"

```swift
// ❌ 잘못된 이해
// "await 줄에서는 항상 일시정지"

// ✅ 실제:
// async 함수가 *내부적으로 즉시 결과*를 반환할 수 있다면 suspend 없음.
// 예: 캐시 hit인 경우
//   func fetch() async -> Data {
//       if let cached = cache { return cached }   // 동기 완료 (suspend 없음)
//       return try await network.load()           // suspend 발생
//   }
// 호출자: let d = await fetch()
//   캐시 hit이면 await 줄에서도 suspend 없이 즉시 다음 줄
```

### Before: "await 전후의 Thread.current는 같다"

```swift
// ❌ 잘못된 이해
let t1 = Thread.current
await something()
let t2 = Thread.current
assert(t1 === t2)  // 자주 실패

// ✅ 실제:
// await 후 스레드 보장 없음.
// 협력적 풀의 다른 워커에서 재개될 수 있다.
// 메인 액터 또는 명시적 actor 격리만이 스레드 보장.
```

---

## ✨ 올바른 이해와 패턴

### After: await의 4가지 단계

```
await X()

[Step 1] X 호출 (값/표현식 평가)
[Step 2] X가 일시정지 표시(SUSPENDED) 반환?
   No → 즉시 다음 줄 (동기 fast path)
   Yes ↓
[Step 3] 현재 함수도 일시정지
   - continuation 등록
   - 워커 스레드는 즉시 풀에 반환
[Step 4] X 완료 시 호출자도 재개
   - 풀의 임의 워커에서 다음 줄부터
   - actor 격리가 있으면 그 actor의 큐로 디스패치
```

### After: await 전후의 보장과 비보장

```
보장:
  [a] await 줄 전후의 순서 (이 줄 끝나기 전에 다음 줄 시작 안 됨)
  [b] X의 반환값 (성공 시)
  [c] X에서 throw 가능 — try await로 처리

비보장:
  [a] 스레드 동일성 (Thread.current가 바뀔 수 있음)
  [b] 시간 (얼마나 걸릴지 모름)
  [c] actor 격리 유지 (재진입 가능 — Ch4-04 참조)
  [d] thread-local 값 (사라질 수 있음 — Task local 사용)
```

### After: try와 await의 결합

```swift
// throws + async 함수
func mayFail() async throws -> Int { ... }

// 호출 패턴 — 둘 다 명시
let x = try await mayFail()
// 의미: "이 줄에서 일시정지 가능하고, 에러를 던질 수 있다"

// try의 위치
let xs = [1, 2, 3]
let results = try await mayFail().description
// → mayFail()의 결과에 .description 호출
// → 결과는 String

// 컴파일 에러 패턴
let y = await try mayFail()  // ❌ try가 await 뒤에 오면 안 됨
                              // Swift 문법: try가 먼저
```

### After: 명시적 await의 가치

```swift
actor BankAccount {
    var balance: Int = 0
    
    func transfer(to: BankAccount, amount: Int) async {
        // 여기는 actor 안 — balance를 동기적으로 접근 가능
        guard balance >= amount else { return }
        
        balance -= amount    // 동기 (suspend 없음)
        await to.credit(amount)  // ← suspend!
        
        // 여기 다시 actor 진입
        // 주의: await 사이에 다른 Task가 self를 만질 수 있다 (재진입)
        // 위 balance check와 -= 사이는 안전했지만
        // await 이후 다시 self의 상태를 가정할 수 없음
    }
    
    func credit(_ amount: Int) { balance += amount }
}

// await의 시각적 표시가 이 함정을 보이게 한다
// await가 없었다면 같은 코드처럼 보여서 invariant 위반을 놓침
```

---

## 🔬 내부 동작 원리

### 1. await의 SIL 표현

```swift
func sample() async {
    await someAsync()
}
```

```
SIL (단순화):

sil hidden [ossa] @sample : $@async () -> () {
bb0:
  %0 = function_ref @someAsync
  // await 지점
  hop_to_executor [mandatory] %... : $UnownedSerialExecutor
  %1 = apply [callee_isolation=nonisolated] [caller_isolation=nonisolated] %0() async
  // 재개 후 실행되는 코드
  return undef
}

// 핵심:
// hop_to_executor — actor 격리에 맞춰 executor 점프
// apply ... async — 비동기 호출, 일시정지 가능
```

### 2. LLVM IR / Coroutine ABI

```
async 함수는 LLVM의 *coroutine ABI*로 컴파일:

  llvm.coro.id - coroutine 시작
  llvm.coro.suspend - suspend 지점
  llvm.coro.resume - resume 진입
  llvm.coro.done - 완료 검사
  llvm.coro.destroy - cleanup

split coroutine:
  본문이 suspend 지점마다 자르고
  각 part가 독립 함수로 컴파일
  context object가 partial state를 들고 다님
```

### 3. hop_to_executor — actor 격리 점프

```
await가 actor 호출인 경우:
  [1] 호출 함수의 현재 executor 확인 (예: 메인 액터)
  [2] 호출 대상의 executor 확인 (예: DatabaseActor)
  [3] 둘이 같으면 직접 호출 (hop 없음)
  [4] 다르면 대상 executor의 큐로 dispatch (hop)
  [5] hop이 발생하면 작업이 다른 워커에서 재개

이게 actor 격리의 비용:
  같은 actor 내부 호출 = 거의 동기
  다른 actor 호출 = hop 비용 (dispatch overhead)
```

### 4. 동기 fast path

```
async 함수가 await 없이 즉시 결과를 반환할 수 있는 경우:

func cached() async -> Data {
    if let c = cache { return c }   // 동기 fast path
    return try await fetch()         // slow path
}

호출자:
  await cached()
  → cached의 반환이 동기적으로 가능 → suspend 없음
  → 호출자도 suspend 없이 다음 줄

→ 협력적 풀 워커는 그대로 유지
→ 측정상 동기 함수 호출과 거의 같음
```

### 5. continuation 등록의 실제

```
suspend가 일어나는 시점:

[1] await X() 호출
[2] X가 SUSPEND 표시 반환 (예: URLSession이 네트워크 IO 시작)
[3] X 내부에서 continuation을 시스템 어딘가에 저장
    - URLSession의 경우: 응답 디스패치 큐에 callback 등록
    - Task.sleep의 경우: 타이머 epoch에 등록
    - actor 호출의 경우: 그 actor의 직렬 큐에 등록
[4] 현재 함수는 자신의 continuation을 X의 시스템에 연결
[5] 워커 스레드는 자유 (다른 Task 처리)
[6] X의 시스템이 응답/이벤트를 받으면 등록된 continuation을 큐에 push
[7] 임의의 워커가 continuation pop → 호출자 재개
```

---

## 💻 실험으로 확인하기

### 실험 1: await 전후의 Thread.current 비교

```swift
Task {
    let t1 = Thread.current
    print("before: \(t1)")
    try await Task.sleep(for: .milliseconds(10))
    let t2 = Thread.current
    print("after: \(t2)")
    print("same? \(t1 === t2)")
}
// 출력 예:
// before: <NSThread: 0x1234>{number = 6}
// after:  <NSThread: 0x5678>{number = 4}
// same? false
// → await 후 스레드가 바뀜
```

### 실험 2: 동기 fast path 확인

```swift
class Cache {
    var data: [String: Int] = ["x": 42]
}

actor Service {
    let cache = Cache()
    
    func get(_ k: String) async -> Int {
        if let v = cache.data[k] { return v }   // fast path
        try? await Task.sleep(for: .seconds(1))  // slow path
        return -1
    }
}

let s = Service()
let start = ContinuousClock().now
let v = await s.get("x")  // 캐시 hit — fast path
print("got \(v) in \(start.duration(to: ContinuousClock().now))")
// ~ ms 단위 (actor hop만)
```

### 실험 3: try await vs await try (문법 검증)

```swift
func mayFail() async throws -> Int { return 42 }

// ✅ try await — 권장
let a = try await mayFail()

// ✅ try await 메서드 체이닝
let b = try await mayFail().description

// ❌ Swift 5+에서 await try는 문법 에러
// let c = await try mayFail()   // 컴파일 에러
```

### 실험 4: await 명시적 강제

```swift
// 컴파일러가 await 없으면 거부
func caller() async throws {
    let x = mayFail()  // ❌ Compile error: Expression is 'async' but is not marked with 'await'
}

// 정상
func ok() async throws {
    let x = try await mayFail()
}

// 핵심: 컴파일러가 *모든* async 호출에 await를 강제
//       → 일시정지 지점이 코드에서 항상 보임
```

### 실험 5: actor hop의 시각화 (Instruments)

```swift
@MainActor
class UI {
    func update() async {
        let data = await DataActor.shared.load()
        // 위 줄에서 메인 → DataActor hop
        // 결과 받은 후 DataActor → 메인 hop
        label.text = data
    }
}

actor DataActor {
    static let shared = DataActor()
    func load() async -> String {
        try? await Task.sleep(for: .milliseconds(100))
        return "loaded"
    }
}

// Instruments → Swift Concurrency 템플릿에서 hop을 시각화 가능:
// - 메인 액터에서 시작
// - DataActor로 hop
// - 100ms 대기
// - 메인 액터로 hop back
// - label.text 갱신
```

---

## 📊 측정

### await 호출 비용 (suspend 발생)

```
같은 actor 내부:                ~10~30 ns (직접 호출)
다른 actor 호출 (hop):          ~100~500 ns (dispatch)
nonisolated → actor (hop):     ~100~500 ns
network IO (실제 suspend):      ~수~수십 ms (네트워크 시간)
Task.sleep:                     ~수~수십 ms (타이머 정확도)
```

### await fast path vs slow path

```
캐시 hit (동기 완료):
  ~수십 ns 추가 비용
  
캐시 miss (실제 IO):
  IO 시간 + suspend/resume 비용 (~100~500 ns)
```

### 메인 액터 hop의 빈도와 비용

```
@MainActor 메서드를 100회 호출 (각 직렬):
  - 같은 액터에서 호출: ~1 μs
  - 백그라운드에서 호출: ~50~200 μs (hop 비용 × 100)

→ hot path에서 메인 액터 호출은 모아서 한 번에
```

---

## 🤔 트레이드오프

```
await의 가치:
  ✅ suspend 지점이 코드에서 시각적으로 명확
  ✅ 호출자가 일시정지 가능성을 디자인에 반영
  ✅ 컴파일러의 격리 검사 기준점
  ✅ try/catch와 자연스러운 결합
  ❌ "await" 키워드가 시각적 잡음 추가
  ❌ 모든 줄에 await 붙이는 게 장황 (특히 체이닝)

선택적 await가 안 되는 이유:
  암묵적이면:
    - 어디가 suspend인지 코드 리뷰로 확인 불가
    - actor 재진입 시 invariant 위반 추적 어려움
    - 디버거의 일관성 떨어짐
  
  명시적이면:
    - 보일러플레이트 증가
    - 그러나 *예측 가능성* 압도

언제 await가 자연스러운가:
  - 다단계 IO 흐름
  - 사용자 응답 대기
  - 시간 지연
  - 동시 작업 결과 합치기

언제 await가 어색한가:
  - 매우 빠른 함수가 async로 표시된 경우
  - 깊은 함수 호출 체인에서 매번 await
  - 동기 fast path가 99%인데 1%의 IO를 위해 async
```

---

## 📌 핵심 정리

```
await는 4가지를 수행
  [1] 표현식 호출 (async)
  [2] 동기 완료면 즉시 값 사용 (fast path)
  [3] suspend면 현재 함수도 suspend
       워커 풀에 반환, continuation 등록
  [4] 재개 시 다음 줄부터 (스레드는 다를 수 있음)

보장과 비보장
  보장: 순서, 반환값, throw 처리
  비보장: 스레드, 시간, 격리 유지, thread-local

try와 await의 순서
  try await (O)
  await try (X)

명시성의 가치
  - suspend 지점이 코드에 보임
  - actor 재진입 함정 가시화
  - 컴파일러 격리 검사 기준
  - 디버거 일관성

actor hop
  같은 actor: 거의 동기
  다른 actor: dispatch 비용
  hot path에서 hop 최소화

다음 챕터 예고
  03 → 상태머신 변환 (SIL/LLVM coroutine)
  04 → continuation 객체 (Checked vs Unsafe)
  05 → 협력적 풀 내부
  06 → async let 병렬
```

---

## 🤔 생각해볼 문제

**Q1.** "await는 줄 단위 명시"라는 디자인이 *암묵적 await*(예: JavaScript의 promise 자동 await)보다 가지는 장점은?

**Q2.** await 호출 후 Thread.current가 바뀐다는 사실을 이용해 의도적으로 메인 스레드 보장을 깨는 코드와, 그 보장을 회복하는 방법을 제시하라.

**Q3.** `let x = await cache.get(k)`가 99.9% 캐시 hit이라 거의 즉시 완료된다면, async로 만든 비용 대비 이득은 무엇인가?

> 💡 **해설**
>
> **Q1.** *명시적 await*의 핵심 가치는 (a) **추론 가능성** — 코드 리뷰자가 어디서 일시정지·재진입이 일어나는지 한눈에 본다. (b) **invariant 점검** — actor 안에서 await 사이에 *어떤 상태가 변할 수 있는지* 의식하게 강제한다. JS처럼 암묵적이라면 모든 함수 호출이 잠재적 suspend라 invariant 추론이 폭증한다. (c) **컴파일러 격리 검사 기준** — actor 격리, Sendable 검사가 정확히 await 지점에서 작동한다. (d) **디버거 일관성** — async 스택을 추적할 때 await가 명확한 분기점이 된다. JavaScript도 `await`를 명시하지만 일부 흐름(promise resolution chain)에서 암묵적 일시정지가 발생할 수 있다. Swift는 *모든* suspend가 await로 명시되어 더 엄격하다. 단점은 보일러플레이트지만, 동시성 코드에서 이는 *기능*에 가깝다 — 명시성이 곧 안전성.
>
> **Q2.** 의도적으로 메인 스레드 보장 깨기:
> ```swift
> @MainActor
> class VM {
>     func updateUI(_ s: String) {
>         // 메인 스레드 위라고 가정
>         label.text = s
>     }
> }
> 
> let vm = VM()
> Task.detached {
>     // 메인 액터 격리 없음 — 임의 워커
>     // vm.updateUI("x")  // ❌ 컴파일 에러: actor-isolated
>     await MainActor.run { vm.updateUI("x") }   // ✅ 명시적 hop
> }
> ```
> 또 `nonisolated` 메서드를 통해 우회할 수 있는데 그 안에서 UI 객체를 만지면 위험. 회복: (a) `@MainActor` 표시로 컴파일러가 격리 강제. (b) `await MainActor.run { ... }`로 명시적 점프. (c) `Task { @MainActor in ... }`로 메인 액터 격리된 Task. 이 모두 컴파일러가 안전성을 검증한다.
>
> **Q3.** 99.9% fast path여도 async를 만들 이유: (a) **0.1%의 slow path 처리** — IO가 일어나는 드문 경우에 호출자가 동기 블로킹 없이 처리 가능. (b) **호출자 디자인 자유** — 호출자가 결과를 기다리는 동안 다른 작업을 인터리브할 수 있음. (c) **취소 통과** — async 체인은 취소 신호가 자동 전파. (d) **API 일관성** — 같은 모듈의 다른 함수가 async라면 한 함수만 동기로 두면 일관성 깨짐. 비용 대비: 동기 fast path에 ~수십 ns 오버헤드. hot path에서 1억 회 호출 시 ~수 초 추가. 일반 앱에선 무시 가능, 게임 엔진/HFT 같은 hot path에선 측정 필요. *대안*: async 버전과 동기 버전을 둘 다 제공 (`func get(_ k: String) -> Int?` + `func getAsync(_ k: String) async -> Int`). API 표면이 커지지만 hot path에 동기 선택지 제공.

---

<div align="center">

**[⬅️ 이전: async 함수](./01-async-function.md)** | **[🏠 홈으로](../README.md)** | **[다음: 상태머신 변환 ➡️](./03-state-machine.md)**

</div>
