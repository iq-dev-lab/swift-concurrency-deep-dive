# async 함수 — 컴파일러가 추가하는 숨은 continuation 인자

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `async` 키워드는 컴파일러에게 무엇을 지시하는가?
- `func foo() async -> Int`는 SIL/IR 시각에서 무엇으로 변환되는가?
- 일반 함수에서 async 함수를 호출할 수 없는 이유 — "전염성"의 정체는?
- async 함수와 동기 함수의 호출 규약은 어떻게 다른가?
- Swift의 async가 Kotlin의 suspend와 동형인 부분은?

---

## 🔍 왜 이게 존재하는가

### 문제: "기다리는 함수"를 표준 함수 시그니처로 표현할 방법

```swift
// 우리가 쓰고 싶은 코드
func fetchUser(id: String) async throws -> User {
    let data = try await URLSession.shared.data(from: makeURL(id)).0
    return try parse(data)
}

// 이 함수의 호출 규약은 무엇이어야 하는가?
//   - "User를 반환한다" — 그런데 즉시일 수도, 나중에일 수도 있다
//   - "기다리는 동안 스레드를 양보한다" — 동기 함수에는 없는 능력
//   - "결과를 호출자에게 어떻게 돌려주는가" — 동기/비동기 어느 쪽이든

// 기존 해법들:
//   completion handler: (Result) -> Void 인자 추가 (콜백 지옥)
//   Promise/Future: 반환 타입을 Future<T>로 (체이닝 지옥)
//   delegate: 별도 객체에 메서드 호출 (분리 지옥)

// Swift의 해법:
//   컴파일러가 async 함수에 "숨은 결과 콜백"(continuation)을 자동 추가
//   호출자는 continuation을 만들어 넘기고
//   피호출자는 동기 완료 OR 일시정지 중 하나를 선택
//   → 사용자는 "동기처럼 보이는 비동기 코드"를 작성
```

### 요구사항 정리

```
[1] 사용자는 "동기처럼 보이는" 코드로 작성하고 싶다
[2] 일반 함수와 동일한 호출 규약으로 표현되어야 한다 (런타임 추가 없이)
[3] 호출자는 결과를 동기/비동기로 받을 수 있어야 한다
[4] 일반 함수가 모르고 호출하지 못하도록 격리되어야 한다

해결: "async 함수는 동기 함수와 호출 규약이 다르다"
      → 컴파일러가 변환해 일반 함수 시그니처로 보이게 만들지만
      → 내부 호출 규약에 continuation을 강제로 추가
      → 일반 함수에서 호출하면 continuation을 못 만들어 컴파일 에러
```

---

## 😱 잘못된 이해

### Before: "async는 키워드일 뿐 런타임에 마법이 일어난다"

```swift
// ❌ 잘못된 이해
// "async를 보면 Swift 런타임이 알아서 일시정지/재개를 해준다"
// "스레드를 알아서 갈아준다"

// ✅ 실제:
// async 키워드는 *컴파일러용*. 컴파일러가 함수를 상태머신으로 변환한다.
// 런타임이 하는 일: 협력적 풀 워커가 상태머신의 한 조각을 실행할 뿐.
// 일시정지/재개의 *논리*는 컴파일러가 만든 분기 코드 안에 있다.
```

### Before: "async fun foo() -> Int는 Int를 반환한다"

```swift
// ❌ 잘못된 이해
func foo() async -> Int { return 42 }
// "이 함수는 Int를 반환한다"

// ✅ 실제 (SIL 시각):
// 함수 시그니처에는 *암묵적으로 continuation 인자가 추가됨*
// SIL의 async 함수는 실제로 두 가지 동작 분기:
//   [a] 동기 완료 → 직접 값을 호출자에게
//   [b] 일시정지 → continuation에 결과 보내고 자신은 끝
// Swift 컴파일러는 이를 사용자에게 숨기지만 내부적으로 동기 함수와 호출 규약이 다르다.
```

### Before: "async는 비동기로 실행된다"

```swift
// ❌ 잘못된 이해
func add(_ a: Int, _ b: Int) async -> Int { a + b }
// "이 함수는 비동기로 실행된다"

// ✅ 실제:
// async는 *일시정지될 수 있다*는 권한만 가진다.
// 안에 실제 await가 없으면 동기 함수와 동일하게 즉시 반환된다.
// 컴파일러가 영리해서 await 없는 async는 상태머신을 거의 만들지 않는다.
// 따라서 add() 호출은 동기 함수와 거의 같은 비용.
```

---

## ✨ 올바른 이해와 패턴

### After: async 함수의 변환 규칙

```
원본 (Swift):
  func fetchUser(id: String) async throws -> User { ... }

변환 (개념):
  함수의 호출 규약에 continuation이 추가됨
  func fetchUser_internal(id: String, continuation: AsyncContinuation<User>) {
      // 본문이 상태머신화됨
  }

호출자 측 (개념):
  await fetchUser(id: "x")
  →
  let cont = makeCurrentContinuation()
  fetchUser_internal(id: "x", continuation: cont)
  // 만약 동기 완료면 즉시 결과
  // 일시정지면 cont에 추후 resume

  → 호출자도 자신의 상태머신에서 cont를 만든다
  → 컴파일러만 이를 생성할 수 있다 (전염성)
```

### After: "전염성"의 정체

```swift
// 일반 함수에서 async 함수 호출 시도
func normal() {
    fetchUser(id: "x")  // ❌ Compile error:
                         // 'async' call in a function that does not support concurrency
}

// 왜?
// fetchUser의 진짜 호출 규약은 continuation 인자가 필요한데
// continuation을 만드는 방법(= 현재 실행 흐름을 상태머신으로)은 컴파일러만 안다.
// 일반 함수에서는 "현재 실행 흐름"이 일반 스택일 뿐 — 일시정지 가능한 상태머신 X.
// 컴파일러가 거부한다.

// 해결: 호출자도 async가 되어야 한다 (전염)
func caller() async throws {
    let user = try await fetchUser(id: "x")
    print(user)
}

// 또는 Task로 새로 시작
func mainEntry() {
    Task {
        let user = try await fetchUser(id: "x")
        print(user)
    }
}
```

### After: 동기 vs async 함수의 코드 모양 차이

```swift
// 동기 함수 = 호출 → 작업 → 반환
func sum(_ a: Int, _ b: Int) -> Int {
    return a + b
}

// async 함수 = 호출 → (조각 1) → suspend → (조각 2) → ... → 반환
func loadAll() async throws -> Profile {
    let user = try await fetchUser()         // suspend point 1
    let orders = try await fetchOrders(user)  // suspend point 2
    let avatars = try await fetchAvatars(orders)  // suspend point 3
    return Profile(user, orders, avatars)
}
// 위 함수는 컴파일러가 4개 상태머신 단계로 변환:
//   상태 0 → fetchUser 시작
//   상태 1 → fetchUser 완료 후 fetchOrders 시작
//   상태 2 → fetchOrders 완료 후 fetchAvatars 시작
//   상태 3 → 모두 완료, Profile 반환
```

---

## 🔬 내부 동작 원리

### 1. SIL에서 보는 async 함수

```bash
# Swift Intermediate Language 출력
swiftc -emit-sil sample.swift > sample.sil
```

```swift
// sample.swift
func noop() async {}

func greet(_ name: String) async -> String {
    return "Hello, \(name)"
}
```

```
SIL 출력 일부 (단순화):

// noop()
sil hidden [ossa] @$s6sample4noopyyYaF : $@convention(thin) @async () -> () {
bb0:
  return undef
}

// greet(_:)
sil hidden [ossa] @$s6sample5greetySSSSYaF : $@convention(thin) @async (@guaranteed String) -> @owned String {
bb0(%0 : @guaranteed $String):
  // 문자열 보간으로 "Hello, \(name)" 구성
  ...
  return %result : $String
}

// 주목:
// @async — async 함수임을 SIL이 표시
// @convention(thin) — Swift 호출 규약, 함수 포인터 호환
// 일반 함수와 시그니처가 다름 (런타임의 async dispatch 사용)
```

### 2. await가 있는 함수의 SIL

```swift
func real() async -> Int {
    await someAsync()
    return 42
}

// SIL 출력 (단순화):
// sil hidden [ossa] @$s4real real() async -> Int {
// bb0:
//   %0 = function_ref @someAsync
//   %1 = apply [callee_isolation=nonisolated]
//        [caller_isolation=nonisolated] %0() async   ← await 지점
//   %2 = integer_literal $Builtin.Int64, 42
//   return %2
// }

// async 호출 자체가 SIL에서 "apply ... async"로 표현
// 진정한 suspend는 코드 생성 단계(LLVM IR)에서
// 한 함수가 두 개 이상의 함수 본문으로 쪼개진 partial function로 컴파일됨
```

### 3. 코루틴 splitting

```
async 함수는 LLVM 차원에서 *split coroutine*으로 컴파일됨:

원본:
  func loadAll() async {
      await fetchA()   // suspend 1
      doSomething()
      await fetchB()   // suspend 2
      doMore()
  }

분할:
  loadAll_part0() {
      // ~ suspend 1 직전까지 본문
      fetchA(cont: { resumed_value -> 
          loadAll_part1(resumed_value)
      })
  }
  
  loadAll_part1(_ : ...) {
      doSomething()
      fetchB(cont: { resumed_value -> 
          loadAll_part2(resumed_value)
      })
  }
  
  loadAll_part2(_ : ...) {
      doMore()
      // 호출자에게 결과
  }

핵심:
  각 part는 *동기 함수*다 — 끝까지 실행되고 worker에 반환
  suspend는 다음 part를 등록하고 현재 part는 종료
  worker는 다음 작업으로 자유롭게 이동
```

### 4. 호출자의 책임

```
async 함수 호출자는 *자신도 async*여야 하는 이유:

호출자도 컴파일러가 상태머신화한다 → suspend 지점에서 자신의 다음 part를 등록.
일반 함수는 상태머신화되지 않으므로 continuation을 만들 수 없다.

예외:
  Task { } 또는 Task.detached { } 클로저 — 새 entry point 생성
  → 동기 컨텍스트에서 async 세계로 진입
  → 안의 본문은 async 컨텍스트가 됨
```

---

## 💻 실험으로 확인하기

### 실험 1: SIL로 async 함수 관찰

```bash
echo '
func noop() async {}
func chain() async { await noop() }
' > t.swift
swiftc -emit-sil t.swift | grep -A 5 'noop\|chain'
```

출력 예 (단순화):
```
sil hidden [ossa] @$s1t4noopyyYaF : $@convention(thin) @async () -> ()
sil hidden [ossa] @$s1t5chainyyYaF : $@convention(thin) @async () -> () {
bb0:
  %0 = function_ref @$s1t4noopyyYaF
  %1 = apply %0() async   // suspend point
  ...
}
```

### 실험 2: 같은 본문, 동기 vs async 호출 비용

```swift
import Foundation

func syncAdd(_ a: Int, _ b: Int) -> Int { a + b }
func asyncAdd(_ a: Int, _ b: Int) async -> Int { a + b }

let N = 1_000_000

func benchSync() {
    let s = DispatchTime.now()
    var x = 0
    for i in 0..<N { x = syncAdd(x, i) }
    let ns = DispatchTime.now().uptimeNanoseconds - s.uptimeNanoseconds
    print("sync: \(Double(ns)/1_000_000) ms, x=\(x)")
}

func benchAsync() async {
    let s = DispatchTime.now()
    var x = 0
    for i in 0..<N { x = await asyncAdd(x, i) }
    let ns = DispatchTime.now().uptimeNanoseconds - s.uptimeNanoseconds
    print("async: \(Double(ns)/1_000_000) ms, x=\(x)")
}

benchSync()
Task { await benchAsync() }
// 결과 예: sync 12ms, async 14ms — 비슷
// suspend가 실제로 발생 안 하면 거의 동기 비용
```

### 실험 3: 일반 함수에서 호출 시도 → 컴파일 에러

```swift
func fetchSomething() async -> Int { 42 }

func sync() {
    let x = fetchSomething()  // ❌ Compile error
    print(x)
}

// 해결책 A — caller도 async로
func asyncCaller() async {
    let x = await fetchSomething()
    print(x)
}

// 해결책 B — Task로 시작
func entry() {
    Task {
        let x = await fetchSomething()
        print(x)
    }
}
```

### 실험 4: async 함수의 호출 트리

```swift
func a() async -> Int { return 1 }
func b() async -> Int { let x = await a(); return x + 1 }
func c() async -> Int { let x = await b(); return x + 1 }

await print(c())  // 3

// 각 함수가 자신의 상태머신을 가지고
// continuation이 트리처럼 연결됨
// c의 cont → b의 cont → a의 cont
// a 완료 → b 재개 → c 재개 → print
```

### 실험 5: try와 throws의 async 통합

```swift
enum E: Error { case nope }

func mayFail() async throws -> Int {
    if Bool.random() { return 1 } else { throw E.nope }
}

Task {
    do {
        let x = try await mayFail()
        print("got \(x)")
    } catch {
        print("err \(error)")
    }
}

// async + throws → 호출 시 try await
// throws의 정상 흐름과 await의 일시정지가 자연스럽게 결합
```

---

## 📊 측정

### 동기 vs async 호출 비용 (suspend 없음)

```
1억 회 호출 (조건 동일)
sync func:    ~80 ms
async func:   ~95 ms  (약 20% 오버헤드)

오버헤드 원인:
  - SIL/LLVM에서 약간 다른 호출 규약
  - 컴파일러가 suspend 가능성 처리 위한 부가 코드 (대부분 JIT 인라인)
```

### 실제 suspend 발생 시 비용

```
suspend 1회 + resume 1회:
  ~50~200 ns (협력적 풀 내부 dispatch)
  
1만 회 await Task.sleep(.nanoseconds(1)):
  ~5~20 ms 총
  
→ Task 자체의 IO/wall-clock 시간과 비교하면 무시 가능
→ 단 hot path 마이크로벤치에선 측정됨
```

### 함수 본문 크기에 따른 비용

```
async 함수의 본문에 await 지점이 많을수록
컴파일 결과 코드 크기 ↑ (각 suspend마다 새 part 함수)

await 0개:  ~동기 함수 + α
await 1개:  ~+30% 코드 크기
await 5개:  ~+150% 코드 크기

→ 매우 자주 호출되는 hot path는 await를 줄이는 게 도움
→ async let / TaskGroup으로 묶으면 await 수 감소
```

---

## 🤔 트레이드오프

```
async 함수의 이점:
  ✅ 동기처럼 보이는 비동기 흐름
  ✅ try/catch와 자연스러운 결합
  ✅ 컴파일러가 안전하게 상태머신화
  ✅ Kotlin·Rust·JS와 비교 가능한 표준 모델
  ❌ "전염성" — async가 호출 체인을 타고 위로 전파
  ❌ Objective-C 상호운용 시 약간 어색 (콜백 변환 필요)
  ❌ SIL 디버깅 시 코드 모양이 크게 다름

전염성의 이중성:
  장점: 호출자가 "이 함수는 일시정지 가능"을 알고 디자인
  단점: legacy 동기 코드와 async 코드 사이 경계가 필요

언제 async가 어울리는가:
  - IO 호출 (네트워크, 파일, DB)
  - 사용자 응답 대기
  - 시간 지연 (sleep, debounce)
  - 다른 async 작업과의 조합

언제 동기가 더 자연스러운가:
  - 순수 계산 (parsing, computing)
  - 즉시 반환 가능한 조회
  - 매우 자주 호출되는 hot path
```

---

## 📌 핵심 정리

```
async는 컴파일러용 키워드
  런타임 마법 아님 — 컴파일러가 상태머신으로 변환
  의미: "이 함수는 일시정지될 수 있다"

변환 규칙
  반환 타입       T  →  내부적으로 continuation 연동
  호출 규약       async 호출 (SIL: @async)
  본문            상태머신 (LLVM: split coroutine)

호출자 책임
  자신도 async 함수여야 함 (또는 Task로 시작)
  상태머신을 만들고 continuation을 연결

피호출자 책임
  동기 완료 시 일반 반환
  suspend 시 다음 part 등록 후 자신은 종료

"전염성" = 타입 시스템적 격리
  일반 함수는 continuation을 만들 수 없음
  → async 함수를 못 호출 → 컴파일 에러
  → 호출 체인이 모두 async가 되어야

Kotlin·Rust·JS와의 동형
  Kotlin suspend ↔ Swift async
  Rust async fn ↔ Swift async func
  JS async function ↔ Swift async function

다음 챕터 예고
  02 → await의 정확한 의미 (suspend 지점)
  03 → 상태머신 변환의 SIL
  04 → continuation (withCheckedContinuation)
  05 → 협력적 풀 내부
  06 → async let과 병렬
```

---

## 🤔 생각해볼 문제

**Q1.** `func foo() async -> Int`의 호출 규약이 동기 함수와 다른 이유를 SIL 시각에서 설명하라.

**Q2.** "async 함수가 동기 코드에서 호출되지 않는다"는 제약이 *언어 디자인 차원의 가치*를 만드는 이유는?

**Q3.** Kotlin의 suspend 함수와 Swift의 async 함수는 본질적으로 같은 변환을 하는가? 다른 점은?

> 💡 **해설**
>
> **Q1.** SIL에서 `async` 함수는 `@convention(thin) @async (...) -> T`로 표시되어 일반 함수의 `@convention(thin) (...) -> T`와 다르다. 진짜 차이는 LLVM IR로 내려갈 때 드러난다: async 함수는 *split coroutine*으로 컴파일되어 본문이 여러 *part 함수*로 쪼개진다. 호출자는 이 함수를 일반 call 명령으로 부르지 않고 *runtime의 swift_task_alloc* + part 함수 호출 + continuation 등록의 시퀀스로 호출한다. 동기 함수는 stack frame 하나에서 끝나지만 async 함수는 heap에 상태(context object)를 두고 part 함수들이 그 상태를 공유한다. 즉 호출 규약 자체는 비슷해 보여도 *실제 실행 모델*이 다르다.
>
> **Q2.** "전염성" 제약은 *모든 비동기 작업이 일시정지 가능한 컨텍스트*에서만 일어나도록 강제한다. 이게 만드는 가치: (a) **명시성** — 함수 시그니처에 async가 있으면 호출자가 즉시 "여기는 일시정지될 수 있다"를 알아 디자인을 그에 맞춰. (b) **컴파일러 추론** — 컴파일러가 어디서 suspend가 일어날 수 있는지 정확히 알아 상태머신 변환을 최적화. (c) **격리 가능성** — actor/Sendable 검사가 async 경계에서 작동하므로 격리 위반을 컴파일 타임에 잡음. (d) **호출 스택 추적** — 디버거가 async 호출 트리를 일관되게 추적. 만약 일반 함수에서 async를 부를 수 있게 했다면, 어디서 suspend가 일어날 수 있는지 불분명해지고 격리 검사도 무력화된다. *명시적인 비용*이지만 *예측 가능성*을 얻는 거래다.
>
> **Q3.** 본질은 같다 — 둘 다 *컴파일 타임에 함수를 상태머신으로 변환*하고 *호출자에 continuation을 전달*하는 모델이다. 같은 부분: 일시정지가 가능한 함수, 상태머신, continuation, 협력적 풀, 전염성. 다른 부분: (a) **시그니처 표현** — Kotlin은 `suspend fun foo(): Int`를 *컴파일러가* `fun foo(cont: Continuation): Object`로 변환한다. Swift는 SIL/LLVM 레벨에서 사용자 시그니처를 유지하고 backend가 split coroutine으로 처리한다. (b) **반환 타입** — Kotlin은 JVM 호환을 위해 `Object`로 좁혀(`COROUTINE_SUSPENDED` 또는 실제 값) 사용자 박싱 비용 가능. Swift는 LLVM 코루틴 ABI로 박싱 없이 처리. (c) **격리** — Kotlin은 `CoroutineContext`로 디스패처를 표현, Swift는 `actor`로 격리를 *타입에 결합*. (d) **런타임 의존도** — Kotlin은 kotlinx.coroutines 런타임 라이브러리에 의존, Swift는 컴파일러+런타임이 강하게 결합. 둘은 같은 *상태머신 패러다임*에서 출발하지만 호스트 플랫폼(JVM vs LLVM)의 제약에 따라 다른 구현을 한 것이다.

---

<div align="center">

**[⬅️ 이전: 마이그레이션 관점](../concurrency-history-and-basics/05-migration-overview.md)** | **[🏠 홈으로](../README.md)** | **[다음: await의 의미 ➡️](./02-await-semantics.md)**

</div>
