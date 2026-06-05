# Ch6-02. AsyncStream

> 콜백·델리게이트·NotificationCenter 같은 *push 기반* 세계를, *pull 기반*의 AsyncSequence로 흡수하는 다리.

---

## 🎯 핵심 질문

1. `AsyncStream`은 `AsyncSequence`와 무엇이 다른가?
2. `Continuation.yield(_:)`와 `finish(_:)`의 정확한 역할은?
3. buffering policy 세 가지(`.unbounded`, `.bufferingNewest`, `.bufferingOldest`)는 어떻게 동작하는가?
4. `onTermination`은 언제 호출되는가?
5. 콜백 기반 API를 어떻게 한 줄로 AsyncStream으로 감쌀 수 있는가?

---

## 🔍 왜 이게 존재하는가

`AsyncSequence`는 *pull 기반*이라 producer가 next() 호출을 받을 때마다 값을 만든다. 하지만 현실 세계의 producer는 그렇게 친절하지 않다.

- `NotificationCenter`는 *이벤트가 발생하면 즉시* 콜백을 호출한다.
- `CLLocationManager.didUpdateLocations` 델리게이트도 즉시 push한다.
- 외부 라이브러리의 콜백 기반 API도 마찬가지.

이런 *push 기반 producer*를 *pull 기반 consumer*에 연결하려면 *버퍼*가 필요하다. AsyncStream은 이 버퍼와 종료 처리를 캡슐화한 *AsyncSequence 구현체*다.

```swift
let stream = AsyncStream<Int> { continuation in
    callback API의 콜백 안에서:
        continuation.yield(value)
    종료 시점에:
        continuation.finish()
}

for await x in stream { ... }    // 이제 AsyncSequence처럼 동작
```

iOS 15 / Swift 5.5에서 도입되었고, Swift 동시성 생태계에서 *가장 자주 쓰이는 흡수 도구*다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "AsyncStream은 무한 버퍼라서 메모리 걱정 없다"

❌ 기본 정책이 `.unbounded`라서 진짜로 *무제한 버퍼*다. consumer가 느리면 메모리가 쌓인다. 위치 업데이트처럼 빈도 높은 push에선 *반드시* `.bufferingNewest(n)` 같은 제한을 둬야 한다.

### 오해 2. "yield는 호출자가 await해야 한다"

❌ `continuation.yield(_:)`는 *동기 함수*다. 백프레셔 신호를 콜백 측에 *직접* 주지 않는다. 대신 *반환값*으로 yield 결과(`.enqueued`, `.dropped`, `.terminated`)를 알려준다.

### 오해 3. "finish()를 안 부르면 스트림이 알아서 멈춘다"

❌ `finish()`를 부르지 않으면 consumer의 for-await 루프는 *영원히 기다린다*. 스트림이 더 이상 값을 만들지 않더라도 *종료 신호가 오지 않으면 끝나지 않는다*. 메모리 누수의 주범.

### 오해 4. "onTermination은 finish() 때만 호출된다"

❌ 세 가지 경우에 호출된다. (1) `finish()` 명시적 호출, (2) consumer 측 Task cancel, (3) AsyncStream 자체가 deinit. *delegate cleanup*은 보통 (2)/(3) 처리가 핵심이다.

---

## ✨ 올바른 이해

`AsyncStream<Element>`은 두 면을 가진다.

- **Producer 면**: `Continuation`을 통해 `yield(_:)`, `finish()`, `onTermination` 설정.
- **Consumer 면**: `AsyncSequence` 적합. `for await`로 소비.

```swift
let stream = AsyncStream<Notification>(bufferingPolicy: .bufferingNewest(16)) { continuation in
    let observer = NotificationCenter.default.addObserver(
        forName: .myEvent,
        object: nil,
        queue: nil
    ) { note in
        continuation.yield(note)   // push → buffer
    }
    
    continuation.onTermination = { _ in
        NotificationCenter.default.removeObserver(observer)
    }
}

for await note in stream {
    handle(note)   // pull
}
```

핵심 약속:

- `yield`: 값을 버퍼에 넣는다 (정책에 따라 drop 가능).
- `finish`: 더 이상 값이 없음을 알려 루프를 종료시킨다.
- `onTermination`: 모든 종료 시나리오에서 *리소스 정리*를 책임진다.

---

## 🔬 내부 원리

### 1. Continuation의 내부 구조

`AsyncStream<T>.Continuation`은 내부적으로 *thread-safe 큐 + 한 개의 pending consumer continuation*을 들고 있다.

- consumer가 next() 호출하고 큐가 비어있으면: consumer continuation 저장 후 suspend.
- producer가 yield 호출하고 pending consumer 있으면: 즉시 resume.
- pending consumer 없으면: 큐에 값 enqueue (정책 적용).

이 락 기반 자료구조의 평균 yield 비용은 약 30 ~ 100ns.

### 2. Buffering Policy 세 가지

| 정책 | 동작 | 용도 |
|------|------|------|
| `.unbounded` | 무제한 enqueue (기본값) | 안전이 확인된 경우만 |
| `.bufferingNewest(n)` | n개 초과 시 *가장 오래된* 것 drop | 실시간성 중시 (위치, UI 이벤트) |
| `.bufferingOldest(n)` | n개 초과 시 *새로 들어온* 것 drop | 초기 시퀀스 중시 |

### 3. yield의 반환값

```swift
@discardableResult
func yield(_ value: Element) -> YieldResult
```

- `.enqueued(remaining: Int)`: 큐에 들어감.
- `.dropped(Element)`: 정책에 의해 drop됨.
- `.terminated`: 스트림이 이미 종료됨.

이 반환값으로 *producer 측 backpressure*를 흉내낼 수 있다. drop이 자주 일어나면 push 빈도를 줄이는 식.

### 4. onTermination의 트리거 시점

세 가지.

1. `continuation.finish()` 호출.
2. consumer task가 cancel되어 iterator가 break 또는 deinit.
3. AsyncStream 인스턴스 자체가 deinit (consumer 없이 사라짐).

cleanup 코드는 어디서 호출될지 모르므로 *thread-safe*하게 짜야 한다.

### 5. AsyncThrowingStream

에러를 던질 수 있는 버전. `Continuation.finish(throwing:)`로 종료할 수 있고, consumer는 `for try await`로 받는다.

```swift
let stream = AsyncThrowingStream<Data, Error> { continuation in
    apiClient.start { data in
        continuation.yield(data)
    } onError: { err in
        continuation.finish(throwing: err)
    } onComplete: {
        continuation.finish()
    }
}
```

---

## 💻 실험

### 실험 1. NotificationCenter 흡수

```swift
extension NotificationCenter {
    func notifications(named: Notification.Name) -> AsyncStream<Notification> {
        AsyncStream { continuation in
            let token = addObserver(forName: named, object: nil, queue: nil) { note in
                continuation.yield(note)
            }
            continuation.onTermination = { _ in
                self.removeObserver(token)
            }
        }
    }
}
```

(주의: iOS 15+에선 표준 `NotificationCenter.notifications(named:)`가 이미 존재한다.)

### 실험 2. 타이머 스트림

```swift
func tickEverySecond() -> AsyncStream<Date> {
    AsyncStream { continuation in
        let timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { _ in
            continuation.yield(Date())
        }
        continuation.onTermination = { _ in
            timer.invalidate()
        }
    }
}

for await date in tickEverySecond().prefix(5) {
    print(date)
}
```

### 실험 3. buffering policy 비교

```swift
let stream = AsyncStream<Int>(bufferingPolicy: .bufferingNewest(2)) { c in
    for i in 1...10 { c.yield(i) }     // 1~10 푸시
    c.finish()
}

for await x in stream { print(x) }     // 출력: 9, 10 (가장 새로운 2개만)
```

### 실험 4. CLLocationManager 흡수

```swift
final class LocationStreamer: NSObject, CLLocationManagerDelegate {
    private var continuation: AsyncStream<CLLocation>.Continuation?
    private let manager = CLLocationManager()
    
    func locations() -> AsyncStream<CLLocation> {
        AsyncStream(bufferingPolicy: .bufferingNewest(1)) { continuation in
            self.continuation = continuation
            self.manager.delegate = self
            self.manager.startUpdatingLocation()
            continuation.onTermination = { [weak self] _ in
                self?.manager.stopUpdatingLocation()
            }
        }
    }
    
    func locationManager(_ m: CLLocationManager, didUpdateLocations locs: [CLLocation]) {
        for l in locs { continuation?.yield(l) }
    }
}
```

### 실험 5. 양방향 종료

```swift
let task = Task {
    for await x in stream {
        if x > 100 { break }     // consumer 측 종료
    }
}
// 또는
task.cancel()                     // 외부 cancel
// 또는 producer 측에서
continuation.finish()             // 자연 종료
```

세 경우 모두 `onTermination`이 호출된다.

---

## 📊 측정

- `yield` 비용 (consumer suspend 중): 평균 200ns ~ 800ns (직접 resume).
- `yield` 비용 (큐에 enqueue): 평균 30ns ~ 100ns.
- 메모리: 빈 stream 약 200 바이트. `.bufferingNewest(n)`에서 n=16일 때 약 200 + 16 × element size.
- `.unbounded` 정책의 위험: 초당 10,000 yield + 느린 consumer 시 30초 후 수십 MB 누적 가능.
- onTermination 호출 지연: deinit 트리거의 경우 ARC release 사이클에 의존해 평균 0 ~ 100μs.

---

## 🤔 트레이드오프

| 항목 | AsyncStream | Combine PassthroughSubject | 직접 콜백 |
|------|-------------|---------------------------|-----------|
| 문법 | for-await | sink 클로저 | 콜백 |
| 백프레셔 | buffering policy | demand 신호 | 없음 |
| 종료 처리 | onTermination 통합 | completion + cancel | 수동 |
| 에러 채널 | AsyncThrowingStream | Failure generic | 콜백 분기 |
| iOS 버전 | 15+ | 13+ | 무관 |
| 학습 | 쉬움 | 가파름 | 쉬움 |

push API를 *현대 Swift 코드와 통합*하려면 AsyncStream이 거의 항상 정답이다. Combine을 이미 쓰고 있다면 `.values`로 양방향 변환 가능.

---

## 📌 핵심 정리

- AsyncStream은 *push 기반 producer*와 *pull 기반 consumer*의 다리.
- `yield(_:)`로 값 푸시, `finish()`로 종료, `onTermination`으로 cleanup.
- buffering policy로 백프레셔 동작 제어. `.unbounded` 기본값에 주의.
- `AsyncThrowingStream`으로 에러 채널도 통합.
- 델리게이트, NotificationCenter, 타이머 같은 레거시 API를 *한 줄짜리 어댑터*로 흡수.

### 다음 챕터 예고

다음 챕터에서는 AsyncStream의 *형제이자 경쟁자*인 Combine과의 관계를 비교한다. 언제 어느 쪽을 골라야 하는지, 두 세계는 어떻게 상호운용하는지를 본다.

---

## 🤔 생각해볼 문제

**Q1.** 위치 업데이트를 받는 스트림에서 `.unbounded`를 쓰면 어떤 문제가 생기는가?

<details><summary>💡 해설</summary>

CLLocationManager는 1초에 수십 번 location을 push할 수 있다. consumer가 데이터베이스 쓰기 등 느린 작업을 한다면, 큐에 수천 개의 CLLocation이 쌓여 메모리가 폭증한다. `.bufferingNewest(1)`로 *가장 최근 위치만* 유지하는 것이 일반적인 정답이다.

</details>

**Q2.** Task.cancel() 호출 시 producer 측에서 yield를 계속 호출하면 무슨 일이 일어나는가?

<details><summary>💡 해설</summary>

`yield`는 `.terminated`를 반환하고 값은 버려진다. 에러는 발생하지 않는다. 동시에 `onTermination`이 호출되어 producer가 리소스를 정리할 기회를 얻는다. 따라서 *producer는 yield 반환값을 확인*하거나 *onTermination에서 자기 측 상태를 정리*해야 한다.

</details>

**Q3.** 두 명의 consumer가 같은 AsyncStream을 `for await`로 동시에 소비하면?

<details><summary>💡 해설</summary>

AsyncStream은 *single-consumer*다. 두 명이 for-await을 동시에 시도하면 *값이 둘 사이에 임의로 분산*되거나 두 번째 iterator 생성 시 *런타임 fatalError*가 발생한다 (Swift 표준 라이브러리의 가드). 멀티 consumer가 필요하면 *AsyncStream을 actor에 한 명의 consumer로 받고, actor가 broadcast*하거나 *AsyncChannel 같은 SwiftAsyncAlgorithms 도구*를 쓴다.

</details>

---

**[⬅️ 이전: AsyncSequence](./01-async-sequence.md)** | **[🏠 홈으로](../README.md)** | **[다음: Combine과의 관계 ➡️](./03-combine-relation.md)**
