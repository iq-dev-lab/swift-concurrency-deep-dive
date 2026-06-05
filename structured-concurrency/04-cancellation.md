# 취소 — 협력적 cancellation, isCancelled, checkCancellation

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 협력적 취소(cooperative cancellation)는 무엇이고 강제 취소(preemptive)와 어떻게 다른가?
- `Task.isCancelled`와 `try Task.checkCancellation()`의 차이는?
- 취소 신호는 어디서 어떻게 전달되는가?
- 취소된 Task가 *정상 완료*할 수 있는가?
- `CancellationError`는 정확히 언제 던져지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 시작한 작업을 안전하게 중단하기

```swift
// 시나리오 1: 화면 dismiss 시 진행 중인 fetch 중단
class VC: UIViewController {
    var task: Task<Data, Error>?
    
    func loadData() {
        task = Task { try await downloadLargeFile() }
    }
    
    override func viewWillDisappear(_ animated: Bool) {
        task?.cancel()   // 안전하게 중단
    }
}

// 시나리오 2: 사용자가 새로 검색하면 이전 검색 취소
var searchTask: Task<[Result], Never>?

func search(_ query: String) {
    searchTask?.cancel()
    searchTask = Task { await performSearch(query) }
}

// 시나리오 3: 타임아웃
func withTimeout<T>(_ ms: Int, op: @escaping () async -> T) async -> T? {
    await withTaskGroup(of: T?.self) { group in
        group.addTask { await op() }
        group.addTask {
            try? await Task.sleep(for: .milliseconds(ms))
            return nil
        }
        let r = await group.next()!
        group.cancelAll()
        return r
    }
}
```

### 협력적 vs 강제 cancellation

```
강제 cancellation (Thread.kill, pthread_cancel):
  - OS가 강제로 스레드 종료
  - 진행 중인 작업의 cleanup 보장 X (락 점유 상태로 죽을 수 있음)
  - 메모리 누수, 데이터 손상 가능

협력적 cancellation (Swift Concurrency, Kotlin):
  - cancel 신호만 전달
  - 자식이 *원할 때* 종료 (suspend point 또는 명시적 검사)
  - cleanup(defer, deinit)이 정상 실행됨
  - 안전하지만 *자식이 검사 안 하면 멈추지 않음*
```

---

## 😱 잘못된 이해

### Before: "Task.cancel() 하면 즉시 멈춘다"

```swift
// ❌ 잘못된 이해
let t = Task {
    for i in 0..<1_000_000_000 {
        cpuWork()
    }
}
t.cancel()   // "즉시 멈춤"

// ✅ 실제:
// cancel은 *신호*만 보낸다. Task는 *스스로 검사*해야 멈춘다.
// for 루프에 검사가 없으면 cancel 무시하고 10억 번 진행.
// → 명시적으로 try Task.checkCancellation() 또는 Task.isCancelled 검사 필요.
```

### Before: "취소된 Task는 throw한다"

```swift
// ❌ 잘못된 이해
let t = Task { await work() }
t.cancel()
await t.value   // "throws CancellationError"

// ✅ 실제:
// Task<T, Never>는 throw하지 않는다.
// 자식이 cancel을 받아 *정상 종료*할 수 있고
// 그러면 정상 결과 반환됨.
// CancellationError가 던져지는 건:
//   1) try Task.checkCancellation() 호출 시
//   2) Task.sleep 등이 throw하는 경우
```

### Before: "isCancelled는 한 번만 true가 된다"

```swift
// ❌ 잘못된 이해
// "isCancelled가 true 됐으면 즉시 종료, 다시 false 안 됨"

// ✅ 실제:
// 일단 cancel되면 그 Task와 자식 트리는 영원히 isCancelled = true.
// Task 자체를 *다시 시작할 수 없음*.
// 새 Task를 만들어야 함.
// isCancelled는 polling — for loop 안에서 자주 검사하는 패턴.
```

---

## ✨ 올바른 이해와 패턴

### After: 취소 메커니즘의 3가지 핵심

```
[1] cancel 신호
   Task.cancel() → Job의 cancelled flag = true
   부모 cancel → 모든 자식 cancel (구조적 자식만 자동)

[2] 검사 방법
   Task.isCancelled       — 폴링 (throw 안 함, Bool)
   try Task.checkCancellation()  — 검사 후 throw

[3] 자동 throw 지점
   try await Task.sleep(...) — cancel 시 throw
   try await someAsyncFn()    — 함수 내부 검사에 의존
   withTaskCancellationHandler — onCancel 즉시 호출
```

### After: 협력적 cancellation 패턴

```swift
// [패턴 1] 폴링 (CPU 작업)
func heavyWork() async throws -> Int {
    var x = 0
    for i in 1...1_000_000_000 {
        if i % 1000 == 0 {
            try Task.checkCancellation()
        }
        x += i
    }
    return x
}

// [패턴 2] 검사 + 자동 throw
func search(_ q: String) async throws -> [Result] {
    var page = 1
    var results: [Result] = []
    while !Task.isCancelled {
        let r = try await fetchPage(q, page)
        results.append(contentsOf: r)
        page += 1
        if r.count < 10 { break }
    }
    return results
}

// [패턴 3] 외부 시스템 cancel (URLSession 등)
func download() async throws -> Data {
    let dataTask = URLSession.shared.dataTask(with: url) { _, _, _ in }
    return try await withTaskCancellationHandler(
        operation: {
            dataTask.resume()
            return try await withCheckedThrowingContinuation { cont in
                // ... continuation 등록
            }
        },
        onCancel: {
            dataTask.cancel()   // 외부 시스템에 cancel 신호
        }
    )
}

// [패턴 4] 부분 결과 보존
func searchPartial(_ q: String) async -> [Result] {
    var results: [Result] = []
    do {
        for try await page in pages(q) {
            try Task.checkCancellation()
            results.append(contentsOf: page)
        }
    } catch is CancellationError {
        // cancel 받았음 — 지금까지의 결과 반환
    } catch {
        // 다른 에러는 다시 throw 또는 처리
    }
    return results
}
```

### After: isCancelled vs checkCancellation 선택

```
isCancelled (Bool):
  ✅ throw 안 함 — flow 제어 자유
  ✅ "지금까지의 결과를 반환"이 가능
  ✅ catch 코드 없이 사용
  ❌ 코드 안에 명시적 분기 필요

checkCancellation (throw):
  ✅ 코드가 간결 (한 줄로 종료)
  ✅ catch 구조와 자연스럽게 결합
  ❌ 진행 중 cleanup 어려움 (try만으로)

언제 무엇을:
  - 짧은 작업: checkCancellation (간결)
  - 긴 작업 + 부분 결과 보존: isCancelled (분기 처리)
  - 외부 시스템: withTaskCancellationHandler (즉시)
```

---

## 🔬 내부 동작 원리

### 1. cancellation flag

```
모든 Job 객체에:
  atomic Bool cancelled = false

Task.cancel():
  cancelled = true (atomic store)
  자식 Job들에 재귀 전파 (구조적 자식만)
  withTaskCancellationHandler 등록된 onCancel 즉시 호출

검사:
  Task.isCancelled = atomic load
  try Task.checkCancellation() = isCancelled가 true면 throw
```

### 2. Task.sleep의 cancel 처리

```swift
try await Task.sleep(for: .seconds(10))
```

```
내부 동작:
  [1] 타이머 epoch에 등록 (10초 후 resume)
  [2] withTaskCancellationHandler로 cancel 핸들러 설정
  [3] cancel 신호 들어오면:
      - 타이머 등록 해제
      - throw CancellationError() 즉시 발생
  [4] 10초 경과 시 정상 return
```

### 3. await fn() 자체는 cancel을 검사하지 않는다

```
일반 async 함수:
  func myAsync() async -> Int { ... }
  
  await myAsync()는 *자동 cancel 검사 안 함*.
  myAsync 내부에 명시적 검사가 있어야 cancel 인지.
  
  예외:
    try await Task.sleep — 검사하고 throw
    try await Task.yield — suspend point (검사 가능)
    withCheckedContinuation — 검사 안 함 (사용자 책임)
```

### 4. CancellationError가 throw되는 4가지 경로

```
[1] try Task.checkCancellation()
    - 명시적 검사 후 throw

[2] try await Task.sleep / Task.yield
    - 시스템 함수가 cancel 시 throw

[3] withThrowingTaskGroup의 자식이 throw
    - 형제 자식 cancel 시 CancellationError 가능

[4] withCheckedThrowingContinuation 안에서 사용자가 throw
    - 명시적으로 cont.resume(throwing: CancellationError())
```

### 5. 자식 트리로의 cancel 전파

```
parent Task cancel:
  ↓
[1] parent.cancelled = true
[2] 구조적 자식 (async let, TaskGroup) 모두에 cancel 신호
[3] 자식의 자식 (손주) 까지 재귀 전파
[4] withTaskCancellationHandler 핸들러 모두 즉시 호출

단:
  unstructured Task ({ }, .detached) 안의 작업은 *자동 전파 안 됨*
  명시적으로 Task.cancel() 필요
```

---

## 💻 실험으로 확인하기

### 실험 1: cancel 무시하는 Task

```swift
let t = Task {
    for i in 1...1_000_000_000 {
        // 검사 없음
        _ = i * 2
    }
    print("normal end")
}

try? await Task.sleep(for: .milliseconds(100))
t.cancel()
await t.value
// 출력: "normal end" (cancel 후에도 10억 번 끝까지 진행)
```

### 실험 2: checkCancellation으로 정상 cancel

```swift
let t = Task {
    do {
        for i in 1...1_000_000_000 {
            if i % 10000 == 0 {
                try Task.checkCancellation()
            }
            _ = i * 2
        }
        print("normal end")
    } catch {
        print("cancelled at iteration")
    }
}

try? await Task.sleep(for: .milliseconds(100))
t.cancel()
await t.value
// 출력: "cancelled at iteration"
```

### 실험 3: Task.sleep의 cancel

```swift
let t = Task {
    do {
        try await Task.sleep(for: .seconds(5))
        print("sleep done")
    } catch {
        print("sleep cancelled: \(error)")
    }
}

try? await Task.sleep(for: .milliseconds(100))
t.cancel()
await t.value
// 출력: "sleep cancelled: CancellationError"
```

### 실험 4: 부분 결과 보존 패턴

```swift
func search(_ q: String) async -> [Int] {
    var results: [Int] = []
    for i in 1...100 {
        if Task.isCancelled { break }
        try? await Task.sleep(for: .milliseconds(100))
        results.append(i)
    }
    return results
}

let t = Task { await search("foo") }
try? await Task.sleep(for: .milliseconds(450))
t.cancel()
let r = await t.value
print("got \(r.count) before cancel")
// 출력: "got 4 before cancel" — 부분 결과 보존
```

### 실험 5: 구조적 자식 자동 cancel

```swift
func parent() async {
    async let a = work("A")
    async let b = work("B")
    _ = await (a, b)
}

func work(_ name: String) async -> String {
    do {
        try await Task.sleep(for: .seconds(5))
        return "\(name) done"
    } catch {
        return "\(name) cancelled"
    }
}

let t = Task { await parent() }
try? await Task.sleep(for: .milliseconds(100))
t.cancel()
// 출력: "A cancelled", "B cancelled"
```

---

## 📊 측정

### cancel 신호 전파 시간

```
parent.cancel() → 자식 인지까지:
  withTaskCancellationHandler 등록 시: 즉시 (< 1 μs)
  다음 suspend point에서: ~수~수십 ms
  명시적 checkCancellation 빈번 시: 거의 즉시
```

### isCancelled 검사 비용

```
atomic load 1회: ~수 ns
1만 회 검사: ~수십 μs
hot loop에 자주 넣어도 측정 불가 수준
```

### Task.sleep vs Thread.sleep cancel 응답성

```
Task.sleep:
  cancel 신호 → 즉시 throw (~수 μs)

Thread.sleep:
  cancel 무시 (스레드가 sleep 끝까지 대기)
  
→ 적어도 cancel 응답성에서 Task.sleep이 우월
```

---

## 🤔 트레이드오프

```
협력적 cancellation의 이점:
  ✅ 안전 — cleanup 보장 (defer 정상 실행)
  ✅ 자식의 *원하는 시점*에 종료
  ✅ 부분 결과 보존 가능
  ❌ 자식이 검사 안 하면 멈추지 않음
  ❌ "cancel 후 얼마 만에 멈추는가" 보장 어려움

강제 cancellation의 비교:
  pthread_cancel, Thread.kill
  - 즉시 종료 (응답성 우월)
  - cleanup 안 됨 → 락 점유, 메모리 손상 가능
  - 거의 모든 modern 언어가 채택 안 함

cancel 검사 빈도:
  너무 적음: 응답성 저하
  너무 많음: hot path 성능 (대부분 무시 수준)
  권장: suspend point 사이에 1~2회 또는 hot loop의 N번마다

언제 cancel을 무시하는 게 정당한가:
  매우 짧은 작업 (수 ms 이내)
  cleanup이 *반드시 끝나야* 하는 작업
  → 그러나 명시적으로 그런 구간임을 표시 (defer + cleanup 보장)
```

---

## 📌 핵심 정리

```
협력적 cancellation
  cancel은 *신호*만 — 자식이 검사해야 멈춤
  강제 종료 없음 → cleanup 보장
  자식이 *원하는 시점*에 종료

cancel 신호 발신
  Task.cancel()
  부모 cancel (구조적 자식만 자동)
  withTaskCancellationHandler 등록된 onCancel 즉시 호출

cancel 신호 수신 (검사)
  Task.isCancelled — Bool 폴링
  try Task.checkCancellation() — throw
  try await Task.sleep — 자동 throw

자동 cancel 전파
  async let, TaskGroup — 자동
  Task { } — 자동 아님 (명시적 cancel 필요)
  Task.detached — 부모 신호 안 받음

CancellationError throw 4가지 경로
  명시적 checkCancellation
  시스템 함수 (sleep, yield)
  throwing group 형제 throw
  사용자 continuation throw

부분 결과 보존
  isCancelled로 분기 → break → 지금까지 결과 반환

외부 시스템 cancel
  withTaskCancellationHandler의 onCancel
  URLSession.cancel(), file close 등

다음 챕터 예고
  05 → 취소 전파 (구조적 vs unstructured 비교)
  06 → 우선순위와 QoS
```

---

## 🤔 생각해볼 문제

**Q1.** "협력적 cancellation은 위험하다 — 응답성이 보장 안 되기 때문"이라는 주장에 어떻게 반박하는가?

**Q2.** Task가 cancel을 받았는데도 *정상 완료*해서 결과를 반환할 수 있는가? 그게 의미하는 바는?

**Q3.** "checkCancellation을 매 iteration마다 부르는 게 성능 비용을 만든다"라는 우려에 대한 정량적 답변은?

> 💡 **해설**
>
> **Q1.** 응답성 부족은 *trade-off*이지 *위험*이 아니다. 강제 cancellation(pthread_cancel)이 응답성은 즉시지만 *치명적 위험*을 만든다: (a) 락을 잡은 채 죽으면 다른 스레드가 영원히 대기 — 데드락. (b) 파일 핸들/소켓이 close 안 되어 자원 누수. (c) ARC/GC가 중간 상태에서 종료 → 메모리 손상. (d) atomic write 중 종료 → 데이터 corruption. 협력적은 *cleanup이 정상 실행*되어 시스템이 일관된 상태를 유지. 응답성을 높이려면 자식 코드에 더 자주 검사하면 됨 — 사용자가 trade-off를 *조절 가능*. 반대로 강제 cancellation은 조절 불가능한 위험. *현대 언어가 모두 협력적을 채택한 이유*가 안전성이 응답성보다 중요하기 때문. 단점은 자식이 무한 루프에 빠질 수 있다는 것 — *코드 품질*로 해결할 문제.
>
> **Q2.** *예 — 정상 완료 가능*. cancel 신호는 그저 flag 설정. 자식이 (a) isCancelled를 검사 안 하거나, (b) 검사하더라도 *이미 작업이 거의 끝났을 때* 무시하고 진행, (c) 명시적으로 "cancel을 무시" 정책일 수 있음. 그 결과 cancel 후에도 정상 결과를 반환. 의미: cancel은 *권고*이지 *명령*이 아님. 이 설계 의도: (1) **이미 작업이 끝나가는 경우** 강제로 중단하면 오히려 손해 — 자식이 판단. (2) **cleanup이 진행 중일 때** cancel 무시가 안전. (3) **부분 결과가 가치 있는 경우** 자식이 끝까지 진행 후 부분 결과 반환. 단점: 호출자가 cancel 후에도 결과를 받을 수 있음을 *모르고* await하면 의도와 다른 결과 사용 가능. 패턴: `if Task.isCancelled { return partial } else { ... }`로 명시적 처리.
>
> **Q3.** checkCancellation 비용: atomic Bool load (~수 ns) + 비교 (~1 ns) = ~수 ns. 1만 회 호출 ~10 μs. 1억 회 호출 ~수 ms. 정량적 답: (a) **iteration이 *수 μs 이상*이면** checkCancellation 비용 무시 가능 (< 1%). (b) **수 ns 단위 hot loop** (예: integer addition)이면 100~1000회마다 검사로 분산 — 검사 빈도와 응답성의 trade-off. (c) **IO 대기 위주**면 cancel은 어차피 suspend point에서 검사되므로 명시 호출 불필요. 일반적 권장: (1) IO/network는 명시 호출 불필요 (시스템이 처리). (2) CPU loop은 ~100~1000 iteration마다. (3) 매우 hot한 마이크로 작업은 checkCancellation 대신 isCancelled로 폴링 + 분기. 측정 후 결정. Apple의 권장: "응답성과 비용의 균형 — 일반적으로 매 iteration이 1ms 이상이면 매번 검사도 OK".

---

<div align="center">

**[⬅️ 이전: TaskGroup](./03-task-group.md)** | **[🏠 홈으로](../README.md)** | **[다음: 취소 전파 ➡️](./05-cancellation-propagation.md)**

</div>
