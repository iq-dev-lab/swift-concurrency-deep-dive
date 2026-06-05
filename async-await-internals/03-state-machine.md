# 상태머신 변환 — async 함수의 컴파일러 변환과 Kotlin과의 동형성

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- async 함수가 *상태머신*이 된다는 말의 정확한 의미는?
- LLVM의 *coroutine ABI*는 어떻게 상태머신을 함수 분할로 표현하는가?
- Kotlin의 CPS 변환과 Swift의 split coroutine은 어디까지 동형인가?
- 지역 변수는 어디에 보존되는가? heap인가 stack인가?
- 상태머신화된 함수는 디버거에서 어떻게 보이는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 일시정지 후 정확히 그 자리에서 재개해야 한다

```swift
func loadAll() async -> Profile {
    let user = await fetchUser()         // 1
    let orders = await fetchOrders(user)  // 2 — user를 보존해야 함
    let avatars = await fetchAvatars(orders)  // 3 — orders 보존
    return Profile(user, orders, avatars)  // 4 — 셋 다 보존
}
```

```
일시정지 후 재개 시 필요한 정보:
  [a] 어디까지 실행했는가 (label/state)
  [b] 지역 변수의 값 (user, orders, avatars)
  [c] 어디로 결과를 전달할까 (caller의 continuation)
  [d] cancel/throw 상태

스택 프레임에 보존하면? — 안 됨
  스택은 함수 호출 종료 시 사라짐
  await에서 워커 스레드가 반환되면 스택은 사라짐
  → 이 정보를 *heap의 상태 객체*에 보존해야 함

그 상태 객체 + label 기반 분기 = 상태머신
```

### 상태머신화의 의미

```
원본 함수:
  fn() { 
    work A
    await X   <─ suspend
    work B
    await Y   <─ suspend
    work C
  }

상태머신:
  state object {
    label: Int      // 0 / 1 / 2 / 3
    A_vars: ...     // A 단계 지역 변수
    B_vars: ...     // B 단계까지 보존된 값들
    C_vars: ...
  }
  
  fn_part0(state) { 
    state.label = 1
    do work A
    call X with state as continuation
    return
  }
  
  fn_part1(state, X_result) {
    state.label = 2
    do work B
    call Y with state as continuation
    return
  }
  
  fn_part2(state, Y_result) {
    state.label = 3
    do work C
    return result to caller
  }
```

---

## 😱 잘못된 이해

### Before: "Swift의 async는 Kotlin과 다른 방식이다"

```swift
// ❌ 잘못된 이해
// "Swift는 LLVM 위에서 도니까 Kotlin/JVM의 CPS와 완전히 다른 메커니즘"

// ✅ 실제:
// 본질은 같다 — 상태머신.
// Kotlin: 컴파일러가 직접 Java 메서드 + Continuation 인자로 변환
// Swift:  컴파일러가 SIL + LLVM coroutine ABI로 변환
// 결과는 둘 다 "상태머신 객체 + 분기 가능한 함수들"
// 차이는 *호스트 플랫폼*(JVM vs LLVM)의 제약일 뿐
```

### Before: "지역 변수는 스택에 저장된다"

```swift
// ❌ 잘못된 이해
func work() async {
    let large = ByteArray(count: 1_000_000)  // "스택에 1MB"
    await sleep()
    use(large)
}
// "1MB가 스택에 보존된다"

// ✅ 실제:
// async 함수의 지역 변수는 *상태 객체*에 보존됨 (heap).
// 함수가 suspend되면 스택 프레임은 사라지고
// 모든 보존된 변수는 heap 상태 객체에서 다음 part로 전달됨.
// → 1MB는 heap에 (단 ARC로 관리)
// → 너무 큰 캡처는 메모리 압박 야기
```

### Before: "한 async 함수는 한 함수다"

```swift
// ❌ 잘못된 이해
// "코드에 async func foo 하나 쓰면 실제로 함수 하나가 컴파일된다"

// ✅ 실제:
// LLVM의 coroutine ABI는 함수를 *여러 part 함수*로 분할한다.
// suspend 지점마다 새 part 함수가 생성됨.
// 디버거의 스택 트레이스에서 "foo의 N번째 part"처럼 보일 수 있다.
// 또 백트레이스가 일반 동기 함수와 다르게 보일 수 있다.
```

---

## ✨ 올바른 이해와 패턴

### After: 상태머신의 3가지 구성 요소

```
[1] 상태 객체 (Context)
   - heap에 할당
   - label 필드 (현재 어디까지)
   - 보존할 지역 변수들
   - 호출자의 continuation 참조

[2] Part 함수들
   - 원본 함수가 suspend 지점마다 분할된 결과
   - 각 part는 동기 함수
   - 끝까지 실행되고 다음 part 등록 후 반환

[3] 디스패처 (Executor)
   - part 함수를 실행할 워커 스레드 제공
   - 협력적 풀이 보통 그 역할
```

### After: Kotlin vs Swift의 비교

```
                    Kotlin                    Swift
호스트              JVM                       LLVM
변환 단계           컴파일러 → JVM 바이트코드  컴파일러 → SIL → LLVM IR
숨은 인자          Continuation 마지막 인자    SIL의 @async 호출 규약
                                              (LLVM coroutine ABI로 변환)
상태 클래스         별도 ContinuationImpl 클래스 LLVM이 만든 context object
                                              (heap allocation)
파트 분할           switch (label) 기반        split coroutine (여러 함수)
"전염성"            suspend 함수만 호출 가능    async 함수만 호출 가능
디스패처            CoroutineDispatcher        Executor (협력적 풀)
                    (kotlinx.coroutines)       (런타임)

→ 결과적으로 같은 상태머신 패러다임
→ 디테일은 호스트 플랫폼에 따라 다르지만 사용자 시점에선 거의 동일
```

### After: 상태머신 변환 예시

```swift
// 원본
func loadAll() async -> Profile {
    let user = await fetchUser()         // suspend 1
    let orders = await fetchOrders(user)  // suspend 2
    let avatars = await fetchAvatars(orders)  // suspend 3
    return Profile(user, orders, avatars)
}

// 컴파일러가 만드는 의사 코드 (개념):
struct LoadAllContext {
    var label: Int = 0
    var user: User?
    var orders: Orders?
    var avatars: Avatars?
    var caller_continuation: ...
}

func loadAll_part0(ctx: inout LoadAllContext) {
    ctx.label = 1
    fetchUser(continuation: ctx)   // suspend
}

func loadAll_part1(ctx: inout LoadAllContext, _ userResult: User) {
    ctx.user = userResult
    ctx.label = 2
    fetchOrders(user: userResult, continuation: ctx)   // suspend
}

func loadAll_part2(ctx: inout LoadAllContext, _ ordersResult: Orders) {
    ctx.orders = ordersResult
    ctx.label = 3
    fetchAvatars(orders: ordersResult, continuation: ctx)   // suspend
}

func loadAll_part3(ctx: inout LoadAllContext, _ avatarsResult: Avatars) {
    ctx.avatars = avatarsResult
    let result = Profile(ctx.user!, ctx.orders!, ctx.avatars!)
    ctx.caller_continuation.resume(returning: result)
}
```

---

## 🔬 내부 동작 원리

### 1. LLVM Coroutine ABI

```
LLVM의 coroutine intrinsics (개념):

  llvm.coro.id      — coroutine 시작 표시
  llvm.coro.alloc   — frame(state object) 할당
  llvm.coro.begin   — frame 초기화 완료
  llvm.coro.suspend — suspend 지점 (정수 token 반환)
  llvm.coro.resume  — resume 진입
  llvm.coro.destroy — coroutine 종료 시 cleanup
  llvm.coro.end     — coroutine 본문 끝

이를 활용해 LLVM이 자동으로:
  - 함수 본문을 part로 분할
  - frame 구조체 디자인
  - resume/destroy 함수 생성

Swift는 coroutine ABI 중 *splitted coroutine* 변형을 사용.
```

### 2. SIL의 hop_to_executor

```swift
@MainActor
func update() async {
    await DataActor.shared.load()
    label.text = "done"
}
```

```
SIL (단순화):

sil [ossa] @update : $@async () -> () {
bb0:
  hop_to_executor %mainActorExecutor   // 메인 액터로 진입
  
  %0 = function_ref @DataActor.load
  
  hop_to_executor %dataActorExecutor   // DataActor로 hop
  %1 = apply %0() async
  hop_to_executor %mainActorExecutor   // 메인으로 다시 hop
  
  // label.text = "done" 실행
  return
}

// hop_to_executor가 진짜 actor 디스패치
// SIL 시각에서는 명령 하나지만 런타임에서는 큐 enqueue/스레드 점프
```

### 3. Context Object의 메모리 구조

```
상태 객체 (heap):
  ┌──────────────────────────┐
  │ 메타데이터 헤더             │ (8~16 B)
  ├──────────────────────────┤
  │ 다음 실행할 함수 포인터      │ (8 B) — resume 함수
  ├──────────────────────────┤
  │ 종료 함수 포인터            │ (8 B) — destroy 함수
  ├──────────────────────────┤
  │ 부모 task context 참조      │ (8 B)
  ├──────────────────────────┤
  │ 보존된 지역 변수 (state)    │
  │   var1: ...                │
  │   var2: ...                │
  │   ...                      │
  ├──────────────────────────┤
  │ 호출자의 continuation       │
  └──────────────────────────┘

크기: 보통 ~100~500 bytes (캡처에 따라 다름)
ARC로 관리 — 마지막 reference 해제 시 cleanup
```

### 4. 컴파일러 최적화

```
async 함수에 적용되는 최적화:

[a] suspend가 없으면 상태머신 생략
   func add(_ a: Int, _ b: Int) async -> Int { a + b }
   → 동기 함수와 거의 동일 코드 생성

[b] tail suspend call 최적화
   func wrapper() async -> Int { await inner() }
   → wrapper 자신의 상태 객체 없이 inner의 결과를 caller로 직접 전달

[c] 지역 변수 escape 분석
   suspend 사이에 살아있어야 할 변수만 context에 보존
   다른 것은 stack 또는 register에

[d] hop 최적화
   같은 actor 내부 호출은 hop 명령 제거
   nonisolated 함수는 hop 없음
```

### 5. 디버깅 시 보이는 모습

```
Xcode 디버거의 async 스택 트레이스:

  thread #1 — Task <Task ID>
    frame #0: loadAll() async (part 2)   ← 현재 실행 중인 part
    frame #1: <async context restored>
    frame #2: caller() async
    frame #3: Task.runBody

  주목할 점:
  - "part 2" 같은 표시
  - <async context restored>는 suspend/resume 경계
  - 일반 동기 스택과 다른 모양
```

---

## 💻 실험으로 확인하기

### 실험 1: SIL에서 상태머신 보기

```bash
echo '
func loadAll() async -> Int {
    let a = await fetchA()
    let b = await fetchB()
    return a + b
}
func fetchA() async -> Int { 1 }
func fetchB() async -> Int { 2 }
' > sm.swift

swiftc -emit-sil sm.swift > sm.sil
grep -A 30 'loadAll' sm.sil
```

출력에서 보이는 것:
- `@async` 표시
- `apply ... async` 호출
- 보존되는 변수의 alloc_stack 또는 alloc_box

### 실험 2: LLVM IR에서 split 확인

```bash
swiftc -emit-ir sm.swift > sm.ll
grep 'define.*loadAll\|llvm.coro' sm.ll | head -50
```

여러 part 함수가 보임:
- `loadAll`의 entry
- `loadAll.resume.0` (첫 번째 suspend 후 진입점)
- `loadAll.resume.1` (두 번째 suspend 후)
- `loadAll.destroy` (정리)

### 실험 3: 캡처가 큰 async 함수의 메모리

```swift
import Foundation

func work() async {
    let buffer = [UInt8](repeating: 0, count: 1_000_000)  // 1MB 캡처
    try? await Task.sleep(for: .seconds(10))   // 10초 일시정지
    print(buffer.count)
}

Task { await work() }
Task { await work() }
Task { await work() }

// Activity Monitor 또는 ps로 RSS 측정
// 3개 Task가 일시정지된 동안 ~3MB 추가 heap 사용 확인
```

### 실험 4: 동기 함수 호출 비용 비교

```swift
func sync(_ a: Int) -> Int { a + 1 }
func asyncNoSuspend(_ a: Int) async -> Int { a + 1 }
func asyncWithSuspend(_ a: Int) async -> Int {
    await Task.yield()
    return a + 1
}

let N = 100_000

await measureTime("sync") {
    var x = 0
    for _ in 0..<N { x = sync(x) }
    return x
}

await measureTime("async no suspend") {
    var x = 0
    for _ in 0..<N { x = await asyncNoSuspend(x) }
    return x
}

await measureTime("async with yield") {
    var x = 0
    for _ in 0..<N { x = await asyncWithSuspend(x) }
    return x
}

// 결과 (대략):
// sync:              ~1 ms
// async no suspend:  ~1.5 ms (거의 같음)
// async with yield:  ~100~500 ms (실제 suspend 비용)
```

### 실험 5: 디버거에서 async 스택

```swift
Task {
    await level1()
}

func level1() async { await level2() }
func level2() async { await level3() }
func level3() async {
    // break point here
    print("hit")
}
```

Xcode 디버거 → Debug Navigator → 스택 트레이스
- 일반 함수와 다른 모양 (`<async context restored>`, part 번호 등)
- `bt` 명령에서 자세히 볼 수 있음

---

## 📊 측정

### 상태 객체 크기 (캡처에 따라)

```
async 함수의 context object 크기:
  최소 (메타데이터만):       ~64 B
  + 보존 변수 (Int 하나):     ~80 B
  + 보존 변수 (String):       ~96 B
  + 캡처 큰 객체 (Array<UInt8>): ~80 B + 별도 heap (Array)

→ 일반적으로 100~500 B
→ 의도치 않게 큰 캡처는 메모리 폭증
```

### 분할 후 코드 크기

```
원본 async 함수 vs 분할 결과:
  await 0개: 원본 크기 + 약간
  await 1개: 약 2배
  await 5개: 약 4~5배

→ 컴파일된 바이너리 크기에 영향
→ 매우 자주 호출되는 함수는 await를 묶는 게 유리
```

### Kotlin vs Swift 상태머신 비용

```
suspend 1회 비용 (캐시 hit, 즉시 resume):
  Kotlin (JVM):  ~100~300 ns (object allocation + label switch)
  Swift (LLVM):  ~50~200 ns (frame alloc + resume call)

→ 비슷한 수준
→ JVM은 escape analysis로 종종 stack alloc 가능
→ Swift는 ARC 비용이 약간 있음
```

---

## 🤔 트레이드오프

```
상태머신화의 비용:
  ✅ 일시정지/재개 가능
  ✅ heap 객체로 자유로운 스레드 이동
  ✅ Kotlin과 동형 — 다른 언어 경험 활용 가능
  ❌ 약간의 메모리 오버헤드 (context object)
  ❌ 코드 크기 증가 (part 분할)
  ❌ 디버거에서 모양이 다름

ARC와의 상호작용:
  context object 자체가 ARC로 관리
  보존된 변수의 reference count가 올라감
  → 의도하지 않은 retain cycle 가능
  → weak/unowned 신중 사용

언제 의식해야 하는가:
  - 캡처가 큰 경우 (큰 배열, 큰 객체)
  - hot path에서 자주 호출되는 async
  - 매우 깊은 await 체인
  - debug 시 스택 트레이스 해석

언제 무시해도 되는가:
  - 일반 비즈니스 로직 (대부분의 케이스)
  - IO 위주 코드 (네트워크/파일)
  - UI 갱신
```

---

## 📌 핵심 정리

```
상태머신 = context object + part 함수들 + label 기반 분기

3가지 구성 요소
  [1] Context object (heap)
       label + 보존 변수 + caller continuation
  [2] Part 함수들
       suspend 지점마다 분할된 동기 함수
  [3] Executor
       part 함수를 실행할 워커

Kotlin과 동형
  같은 패러다임 (상태머신)
  다른 호스트 (JVM vs LLVM)
  Kotlin: switch(label) + Continuation 클래스
  Swift:  split coroutine + LLVM coroutine ABI

지역 변수 보존
  스택 아닌 *heap의 context object*
  ARC로 관리
  큰 캡처는 메모리 압박

컴파일러 최적화
  suspend 없으면 상태머신 생략
  tail suspend는 wrapper 생략
  같은 actor 내부 hop 제거

디버거에서 보이는 모습
  part 번호, async context 표시
  일반 스택과 다른 모양

다음 챕터 예고
  04 → continuation 객체 (checked/unsafe, withCheckedContinuation)
  05 → 협력적 풀 내부
  06 → async let 병렬
```

---

## 🤔 생각해볼 문제

**Q1.** Swift의 split coroutine ABI와 Kotlin의 switch(label) 상태머신은 *왜* 같은 패러다임으로 수렴했는가? 다른 선택지는 없었는가?

**Q2.** 큰 객체를 캡처한 async 함수가 메모리를 1000배 더 쓰는 시나리오를 만들 수 있는가?

**Q3.** "tail suspend call 최적화"가 있는 wrapper async 함수와 없는 함수를 어떻게 구별하겠는가?

> 💡 **해설**
>
> **Q1.** 다른 선택지: (a) **OS 레벨 스레드 일시정지** — 너무 비싸고, 모든 코드를 thread-safe하게 만들어야. (b) **fiber/green thread** — Go의 goroutine은 stackful coroutine을 쓴다. 각 코루틴이 작은 stack을 가짐 (2KB 시작, grow). 장점: 모든 함수가 *변경 없이* suspend 가능. 단점: 런타임이 복잡하고 stack grow check가 필요. (c) **continuation passing style** — 모든 함수를 continuation 인자 받는 형태로 변환. Scheme/Haskell 스타일. 컴파일러 부담 큼. (d) **CPS + 상태머신** — 둘이 결합한 것이 Kotlin과 Swift의 선택. 이유: **JVM과 LLVM 둘 다 stackless coroutine이 효율적**. JVM은 스레드 stack 1MB가 비싸므로 stackless가 메모리 효율적. LLVM은 ARC/swift runtime과 잘 결합되는 coroutine ABI 제공. 결국 *호스트 플랫폼이 stackful 코루틴을 효율적으로 지원하지 않으면* stackless + 상태머신이 자연스러운 해답. Go는 자체 런타임을 만들었기에 stackful이 가능했다.
>
> **Q2.** 시나리오: 한 async 함수가 의도치 않게 outer 컨텍스트 전체를 캡처:
> ```swift
> class ViewController: UIViewController {
>     var hugeData = Data(count: 10_000_000)  // 10 MB
>     
>     func startTasks() {
>         for _ in 0..<1000 {
>             Task {
>                 try await Task.sleep(for: .seconds(60))
>                 print(self.hugeData.count)   // self 캡처 → 1000 × 10MB = 10 GB retain
>             }
>         }
>     }
> }
> ```
> 1000 Task가 60초 동안 일시정지된 상태로 self를 보존 → 10GB. 실제 필요한 건 `count: Int` 하나인데 self 전체를 캡처. 회피: 필요한 값만 미리 추출: `let count = hugeData.count; Task { ... print(count) }`. 또 `[weak self]` 사용. async 함수 안의 캡처는 *context object에 그대로 보존*되므로 메모리 누수와 비슷한 효과.
>
> **Q3.** 방법 1 — **SIL/LLVM IR 검사**: `swiftc -emit-sil` 출력에서 wrapper에 alloc_box나 context 할당이 보이지 않고 단순 tail call로 컴파일되어 있으면 최적화됨. 방법 2 — **vmsize 비교**: 같은 wrapper 함수에 inline hint를 빼고 빌드한 두 바이너리의 크기 차이. 방법 3 — **할당 프로파일링**: Instruments의 Allocations로 wrapper 호출 시 context object가 할당되는지 확인. 방법 4 — **간접 측정**: 1억 회 호출 시 GC/ARC 압박. 최적화된 wrapper는 자체 context 할당이 없으므로 ARC 트래픽 0. 또 wrapper 함수의 디버거 스택이 한 줄로 표시되는지(최적화) 두 줄로 표시되는지(미최적화)도 단서.

---

<div align="center">

**[⬅️ 이전: await의 의미](./02-await-semantics.md)** | **[🏠 홈으로](../README.md)** | **[다음: continuation ➡️](./04-continuation.md)**

</div>
