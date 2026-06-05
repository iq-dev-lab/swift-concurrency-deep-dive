# TaskGroup — 동적 병렬 작업, 결과 수집, 부분 실패

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `withTaskGroup`은 정확히 어떤 객체를 만드는가?
- `async let`과의 차이는?
- `for await result in group`은 어떤 순서로 결과를 받는가?
- 한 자식이 throw하면 다른 자식은 어떻게 되는가? (`withThrowingTaskGroup`)
- `group.cancelAll()`은 언제 필요한가?

---

## 🔍 왜 이게 존재하는가

### 문제: 런타임에 결정되는 동적 N개 병렬 작업

```swift
// async let의 한계
async let a = fetch(1)
async let b = fetch(2)
async let c = fetch(3)
// → 정적 3개만, ids 배열을 받아 처리할 수 없음

// 필요: 동적 N개
func loadAll(ids: [Int]) async -> [Data] {
    // ids 개수만큼 동시 fetch
    // 결과를 들어오는 순서대로 처리
    // 일부 실패해도 다른 것은 진행
}

// 해답: TaskGroup
func loadAll(ids: [Int]) async -> [Data] {
    await withTaskGroup(of: Data.self) { group in
        for id in ids {
            group.addTask { await fetch(id) }
        }
        var results: [Data] = []
        for await result in group {
            results.append(result)
        }
        return results
    }
}
```

### TaskGroup이 약속하는 것

```
withTaskGroup:
  - 동적 개수의 자식 Task를 생성/관리
  - 결과를 들어오는 순서대로 스트림으로 수집
  - 모든 자식이 *구조적* (그룹 스코프 내에서 cleanup)
  - 부분 실패/취소 처리 유연

종류:
  withTaskGroup           — throws 안 함
  withThrowingTaskGroup   — throws 가능 (자식 throw 시 형제 cancel)
  withDiscardingTaskGroup — 결과 안 모음 (fire and run)
  withThrowingDiscardingTaskGroup
```

---

## 😱 잘못된 이해

### Before: "group 안에서 만든 Task는 들어온 순서대로 결과가 나온다"

```swift
// ❌ 잘못된 이해
for await r in group {
    // "addTask 순서대로 r"
}

// ✅ 실제:
// for await r in group은 *완료된 순서*대로 결과를 받음.
// 빠른 것부터 도착.
// 순서를 보존하려면 인덱스를 같이 반환:
//   group.addTask { (i, await fetch(i)) }
//   결과를 모은 후 인덱스로 정렬
```

### Before: "group 안에서 throw하면 다른 작업도 즉시 멈춘다"

```swift
// ❌ 잘못된 이해
try await withThrowingTaskGroup(of: Int.self) { group in
    group.addTask { throw E.boom }   // 즉시 throw
    group.addTask { try await slow() }   // "즉시 cancel"
}

// ✅ 실제:
// 형제 Task가 cancel되긴 하지만 *suspend point에서 인지*.
// 진짜 즉시 멈추는 게 아니라 *다음 await에서* CancellationError.
// 그 사이 CPU 작업은 계속 진행 가능.
//
// withThrowingTaskGroup 동작:
//   자식 1이 throw → group 자체가 throw 표시
//   나머지 자식들에 cancel 신호
//   for await ... in group이 throw 받음
```

### Before: "group.cancelAll()은 필요 없다 — 자동 처리됨"

```swift
// ❌ 잘못된 이해
try await withTaskGroup { group in
    group.addTask { ... }
    group.addTask { ... }
    return someResult   // "남은 자식들도 자동 cancel"
}

// ✅ 실제 (부분 맞음):
// group 본문이 정상 종료되면 모든 자식의 완료를 *대기*.
// 명시적 cancel하지 않으면 시간이 오래 걸릴 수 있음.
// 조기 종료를 원하면 group.cancelAll() 명시.
// 단 throw 시는 자동 cancel.
```

---

## ✨ 올바른 이해와 패턴

### After: 4가지 group 타입

```swift
// 1) 기본 — 결과 모으기, throws 안 함
await withTaskGroup(of: Int.self) { group in
    group.addTask { 1 }
    group.addTask { 2 }
    for await r in group { ... }
}

// 2) throws 가능
try await withThrowingTaskGroup(of: Int.self) { group in
    group.addTask { try await mayFail() }
    for try await r in group { ... }
}

// 3) 결과 안 모음 (성능)
await withDiscardingTaskGroup { group in
    for id in ids {
        group.addTask { await sideEffect(id) }
    }
    // 자동으로 모든 자식 완료 대기
}

// 4) discarding + throws
try await withThrowingDiscardingTaskGroup { group in
    for id in ids {
        group.addTask { try await sideEffectMayFail(id) }
    }
}
```

### After: 핵심 패턴 5가지

```swift
// [패턴 1] 결과 수집 — 순서 무관
func loadAll(ids: [Int]) async -> [Data] {
    await withTaskGroup(of: Data.self) { group in
        for id in ids { group.addTask { await fetch(id) } }
        var results: [Data] = []
        for await r in group { results.append(r) }
        return results
    }
}

// [패턴 2] 결과 + 순서 보존
func loadAllOrdered(ids: [Int]) async -> [(Int, Data)] {
    await withTaskGroup(of: (Int, Data).self) { group in
        for (idx, id) in ids.enumerated() {
            group.addTask { (idx, await fetch(id)) }
        }
        var results: [(Int, Data)] = []
        for await r in group { results.append(r) }
        return results.sorted { $0.0 < $1.0 }
    }
}

// [패턴 3] 첫 번째 결과만 (race)
func firstResponse(ids: [Int]) async -> Data? {
    await withTaskGroup(of: Data.self) { group in
        for id in ids { group.addTask { await fetch(id) } }
        let first = await group.next()
        group.cancelAll()   // 나머지 cancel
        return first
    }
}

// [패턴 4] 일부 실패 허용
func tolerant(ids: [Int]) async -> [Data] {
    await withTaskGroup(of: Result<Data, Error>.self) { group in
        for id in ids {
            group.addTask {
                do { return .success(try await mayFail(id)) }
                catch { return .failure(error) }
            }
        }
        var ok: [Data] = []
        for await r in group {
            if case .success(let d) = r { ok.append(d) }
        }
        return ok
    }
}

// [패턴 5] 동시 진행 + 점진 합산
func sum(ids: [Int]) async -> Int {
    await withTaskGroup(of: Int.self) { group in
        for id in ids { group.addTask { await fetch(id) } }
        var total = 0
        for await v in group { total += v }
        return total
    }
}
```

### After: TaskGroup vs async let 선택

```
TaskGroup이 더 좋은 경우:
  - 동적 개수 (런타임에 결정)
  - 6개 이상 (async let 6개는 가독성 떨어짐)
  - 결과를 들어오는 순서대로 처리
  - 일부 실패 처리가 다양
  - 중간 cancelAll 필요

async let이 더 좋은 경우:
  - 정적 2~5개 작업
  - 결과가 명확하게 변수에 매핑
  - 코드 간결성
```

---

## 🔬 내부 동작 원리

### 1. TaskGroup 객체의 구조

```
ThrowingTaskGroup<Success, Failure>:
  ┌──────────────────────────┐
  │  자식 Task 목록            │
  │  [child1, child2, ...]    │
  ├──────────────────────────┤
  │  완료된 결과 큐            │
  │  [result1, result2, ...]  │
  ├──────────────────────────┤
  │  대기 중인 next() 컨티뉴   │
  ├──────────────────────────┤
  │  cancelled flag           │
  ├──────────────────────────┤
  │  throw된 에러 (있다면)     │
  └──────────────────────────┘

addTask:
  자식 Task 생성 → 그룹에 등록 → 시작
  
next():
  완료 큐에서 pop (없으면 suspend)
  
for await ... in:
  내부적으로 next() 반복 호출
```

### 2. addTask와 next의 동작

```swift
group.addTask { computation() }
```

```
[1] 새 자식 Task 생성 (그룹의 컨텍스트 상속)
[2] 그룹의 자식 목록에 추가
[3] Task 즉시 시작
[4] Task 완료 시 결과를 그룹의 완료 큐에 넣음
[5] 대기 중인 next() continuation 있으면 resume
```

```swift
for await r in group { ... }
```

```
[1] group.next() 호출
[2] 완료 큐가 비어 있으면:
    - 모든 자식이 완료되었나 검사
    - 모두 완료면 next()는 nil 반환 (for 종료)
    - 아니면 continuation 등록 후 suspend
[3] 완료 큐에 결과 있으면 즉시 반환
```

### 3. throw 시 동작

```swift
try await withThrowingTaskGroup(of: Int.self) { group in
    group.addTask { throw E.boom }
    group.addTask { try await slow() }
    
    for try await r in group {  // 첫 자식의 throw가 여기로
        ...
    }
}
```

```
자식 1 throw 발생:
  [1] 결과 큐에 .failure(E.boom)
  [2] for try await의 다음 iteration에서 throw
  [3] for try await가 종료 (catch로 이동)
  
withThrowingTaskGroup 본문 throw로 나가면:
  [4] 그룹의 모든 *진행 중* 자식에 cancel 신호
  [5] 자식들이 cleanup 후 종료
  [6] 모든 자식 정리되면 그룹 종료
```

### 4. cancelAll의 의미

```swift
group.cancelAll()
```

```
- 그룹의 모든 진행 중인 자식에 cancel 신호
- 새로 addTask로 추가한 작업도 즉시 cancel 상태로 시작
- 그룹 자체는 살아있음 — 자식 완료까지 대기

언제 사용:
  - 첫 결과만 필요한 경우
  - 조건 만족 시 조기 종료
  - 외부 신호에 따른 중단
```

### 5. 부모 Task의 cancel과 그룹

```
부모 Task cancel:
  → 그룹의 cancelled flag = true
  → 그룹의 모든 자식에 cancel 전파
  → 새 addTask 호출 시에도 cancel 상태
  → for await가 normal flow로 종료 (또는 throw)
```

---

## 💻 실험으로 확인하기

### 실험 1: 결과가 들어오는 순서

```swift
func slow(_ id: Int, _ ms: Int) async -> Int {
    try? await Task.sleep(for: .milliseconds(ms))
    return id
}

await withTaskGroup(of: Int.self) { group in
    group.addTask { await slow(1, 300) }
    group.addTask { await slow(2, 100) }
    group.addTask { await slow(3, 200) }
    
    for await r in group {
        print("got \(r)")
    }
}
// 출력 (들어오는 순서):
// got 2  (100ms)
// got 3  (200ms)
// got 1  (300ms)
```

### 실험 2: throwing group의 형제 cancel

```swift
enum E: Error { case boom }

func work(_ id: Int) async throws -> Int {
    if id == 2 { 
        try await Task.sleep(for: .milliseconds(50))
        throw E.boom 
    }
    do {
        try await Task.sleep(for: .seconds(5))
        return id
    } catch {
        print("\(id) cancelled")
        throw error
    }
}

do {
    try await withThrowingTaskGroup(of: Int.self) { group in
        for i in 1...4 { group.addTask { try await work(i) } }
        for try await _ in group { }
    }
} catch {
    print("caught \(error)")
}
// 출력:
// 1 cancelled, 3 cancelled, 4 cancelled
// caught boom
```

### 실험 3: cancelAll로 조기 종료

```swift
func race() async -> Int? {
    await withTaskGroup(of: Int.self) { group in
        for i in 1...10 {
            group.addTask {
                try? await Task.sleep(for: .milliseconds(100 * UInt(i)))
                return i
            }
        }
        let first = await group.next()
        group.cancelAll()
        return first
    }
}

let r = await race()
print("winner \(r ?? -1)")  // 1 (100ms로 가장 빠름)
// 나머지 2~10은 cancel
```

### 실험 4: 일부 실패 허용

```swift
func mayFail(_ i: Int) async throws -> Int {
    if i % 3 == 0 { throw E.boom }
    return i
}

let okResults = await withTaskGroup(of: Result<Int, Error>.self) { group in
    for i in 1...10 {
        group.addTask {
            do { return .success(try await mayFail(i)) }
            catch { return .failure(error) }
        }
    }
    var ok: [Int] = []
    for await r in group {
        if case .success(let v) = r { ok.append(v) }
    }
    return ok
}
print(okResults.sorted())  // [1, 2, 4, 5, 7, 8, 10]
```

### 실험 5: 동적 addTask

```swift
func crawl(start: URL) async {
    await withTaskGroup(of: [URL].self) { group in
        group.addTask { await fetchLinks(start) }
        
        var visited: Set<URL> = [start]
        
        for await links in group {
            for link in links {
                if visited.insert(link).inserted {
                    group.addTask { await fetchLinks(link) }
                }
            }
            if visited.count >= 100 {
                group.cancelAll()
                break
            }
        }
    }
}
// 동적으로 addTask 가능 — graph traversal 등에 유용
```

---

## 📊 측정

### TaskGroup 오버헤드

```
1000개 작업 처리:
  TaskGroup: 추가 비용 ~수 ms (그룹 객체 + 자식 관리)
  loop + 개별 Task: 비슷 (Task 자체 비용)

→ TaskGroup이 더 비싸지 않음
→ 구조적 보장이 추가
```

### addTask 비용

```
addTask 단일 호출: ~수 μs
1만 addTask 호출 ~수십 ms

→ Task 생성 비용과 비슷
→ hot loop에서 만 단위 addTask 가능
```

### next() 비용

```
완료 큐에 결과 있을 시: ~수십 ns
대기 시: continuation + 워커 디스패치 ~100 ns
```

### Discarding group

```
withDiscardingTaskGroup:
  결과 안 모음 → 메모리 절약
  IO sink 같은 패턴에 적합
  1만 작업: heap 사용량 50% 감소
```

---

## 🤔 트레이드오프

```
TaskGroup의 이점:
  ✅ 동적 N개 작업
  ✅ 결과 스트림 (들어오는 순서)
  ✅ 부분 실패 처리 유연
  ✅ cancelAll로 조기 종료
  ✅ 구조적 — 그룹 종료 시 자동 정리

단점:
  ❌ 코드 양 (async let보다 많음)
  ❌ 결과 순서 보존하려면 인덱스 묶음

언제 TaskGroup
  - ids: [Int] 같은 동적 입력
  - race 패턴 (첫 결과만)
  - 점진 fold/reduce
  - 부분 실패 허용

언제 async let
  - 정적 N개 (≤ 5)
  - 결과가 명확한 변수에 매핑

언제 Task (unstructured)
  - 함수 스코프를 벗어남
  - 이벤트 핸들러

discarding의 가치:
  - 사이드 이펙트만, 결과 안 씀
  - 메모리 절약 (결과 큐 없음)
  - 명확한 의도 표현
```

---

## 📌 핵심 정리

```
TaskGroup = 동적 자식 Task 관리

4가지 종류
  withTaskGroup            — 결과 수집, throws X
  withThrowingTaskGroup    — 결과 + throws
  withDiscardingTaskGroup  — 결과 무시
  withThrowingDiscarding...

핵심 API
  group.addTask { ... }    — 자식 추가, 즉시 시작
  group.next()             — 다음 완료 결과
  for await r in group     — 들어오는 순서 iteration
  group.cancelAll()        — 모든 자식 cancel

순서
  들어오는 순서 ≠ addTask 순서
  순서 보존 원하면 인덱스 묶음

throwing group
  자식 throw → 그룹이 throw 표시
  for try await에서 catch 가능
  다른 자식 자동 cancel

cancelAll
  진행 중인 자식 cancel
  새 addTask도 cancel 상태로 시작
  그룹 자체는 살아있음

선택 가이드
  동적 N개 → TaskGroup
  정적 ≤5개 → async let
  스코프 밖 → Task { }
  결과 무시 → discarding group

다음 챕터 예고
  04 → 취소 (cooperative cancellation)
  05 → 취소 전파
  06 → 우선순위와 QoS
```

---

## 🤔 생각해볼 문제

**Q1.** `for try await r in group` 안에서 throw가 발생하면 *남은 자식 Task들*은 정확히 어떻게 되는가? for 루프 다음 코드가 실행되는가?

**Q2.** `group.cancelAll()`을 호출한 후에도 자식 Task의 결과가 *이미 완료 큐에 있다*면 그 결과를 가져올 수 있는가?

**Q3.** TaskGroup 안에서 1만 개 작업을 addTask했는데 동시에 진행되는 작업이 8개뿐인 이유는?

> 💡 **해설**
>
> **Q1.** `for try await r in group`에서 throw가 발생하면 (자식 한 명이 throw): (1) 그 throw가 for 루프를 종료시킨다. (2) 그 시점에서 `withThrowingTaskGroup` 본문의 다음 줄로 throw가 전파. (3) 본문 throw로 빠져나가면 *남은 자식들에 cancel 신호*. (4) 그룹은 모든 자식이 cleanup될 때까지 대기 (자동). (5) 모두 정리되면 withThrowingTaskGroup의 throw가 호출자에게 도달. *for 루프 다음 코드는 실행 안 됨* — for try await의 throw가 본문을 빠져나가기 때문. 만약 일부 결과를 보존하고 싶다면 do/catch로 for 루프를 감싸야:
> ```swift
> do {
>     for try await r in group { results.append(r) }
> } catch {
>     // 일부 결과는 results에 있음, throw 처리
> }
> ```
>
> **Q2.** *예 — 가능*. `cancelAll()`은 *진행 중인 작업*에 cancel 신호를 보낼 뿐, *이미 완료된 결과*를 지우지 않는다. 완료 큐에 있는 결과는 그대로. `group.next()` 또는 `for await`로 계속 꺼낼 수 있다. 다만 *cancel된 자식의 결과*가 어떻게 표현되는지는 그 자식이 cancel을 어떻게 처리했는지에 달림: (a) `try Task.checkCancellation()`이 throw하면 throwing group에서 .failure로. (b) 자식이 cancel을 무시하고 정상 완료하면 정상 결과. (c) 자식이 cancel 받고 자체 cleanup 후 부분 결과 반환할 수도 있음. 따라서 *cancelAll 후의 결과 의미*는 자식의 cancel 처리 방식에 따라 다르다. 예측 가능하게 하려면 자식 코드에 명시적 cancel 검사가 필요.
>
> **Q3.** 1만 개 addTask가 모두 *즉시 시작*되지만 *실제 동시 실행*은 협력적 풀의 워커 수에 제한된다. 워커가 8개라면 동시 진행은 최대 8개. 나머지 9992개는 대기 큐에 있거나 (suspend된 채) 자기 차례를 기다린다. 단 *IO를 대기하는 작업*은 워커를 점유하지 않으므로 IO 위주면 실제 *동시 진행 중*인 작업이 1만 모두일 수 있다. 즉 *동시성*과 *병렬성*의 구분(Ch1-04). CPU 작업 1만 개라면 한 번에 8개씩 처리. IO 작업 1만 개라면 거의 동시 진행. addTask는 *시작 등록*이고 실제 *코어 점유*는 풀이 분배한다. TaskGroup의 가치는 *작업 수를 신경 안 써도 됨* — 풀이 자동으로 조절. 사용자가 GCD에서 손으로 했던 `DispatchSemaphore`로 동시 제한할 필요가 없다.

---

<div align="center">

**[⬅️ 이전: Task](./02-task.md)** | **[🏠 홈으로](../README.md)** | **[다음: 취소 ➡️](./04-cancellation.md)**

</div>
