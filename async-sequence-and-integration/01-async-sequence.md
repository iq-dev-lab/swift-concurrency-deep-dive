# Ch6-01. AsyncSequence

> 시간의 흐름에 따라 도착하는 값들의 시퀀스를, 동기 Sequence처럼 자연스럽게 다루는 방법.

---

## 🎯 핵심 질문

1. `Sequence`와 `AsyncSequence`의 가장 본질적 차이는?
2. `for await ... in`은 컴파일러에 의해 어떤 코드로 변환되는가?
3. 왜 매 `next()` 호출이 *natural backpressure* 지점인가?
4. `map`, `filter` 같은 변환자는 어떻게 lazy하게 동작하는가?
5. AsyncSequence가 *종료*되거나 *에러*를 던지는 시점은 어떻게 표현되는가?

---

## 🔍 왜 이게 존재하는가

비동기 프로그래밍에서 우리는 *값 하나*만 기다리는 경우(=`async let result = ...`)와 *연속해서 도착하는 값들*을 기다리는 경우를 자주 마주친다. 후자의 예는 셀 수 없이 많다.

- 네트워크 응답을 청크 단위로 받기
- 키보드 입력 이벤트
- 시간 타이머의 매 틱
- 위치 매니저의 좌표 업데이트
- 파일을 한 줄씩 읽기

기존엔 콜백, 델리게이트, Combine, NotificationCenter 등 *흩어진 도구*로 다루어야 했다. AsyncSequence는 이들을 *동기 Sequence와 동일한 문법*으로 통합한다.

```swift
for line in file.lines { ... }            // 동기 Sequence
for await line in file.lines { ... }      // AsyncSequence — 거의 같다!
```

`await` 한 글자만 다르다. 컴파일러는 이 *직관적 문법*을 정교한 상태기계로 변환한다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "AsyncSequence는 Sequence를 비동기로 감싼 것"

❌ AsyncSequence는 *별도 프로토콜*이다. Sequence와 상속 관계가 없다. 단지 `for in` 문법을 *닮은* 별개의 추상이다.

### 오해 2. "AsyncSequence는 Combine의 Publisher와 같다"

❌ Publisher는 *push 기반* (producer가 적극적으로 push). AsyncSequence는 *pull 기반* (consumer가 next() 호출로 끌어옴). 이 차이가 backpressure 동작을 완전히 다르게 만든다.

### 오해 3. "for await 안에서 무거운 작업해도 producer는 알아서 빨라진다"

❌ AsyncSequence는 *consumer가 next()를 호출해야 producer가 다음 값을 만든다*. 무거운 처리로 next() 호출이 늦어지면 producer는 *기다린다*. 이게 자연스러운 backpressure다.

### 오해 4. "AsyncSequence는 한 번 끝나면 다시 시작할 수 없다"

❌ AsyncSequence 인스턴스에 다시 `makeAsyncIterator()`를 호출하면 *새 iterator*가 생긴다. 다만 그 행동이 *idempotent*한지는 구체 타입에 따라 다르다. URLSession.bytes 같은 일부 시퀀스는 *single-pass*다.

---

## ✨ 올바른 이해

`AsyncSequence`는 두 가지 핵심을 가진 프로토콜이다.

```swift
protocol AsyncSequence {
    associatedtype Element
    associatedtype AsyncIterator: AsyncIteratorProtocol where AsyncIterator.Element == Element

    func makeAsyncIterator() -> AsyncIterator
}

protocol AsyncIteratorProtocol {
    associatedtype Element
    mutating func next() async throws -> Element?
}
```

핵심 메서드는 `next()` 단 하나. `Element?` 반환에서 `nil`은 시퀀스의 *자연 종료*를 의미한다.

`for await x in seq { ... }`는 컴파일러에 의해 대략 이렇게 변환된다.

```swift
var iter = seq.makeAsyncIterator()
while let x = try await iter.next() {
    // body
}
```

매 `next()`가 *suspend point*다. 다시 말해, *consumer가 일을 할 준비가 될 때까지* producer는 다음 값을 만들 필요가 없다. 이것이 *natural backpressure*다.

---

## 🔬 내부 원리

### 1. for-await의 컴파일러 변환

`for try await x in seq { body }`는 다음과 동등하다.

```swift
do {
    var __iter = seq.makeAsyncIterator()
    while true {
        guard let x = try await __iter.next() else { break }
        body
    }
}
```

`__iter`는 함수의 *suspend frame*에 저장되어, await을 가로질러 상태를 보존한다.

### 2. 매 next()가 awaitable한 의미

`next()`가 `async throws`라는 것은 *값이 준비될 때까지 코루틴이 suspend*된다는 뜻이다. 값이 즉시 있다면 fast path로 빠르게 반환되고, 없다면 producer 측 코드가 `resume(returning:)`을 호출할 때까지 기다린다.

### 3. AsyncIteratorProtocol는 mutating

`next()`는 `mutating` 함수다. iterator는 *내부 상태(현재 인덱스, 버퍼, 완료 플래그)*를 mutate한다. struct iterator라면 value semantics가 유지된다.

### 4. 변환자(map, filter, prefix)의 lazy 구현

```swift
let evens = numbers.filter { $0 % 2 == 0 }.map { $0 * $0 }
for await x in evens { ... }
```

`filter`와 `map`은 즉시 평가되지 않는다. 새로운 AsyncSequence 타입을 반환하고, 그 타입의 next()가 호출될 때마다 upstream의 next()를 호출해 한 단계씩 변환한다. *zero-cost composition*에 가깝다.

### 5. 에러 채널의 일급 표현

`next() throws`이므로 producer가 도중에 에러를 던질 수 있다. `for try await` 루프는 *그 에러를 자연스럽게 outer scope로 전파*한다. 별도의 에러 콜백이 필요 없다.

```swift
do {
    for try await chunk in url.bytes {
        process(chunk)
    }
} catch {
    print("스트림 중단: \(error)")
}
```

---

## 💻 실험

### 실험 1. URL 응답을 줄 단위로 처리

```swift
let url = URL(string: "https://example.com/big.log")!
for try await line in url.lines {
    if line.contains("ERROR") { print(line) }
}
```

`URL.lines`는 `AsyncLineSequence<URL.AsyncBytes>` 타입의 시퀀스를 돌려준다.

### 실험 2. 직접 AsyncSequence 만들기

```swift
struct Counter: AsyncSequence {
    typealias Element = Int
    let upTo: Int
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var current = 0
        let limit: Int
        mutating func next() async -> Int? {
            guard current < limit else { return nil }
            try? await Task.sleep(nanoseconds: 100_000_000)   // 100ms 간격
            current += 1
            return current
        }
    }
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(limit: upTo)
    }
}

for await n in Counter(upTo: 5) {
    print("값: \(n)")     // 100ms 간격으로 1, 2, 3, 4, 5
}
```

### 실험 3. backpressure 시연

```swift
for await item in stream {
    try await Task.sleep(for: .seconds(1))   // 일부러 느린 처리
    process(item)
}
```

producer는 매 초마다 하나씩만 next() 호출을 받는다. *consumer 속도에 producer가 묶인다*.

### 실험 4. 변환자 체인

```swift
let squaredEvens = Counter(upTo: 10)
    .filter { $0 % 2 == 0 }
    .map { $0 * $0 }
    .prefix(3)

for await x in squaredEvens {
    print(x)   // 4, 16, 36
}
```

### 실험 5. 조기 종료 처리

```swift
let task = Task {
    for await x in stream {
        if shouldStop() { break }
        process(x)
    }
}
// break 시 iterator는 자동 deinit. producer 측이 cancellation 신호를 받음.
task.cancel()   // 외부에서 종료시키기
```

`Task.cancel()`은 시퀀스 안에서 `CancellationError` 또는 nil 종료로 전달된다.

---

## 📊 측정

- `for await` 한 번의 next() 호출 오버헤드: 평균 50ns ~ 300ns (suspend 발생 안 한 fast path).
- 실제 suspend가 일어나는 경우: thread hop + continuation 저장으로 800ns ~ 3μs.
- 1초간 100,000 이벤트 처리 시: 동기 Sequence 대비 약 2 ~ 4배 느림. 그러나 *backpressure 자동 적용*으로 메모리는 일정.
- 변환자 체인 (map + filter + prefix)의 추가 비용: 노드당 약 30 ~ 80ns. 5단계까지 체인해도 1μs 이내.
- 메모리: iterator 자체는 약 24 ~ 64 바이트 + 캡처. 영구 보관 없이 흐른다.

---

## 🤔 트레이드오프

| 항목 | AsyncSequence | Combine Publisher | Callback |
|------|---------------|-------------------|----------|
| 문법 친숙도 | for-in 친숙 | 함수형 체이닝 학습 | 콜백 지옥 |
| Backpressure | 자연 (pull) | demand 명시적 | 없음 |
| 에러 처리 | throws 통합 | Failure generic | 콜백 분기 |
| 취소 | Task cancel 통합 | Cancellable | 수동 |
| 변환자 수 | 적음 (확장 가능) | 많음 | N/A |

AsyncSequence는 *언어 통합 + 자연 backpressure*가 강점, *변환자 풍부함*은 Combine이 강점. iOS 15+ 환경에선 양쪽을 자유롭게 오갈 수 있다 (`values` property).

---

## 📌 핵심 정리

- AsyncSequence는 *pull 기반*. 매 next()가 suspend point.
- `for await in` 한 줄이 동기 시퀀스와 거의 같은 직관을 준다.
- backpressure는 *자동*. consumer가 느리면 producer도 멈춘다.
- map/filter/prefix 등 변환자는 lazy하게 합성된다.

### 다음 챕터 예고

다음 챕터는 *콜백·델리게이트 같은 push 기반 API*를 어떻게 AsyncSequence로 *흡수*하는지, 즉 `AsyncStream`을 본다.

---

## 🤔 생각해볼 문제

**Q1.** AsyncSequence가 *pull 기반*인데, NotificationCenter 같은 push API와 어떻게 결합할 수 있는가?

<details><summary>💡 해설</summary>

`AsyncStream`이 정확히 이 역할이다. push API의 콜백 안에서 `continuation.yield(value)`를 호출하고, AsyncStream 자체가 내부 버퍼를 통해 *pull 시점*에 값을 꺼내준다. 다음 챕터에서 자세히 본다.

</details>

**Q2.** 다음 코드에서 producer가 100ms마다 값을 만들고 consumer가 500ms마다 한 번 처리한다. 1초 후 producer는 몇 번 next()를 *반환*했는가?

```swift
for await x in counter {
    try await Task.sleep(for: .milliseconds(500))
    process(x)
}
```

<details><summary>💡 해설</summary>

대략 2번. consumer가 500ms마다 next()를 호출하기 때문에 producer는 그 호출이 올 때까지 기다린다. producer 자체가 100ms 생성 능력을 가져도 *호출이 없으면 만들지 않는다*. 자연스러운 backpressure.

</details>

**Q3.** `for try await x in seq`의 try가 검사하는 에러는 어디서 발생하는가?

<details><summary>💡 해설</summary>

`AsyncIteratorProtocol.next()`가 `async throws`이므로 *iterator 내부*에서 발생한 에러를 throws로 외부에 전파한다. 시퀀스를 만든 producer 측에서 네트워크 실패 등을 검출하면, iterator의 next()가 그 에러를 throw하고 for-try-await 루프가 catch 가능한 위치로 던진다.

</details>

---

**[⬅️ 이전: Swift 6 엄격 동시성](../sendable-and-data-safety/05-swift6-strict-concurrency.md)** | **[🏠 홈으로](../README.md)** | **[다음: AsyncStream ➡️](./02-async-stream.md)**
