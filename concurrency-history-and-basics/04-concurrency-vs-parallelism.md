# 동시성 vs 병렬성 — Swift Concurrency가 우선시하는 것

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 동시성(concurrency)과 병렬성(parallelism)은 무엇이 다른가?
- Swift Concurrency라는 이름이 "병렬성"이 아닌 "동시성"인 이유는?
- `async let`은 정확히 어떤 종류의 동시성/병렬성을 만드는가?
- 단일 코어에서도 동시성이 가능한가? 어떻게?
- "동시성을 늘려도 처리량은 늘지 않는다"는 상황은 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 두 단어가 자주 섞여서 혼란을 만든다

```
"여러 작업을 동시에 실행한다" — 이게 동시성인가 병렬성인가?

Rob Pike의 정의 (Go 디자이너):
  Concurrency is about dealing with lots of things at once.
  Parallelism is about doing lots of things at once.

  동시성 = 여러 일을 *처리하는 구조*
  병렬성 = 여러 일이 *물리적으로 동시 실행*

  단일 코어에서도 동시성은 가능 — 인터리브로
  병렬성은 코어가 여러 개 있어야 가능

차이가 만드는 함의:
  - 동시성은 "구조의 문제" — 코드를 어떻게 조직하느냐
  - 병렬성은 "자원의 문제" — 코어가 몇 개냐
  - 동시성 코드는 자동으로 병렬 실행될 *수 있음* (자원만 있으면)
  - 병렬 실행은 동시성 구조 없이는 어려움
```

### Swift Concurrency가 우선시하는 것

```
Swift Concurrency라는 이름:
  → Parallelism이 아니라 Concurrency

  강조점: "구조와 안전성"
  
  - async/await: 비동기 작업의 *구조*를 만든다
  - actor: 가변 상태의 *격리 구조*
  - structured concurrency: 작업 트리의 *수명 구조*
  - Sendable: 안전한 데이터 *교환 구조*

  병렬성은 "보너스" — 협력적 풀이 자동으로 워커 수만큼 병렬화

  대조:
    OpenMP, GCD concurrent queue: 병렬성 중심
    Swift Concurrency: 동시성 중심, 병렬은 결과
```

---

## 😱 잘못된 이해

### Before: "async를 쓰면 자동으로 병렬 실행된다"

```swift
// ❌ 잘못된 이해
func loadAll() async -> (User, Orders) {
    let u = await fetchUser()      // 1번 대기
    let o = await fetchOrders()    // 2번 대기 (1번이 끝난 후)
    return (u, o)
}
// "async니까 둘이 동시에 실행돼서 빠르다"

// ✅ 실제:
// await는 순차적이다. fetchUser가 끝나야 fetchOrders 시작.
// 총 시간 = fetchUser + fetchOrders
// 병렬 실행이 아니다 — 그저 *비동기 순차*
// 진짜 병렬을 원하면 async let 또는 TaskGroup
```

### Before: "단일 코어에서는 동시성이 불가능하다"

```swift
// ❌ 잘못된 이해
// "코어가 1개면 한 번에 하나만 — 동시성 의미 없음"

// ✅ 실제:
// 동시성은 *구조*이지 *동시 실행*이 아니다.
// 단일 코어에서도 인터리브 가능:
//   Task A 실행 → await → Task B 실행 → await → Task A 재개...
// 사용자 입장에선 "여러 작업이 같이 진행 중"
// IO 대기 시간 동안 다른 작업이 진행 — 처리량 증가
```

### Before: "병렬성이 항상 동시성보다 빠르다"

```swift
// ❌ 잘못된 이해
// "병렬이 답이다. async let을 무조건 많이 써라"

// ✅ 실제:
// 병렬성에는 *비용*이 있다:
//   - Task 생성/관리 오버헤드
//   - 캐시 무효화 (다른 코어가 같은 데이터 만질 때)
//   - Synchronization (병합 비용)
// 작업이 *작거나 의존성이 깊으면* 직렬이 더 빠를 수 있다.
// 병렬은 "독립적이고 충분히 큰 작업"에만 효과적.
```

---

## ✨ 올바른 이해와 패턴

### After: 4가지 조합

```
                  단일 작업           여러 작업
순차 실행         동기 함수           직렬 await 체인
                                       (Concurrency 없음, Parallelism 없음)
동시 실행 가능   N/A                 async let / TaskGroup
                                      (Concurrency + Parallelism 가능)

핵심:
  - "동시 실행 가능 구조"가 동시성
  - 코어가 여러 개면 실제로 병렬 실행
  - 코어가 1개면 인터리브로 진행 (여전히 동시성 이득 있음)
```

### After: Swift에서 동시성을 만드는 4가지 방법

```swift
// [1] 직렬 await — 동시성 없음
let a = await fetchA()  // 5초 대기
let b = await fetchB()  // 5초 대기
// 총 10초

// [2] async let — 두 자식 Task를 *동시*에 시작
async let a = fetchA()
async let b = fetchB()
let (av, bv) = await (a, b)
// 총 ~5초 (둘이 IO 대기 인터리브)

// [3] TaskGroup — 동적 동시 작업
await withTaskGroup(of: Int.self) { group in
    for i in 0..<10 {
        group.addTask { await compute(i) }
    }
    for await result in group { ... }
}

// [4] Task — 부모와 *분리된* 동시 작업
let t = Task { await doWork() }
let result = await t.value
```

### After: 병렬성이 발생하는 정확한 시점

```
async let / TaskGroup으로 *여러 Task를 만든다* = 동시성을 표현
실제 *물리 병렬 실행*은 다음 조건에서 발생:
  [1] 협력적 풀에 워커가 여유 있음 (코어 수만큼)
  [2] 각 Task가 실제 CPU 작업을 하는 동안 (IO 대기 아님)
  [3] Task들이 서로 다른 actor 격리에 있음 (같은 actor면 직렬화됨)

예:
  같은 actor의 메서드 N개를 동시 호출 → 모두 그 actor의 큐에서 직렬
  → 코어 1개만 사용, 병렬성 0
  
  서로 다른 actor의 메서드 또는 nonisolated → 풀 워커 수만큼 병렬
```

---

## 🔬 내부 동작 원리

### 1. await의 정확한 의미

```
await fetchA()
  ↓
[1] 컴파일러가 현재 함수를 상태머신으로 변환
[2] fetchA() 호출 → continuation 등록
[3] 워커 스레드는 자유 (다른 Task 처리 가능)
[4] fetchA가 완료되면 continuation 큐에 등록
[5] 워커가 continuation pop → 다음 줄부터 재개

→ 단일 워커에서도 여러 Task가 인터리브 가능
→ "동시성"의 본질
```

### 2. async let의 변환

```swift
async let a = fetchA()
async let b = fetchB()
let result = await (a, b)

// 컴파일러가 거의 다음과 같이 변환:
let taskA = Task { await fetchA() }   // 자식 Task 생성, 즉시 시작
let taskB = Task { await fetchB() }   // 자식 Task 생성, 즉시 시작
let a = await taskA.value
let b = await taskB.value

// 차이:
//   async let은 *구조적 자식* (부모 스코프 종료 시 자동 cancel)
//   Task { }는 *unstructured*
```

### 3. 병렬 실행의 조건

```
협력적 풀 워커 수 = 4 (예: M1 efficiency cores)

case 1: 4개 async let, 각자 CPU 작업
  → 4 워커가 동시에 가동, 진정한 병렬

case 2: 4개 async let, 모두 IO 대기
  → 워커 1개로도 충분 (모두 suspend 상태로 공존)
  → 동시성 ✅, 병렬성 거의 0

case 3: 4개 async let, 모두 같은 actor의 메서드 호출
  → actor 격리로 인해 순차 실행 (직렬화)
  → 동시성 표현은 했으나 실제론 직렬
```

### 4. 단일 코어에서 동시성이 작동하는 이유

```
가상의 단일 코어 환경:

  [Task A]: fetchUser() 시작 (IO 대기 시작)
              ↓ await로 워커 양보
  [Task B]: fetchOrders() 시작 (IO 대기 시작)
              ↓ await로 워커 양보
  [Task A]: 응답 도착 → 처리 (1ms 작업)
              ↓ 완료
  [Task B]: 응답 도착 → 처리 (1ms 작업)
              ↓ 완료

총 시간 ≈ max(A, B) (IO 대기는 거의 공유됨)
코어는 한 번에 하나만 진행하지만 처리량은 두 배 (대기 시간 활용)
```

### 5. async let 병렬성의 한계

```
async let의 한계:
  [a] 정적 — 컴파일 타임에 개수가 결정됨
       (런타임에 개수가 가변이면 TaskGroup)
  
  [b] 자식이 부모 스코프 종료까지 살아 있음
       (수동 cancel 불필요, 자동)
  
  [c] await 전에 throw 가능 — try async let { }
  
  [d] 부모 함수가 throws면 모든 자식 결과를 모은 후 throw
       (한 자식이 실패해도 다른 자식 cancel 후 종료)
```

---

## 💻 실험으로 확인하기

### 실험 1: 직렬 vs async let 시간 비교

```swift
func slow(_ tag: String, _ ms: Int) async -> String {
    try? await Task.sleep(for: .milliseconds(ms))
    return tag
}

func serial() async -> (String, String, String) {
    let a = await slow("A", 1000)
    let b = await slow("B", 1000)
    let c = await slow("C", 1000)
    return (a, b, c)
}

func parallel() async -> (String, String, String) {
    async let a = slow("A", 1000)
    async let b = slow("B", 1000)
    async let c = slow("C", 1000)
    return await (a, b, c)
}

let s = ContinuousClock().now
let _ = await serial()
print("serial:   \(s.duration(to: ContinuousClock().now))")  // ~3 sec

let p = ContinuousClock().now
let _ = await parallel()
print("parallel: \(p.duration(to: ContinuousClock().now))")  // ~1 sec
```

### 실험 2: 같은 actor에서는 병렬 안 됨

```swift
actor Counter {
    var value = 0
    func slowInc() async {
        try? await Task.sleep(for: .milliseconds(100))
        value += 1
    }
}

let c = Counter()

let s = ContinuousClock().now
async let r1: Void = c.slowInc()
async let r2: Void = c.slowInc()
async let r3: Void = c.slowInc()
_ = await (r1, r2, r3)
print(s.duration(to: ContinuousClock().now))
// 직렬: ~300ms (actor가 한 번에 1개만 처리)
// 다만 sleep은 actor 외부 — sleep 동안은 actor 자유
// 실제는 ~100ms (sleep 부분이 인터리브)
```

### 실험 3: CPU 바운드 작업의 병렬

```swift
func cpu() -> Int {
    var x = 0
    for i in 1...10_000_000 { x += i }
    return x
}

let s = ContinuousClock().now
async let a = Task.detached { cpu() }.value
async let b = Task.detached { cpu() }.value
async let c = Task.detached { cpu() }.value
async let d = Task.detached { cpu() }.value
_ = await (a, b, c, d)
print(s.duration(to: ContinuousClock().now))
// 4코어 시스템에서 ~25% 이상 단축 (4코어 다 활용)
// 단일 코어 가상화 환경에서는 단축 안 됨
```

### 실험 4: 단일 코어에서도 IO 동시성

```swift
// 환경 변수 등으로 풀 크기를 1로 제한 가능 (Swift 6 strict 모드)
// 또는 메인 액터 안에서 실험

@MainActor
func ioConcurrencyOnMain() async {
    async let a = URLSession.shared.data(from: URL(string: "https://example.com/a")!)
    async let b = URLSession.shared.data(from: URL(string: "https://example.com/b")!)
    let _ = try? await (a, b)
}
// 메인 액터 = 단일 스레드 — 그래도 두 요청이 *동시 IO* 진행
// 둘의 합계 시간이 직렬의 약 절반
```

### 실험 5: TaskGroup으로 동적 동시성

```swift
func loadAll(ids: [Int]) async -> [Data] {
    await withTaskGroup(of: Data?.self) { group in
        for id in ids {
            group.addTask {
                try? await URLSession.shared.data(from: URL(string: "https://api/items/\(id)")!).0
            }
        }
        var results: [Data] = []
        for await d in group {
            if let d = d { results.append(d) }
        }
        return results
    }
}
// 100개 ID도 거의 동시 진행 (IO 대기로 인터리브)
```

---

## 📊 측정

### IO 작업의 동시성 효과

```
10개 HTTP 요청 (각 500ms)
직렬 await:    5초
async let × 10: ~600ms
TaskGroup:      ~600ms

→ 동시성 이득: 약 8배 (IO 대기 시간 활용)
```

### CPU 작업의 병렬성 효과

```
4개 CPU 작업 (각 ~500ms)
4코어 머신:
  직렬:   ~2초
  병렬:   ~600ms (Task.detached, 4코어 활용)

단일 코어 머신:
  직렬:   ~2초
  병렬:   ~2초 (병렬성 이득 0, 오히려 오버헤드)
```

### 같은 actor 내 호출

```
같은 actor의 메서드 10개 동시 호출 (각 100ms CPU 작업)
직렬: 1초
async let × 10: 1초 (격리로 직렬화)

→ "동시성을 표현해도 실제로는 직렬"
→ actor를 쪼개거나 nonisolated로 풀어야 병렬
```

### 단일 워커에서 동시 IO

```
워커 1개로 100개 IO 동시 진행
처리 시간: max(개별 IO 시간) + 약간의 dispatcher 오버헤드
메모리: ~100 × Task 객체 ≈ 50KB

→ 워커 수와 동시 IO 수는 무관 (suspend로 양보)
```

---

## 🤔 트레이드오프

```
async let의 장점:
  ✅ 정적이고 안전 — 컴파일러가 cancel/대기 자동
  ✅ 구조적 자식 — 부모 종료 시 자동 정리
  ✅ 코드가 간결 (변수 선언과 동일)
  ❌ 정적 개수만 (가변은 TaskGroup)
  ❌ 같은 함수 스코프 안에서만

TaskGroup의 장점:
  ✅ 동적 개수, 동적 추가
  ✅ 결과를 스트림으로 수집
  ✅ 부분 실패 처리 유연
  ❌ 코드 양이 더 많음
  ❌ 결과 순서가 들어온 순

Task { } (unstructured)의 장점:
  ✅ 함수 스코프를 벗어남 (예: 이벤트 핸들러)
  ✅ 명시적 취소 제어
  ❌ 부모 트리에서 분리됨 → 누수 위험
  ❌ 우선순위 승계 안 됨

언제 무엇을 쓰나:
  - 컴파일 타임에 개수 정해진 병렬 → async let
  - 런타임에 개수 결정 → TaskGroup
  - 함수 스코프 밖에서 살아남아야 → Task { }
  - 부모와 완전히 독립 → Task.detached
```

---

## 📌 핵심 정리

```
동시성과 병렬성은 다르다
  동시성 = 여러 일을 다루는 *구조*
  병렬성 = 여러 일이 *물리적 동시 실행*
  동시성이 있어야 병렬성이 가능

Swift Concurrency는 "동시성" 중심
  구조와 안전성 우선
  병렬 실행은 협력적 풀의 부수효과

동시성을 만드는 4가지
  [1] 직렬 await — 동시성 없음
  [2] async let — 정적 자식 N개
  [3] TaskGroup — 동적 자식
  [4] Task { } — 함수 밖으로 분리

병렬 실행이 발생하는 조건
  - 워커가 여유 있음 (코어 수)
  - CPU 작업이 있음 (IO 대기 아님)
  - actor 격리가 다르거나 nonisolated

단일 코어에서도 동시성은 효과적
  IO 대기 인터리브로 처리량 증가
  병렬은 0이지만 동시성 이득은 유효

async let의 한계
  정적 개수, 같은 스코프, 자식만 생성

다음 챕터 예고
  05 → GCD → async 마이그레이션 지도
```

---

## 🤔 생각해볼 문제

**Q1.** "async let을 두 개 썼는데 직렬 await와 시간이 같다"는 현상의 가능한 원인 세 가지를 들어보라.

**Q2.** 단일 코어에서 100개 HTTP 요청을 동시 진행할 수 있는 이유를 동시성 vs 병렬성 관점에서 설명하라.

**Q3.** Swift Concurrency의 이름이 "Parallelism"이 아닌 "Concurrency"인 이유에 대해 디자이너의 의도는 무엇이었을지 추론하라.

> 💡 **해설**
>
> **Q1.** 세 가지 가능성: (1) **같은 actor 격리** — 두 함수가 같은 actor에 있으면 그 actor의 직렬 큐를 거치며 결국 순차 실행된다. (2) **공유 자원 경쟁** — 두 함수가 같은 데이터베이스 락이나 같은 파일을 만지면 OS 차원에서 직렬화될 수 있다. (3) **첫 번째 함수가 모든 CPU/IO를 점유** — 한쪽이 단일 코어를 다 쓰는 CPU 작업이면 다른 쪽은 워커 부재로 대기. 또는 (4) **컴파일러 최적화 한계** — 매우 가벼운 작업은 Task 생성 오버헤드가 작업 자체보다 크면 동시화 이득이 사라진다. 진단: Instruments의 Swift Concurrency 템플릿에서 두 Task의 실행 구간이 겹치는지 확인.
>
> **Q2.** 100개 HTTP 요청 각각은 대부분의 시간을 *네트워크 대기*로 보낸다 (예: 500ms RTT). 코어가 1개여도 *동시에 메모리에 100개의 일시정지된 Task*가 존재할 수 있다. 각 Task는 요청 전송이라는 짧은 CPU 작업(수십 마이크로초) 후 응답을 await하며 코어를 양보한다. 코어는 그 사이 다른 Task의 짧은 CPU 작업을 처리한다. 응답이 도착하면 그 Task가 다시 큐에 들어와 응답 파싱(역시 짧음)을 한다. 즉 100개 요청의 합 시간은 *직렬로 보낼 때*는 100 × 500ms = 50초지만, 동시 진행하면 ~500ms + α (네트워크가 진정 병목일 때). 코어 1개는 잠시도 idle하지 않고 짧은 CPU 일들을 인터리브한다. *병렬성*은 0이지만 *동시성*이 50배 처리량을 만든다.
>
> **Q3.** "Parallelism"이라 이름 붙였다면 사용자는 "이걸 쓰면 빨라진다"고 오해했을 것이다. CPU 바운드 작업은 코어 수 한계가 있고 IO는 병렬과 무관하다. Apple은 정확한 의미를 전달하고 싶었을 것이다 — *구조와 안전성*. async/await는 비동기 흐름의 구조, actor는 격리 구조, structured concurrency는 수명 구조다. 병렬성은 협력적 풀이 자동으로 워커 수만큼 제공하는 "결과"이지 사용자가 표현해야 할 것이 아니다. 또 "Concurrency"는 Rob Pike의 정의처럼 *구조*를 강조한다 — Swift 팀은 Go의 영향을 받았고, 같은 철학을 공유한다 (단 actor vs 채널이라는 다른 메커니즘으로). 결국 이름은 "병렬을 약속하지 않는다, 안전한 구조를 약속한다"는 메시지다.

---

<div align="center">

**[⬅️ 이전: 스레드 vs Task](./03-thread-vs-task.md)** | **[🏠 홈으로](../README.md)** | **[다음: 마이그레이션 관점 ➡️](./05-migration-overview.md)**

</div>
