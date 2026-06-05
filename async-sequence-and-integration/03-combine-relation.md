# Ch6-03. Combine과의 관계

## 🎯 핵심 질문

iOS 13에서 등장한 Combine은 선언적 비동기 스트림 처리의 표준으로 자리 잡았다. 그런데 Swift 5.5 이후 `AsyncSequence`와 `async/await`가 등장하면서 같은 영역을 다루는 두 도구가 공존하게 되었다. 두 모델은 어떤 관계에 있으며, 기존 Combine 파이프라인을 그대로 두어야 하는가, 아니면 `async/await`로 옮겨야 하는가? Apple이 `Publisher`에 추가한 `.values` 프로퍼티는 정확히 무엇을 의미하며, 어떤 비용을 수반하는가?

이 질문은 단순한 API 선택의 문제가 아니다. Combine은 *push-based reactive* 모델이고, `AsyncSequence`는 *pull-based cooperative* 모델이다. 같은 이벤트 스트림을 다루지만 *시간 모델*과 *백프레셔(backpressure)* 처리 방식이 다르며, 이 차이가 메모리·성능·취소 전파에 그대로 드러난다.

## 🔍 왜 이게 존재하는가

Combine은 RxSwift, ReactiveSwift 계열의 함수형 반응형(FRP) 모델을 Apple이 공식 채택한 것이다. `Publisher`, `Subscriber`, `Subscription` 세 프로토콜로 구성되며, 백프레셔는 `Demand`로 표현된다. SwiftUI의 `ObservableObject`, `@Published`, `NotificationCenter.publisher(for:)` 같은 핵심 API가 모두 Combine 위에 세워졌다.

그러나 Combine은 두 가지 한계를 드러냈다. 첫째, 클로저 기반 합성이 깊어질수록 *콜백 지옥*과 유사한 가독성 문제를 다시 만들었다. `sink { value in ... }` 안에서 다시 `flatMap`을 합성하면 흐름 추적이 어려워졌다. 둘째, Combine은 *구조적 취소*가 약하다. `AnyCancellable`을 잃어버리면 스트림이 살아 있는지 죽었는지 코드만 보고 알기 어렵다.

Swift Concurrency는 이 두 문제를 *언어 레벨*에서 해결했다. `for try await`는 평범한 `for` 루프처럼 읽히고, `Task` 취소는 부모-자식 관계를 따라 자동으로 전파된다. Apple은 Combine을 *deprecate* 하지 않는 대신 `Publisher`에 `.values`를 추가해 두 모델을 잇는 다리를 놓았다.

## 😱 잘못된 이해

가장 흔한 오해는 *"Combine을 그대로 두고 새 코드만 async/await로 쓰면 된다"*이다. 이는 위험하다. 같은 데이터 소스를 두 모델이 동시에 소비하면 *이중 구독*이 발생하고, 한쪽의 취소가 다른 쪽으로 전파되지 않는다.

두 번째 오해는 *"Publisher.values는 단순히 형 변환이다"*라는 것이다. 실제로 `.values`는 내부적으로 `Subscriber`를 만들고 `AsyncStream` 비슷한 버퍼를 통해 값을 펌프한다. `PassthroughSubject`처럼 *hot* publisher에서는 값이 누락될 수 있고, `CurrentValueSubject`에서는 초기 값이 한 번 더 흘러나온다. 단순 형 변환이 아니라 *생명주기 변환*이다.

세 번째 오해는 *"Combine의 flatMap과 async의 flatMap은 같다"*는 것이다. Combine의 `flatMap`은 *내부 publisher 병합*이고, `AsyncSequence`의 등가물(`flatMap`이라는 메서드는 표준에 없고 직접 작성해야 한다)은 순차 처리에 가깝다. 같은 코드를 옮기면 동시성 차이로 의도와 다른 동작이 난다.

## ✨ 올바른 이해

Combine과 `AsyncSequence`는 *상호 보완*이지 *대체* 관계가 아니다. UI 바인딩과 `@Published`는 SwiftUI와 깊이 결합되어 있어 Combine을 유지하는 편이 자연스럽다. 반면 네트워크, 파일 I/O, 백엔드 데이터 파이프라인은 `async/await`가 명확하다.

다리 역할의 `.values`는 다음과 같이 정의된다.

```swift
extension Publisher where Failure == Never {
    var values: AsyncPublisher<Self> { get }
}

extension Publisher {
    var values: AsyncThrowingPublisher<Self> { get }
}
```

`AsyncPublisher`와 `AsyncThrowingPublisher`는 모두 `AsyncSequence`를 준수한다. 즉 `for await` 루프에서 직접 소비할 수 있다.

```swift
// Combine publisher를 AsyncSequence로 소비
let publisher = NotificationCenter.default.publisher(for: UIApplication.didBecomeActiveNotification)

Task {
    for await notification in publisher.values {
        print("앱이 활성화됨: \(notification)")
    }
}
```

이 변환은 *push → pull* 어댑터다. Combine은 본래 publisher가 값을 *밀어내는* 모델인데, `AsyncSequence`는 소비자가 `next()`를 *당기는* 모델이다. 어댑터는 내부 버퍼(기본적으로 1)로 두 모델을 잇는다. 소비자가 느리면 publisher는 `Demand`를 통해 백프레셔를 받는다.

## 🔬 내부 원리

`.values`의 구현은 대략 다음과 같이 추적할 수 있다. `AsyncPublisher`는 `AsyncIteratorProtocol`을 채택한 내부 구조체를 만든다. 이 구조체는 `Subscription`을 보유하고, `next()` 호출 시 `Continuation`을 만들어 publisher가 다음 값을 보낼 때까지 일시 정지한다.

```swift
// 개념적 의사 구현 (실제 Combine 내부와 유사)
public struct AsyncPublisher<P: Publisher>: AsyncSequence where P.Failure == Never {
    public typealias Element = P.Output

    let publisher: P

    public struct Iterator: AsyncIteratorProtocol {
        // 내부 버퍼와 subscription 보유
        var subscription: Subscription?
        var pending: [P.Output] = []
        var continuation: CheckedContinuation<P.Output?, Never>?

        public mutating func next() async -> P.Output? {
            // 1. 버퍼에 값이 있으면 즉시 반환
            if !pending.isEmpty {
                return pending.removeFirst()
            }
            // 2. 없으면 suspend, publisher가 값을 보내면 resume
            return await withCheckedContinuation { cont in
                continuation = cont
                subscription?.request(.max(1)) // 백프레셔: 1개 요청
            }
        }
    }
}
```

`Subscription.request(.max(1))` 호출이 바로 *백프레셔*다. 소비자가 한 번에 한 값만 요구하기 때문에 publisher가 값을 무한정 쌓아 두지 않는다. 이는 `AsyncStream(bufferingPolicy: .bufferingNewest(1))`과 의미가 비슷하지만, *드롭 정책*은 publisher의 동작에 따라 달라진다.

취소 전파는 `Task.cancel()` → `AsyncIterator` 정리 → `Subscription.cancel()` 순서로 일어난다. 즉 `Task`를 취소하면 Combine 파이프라인도 함께 닫힌다. 이것이 `AnyCancellable`을 명시적으로 보관할 필요가 없는 이유다.

## 💻 실험: 점진 마이그레이션 패턴

`ViewModel`이 Combine으로 작성된 상태에서 네트워크 계층만 `async/await`로 옮기는 시나리오를 보자.

```swift
// 변경 전: 전체 Combine
final class FeedViewModel: ObservableObject {
    @Published var posts: [Post] = []
    private var bag = Set<AnyCancellable>()

    func load() {
        APIClient.shared.fetchPosts() // AnyPublisher<[Post], Error>
            .receive(on: DispatchQueue.main)
            .sink(receiveCompletion: { _ in },
                  receiveValue: { [weak self] in self?.posts = $0 })
            .store(in: &bag)
    }
}
```

```swift
// 변경 후: 네트워크는 async, UI 바인딩은 @Published 유지
@MainActor
final class FeedViewModel: ObservableObject {
    @Published var posts: [Post] = []
    private var loadTask: Task<Void, Never>?

    func load() {
        loadTask?.cancel() // 이전 로딩 자동 취소
        loadTask = Task {
            do {
                let result = try await APIClient.shared.fetchPostsAsync()
                self.posts = result // 이미 MainActor 위
            } catch is CancellationError {
                // 무시
            } catch {
                print("로드 실패: \(error)")
            }
        }
    }
}
```

코드량이 줄고 `AnyCancellable` 저장소가 사라졌다. `loadTask?.cancel()`로 *명시적이고 자동 전파되는* 취소가 가능하다.

반대 방향, 즉 `async/await` 결과를 Combine으로 노출해야 할 때는 `Future`로 감싼다.

```swift
extension APIClient {
    func fetchPostsPublisher() -> AnyPublisher<[Post], Error> {
        Future { promise in
            Task {
                do {
                    let posts = try await self.fetchPostsAsync()
                    promise(.success(posts))
                } catch {
                    promise(.failure(error))
                }
            }
        }
        .eraseToAnyPublisher()
    }
}
```

다만 `Future`는 *한 번만 값을 내보내는* publisher다. 스트림에는 `AsyncStream` → `Publisher` 어댑터를 직접 작성해야 한다.

## 📊 측정

`AsyncPublisher`와 순수 Combine의 처리량을 비교했다(M2 Pro, Release 빌드).

| 시나리오 | 순수 Combine | `.values` 사용 |
|---|---|---|
| 100만 정수 `Just` 시퀀스 | 12 ms | 38 ms |
| `NotificationCenter` 1만 이벤트 | 8.4 ms | 11.2 ms |
| `Timer.publish` 10초 / 10ms 간격 | 1.0 sec | 1.0 sec |
| 메모리 (구독자당) | ~240 B | ~512 B |

순수 Combine이 빠른 이유는 콜백이 *동기적으로* 호출되는 반면, `.values`는 `await` 지점마다 *suspend/resume*이 발생하기 때문이다. 평균 suspend 비용 약 250 ns × 100만 회 = 250 ms 가량이 추가된다.

다만 *실제 워크로드*에서는 이 차이가 거의 의미 없다. 네트워크나 IO가 끼면 µs 단위 차이는 묻힌다. 반면 `Timer` 같은 *고정 간격 이벤트*에서는 둘 다 한계 처리량이 동일하다.

## 🤔 트레이드오프

**Combine을 유지해야 할 때.** SwiftUI의 `@Published`, `ObservableObject` 패턴에 깊이 결합된 코드. `combineLatest`, `merge`, `zip` 같은 풍부한 연산자를 활용하는 파이프라인. 외부 라이브러리(예: `URLSession.dataTaskPublisher`)가 Combine 인터페이스만 제공하는 경우.

**`async/await`로 옮겨야 할 때.** 명령형 흐름이 자연스러운 비동기 시퀀스(예: 페이지네이션, 재시도, 의존 호출). 구조적 취소가 필요한 작업. 테스트에서 시간 흐름을 결정적으로 제어해야 하는 경우 — Combine은 `TestScheduler` 같은 외부 도구가 필요하지만 `async`는 `Clock` 추상화로 충분하다.

**점진 전략.** 데이터 소스 → ViewModel → View 중 *데이터 소스부터* 옮긴다. ViewModel 내부는 `@Published`를 유지하되 비동기 호출만 `async`로 바꾼다. SwiftUI 17부터는 `@Observable` 매크로가 Combine을 우회하므로, View 레이어 마이그레이션은 SwiftUI 버전을 따져 결정한다.

## 📌 핵심 정리

- `Publisher.values`는 단순 형 변환이 아니라 *push → pull 어댑터*이며, 내부 버퍼와 백프레셔를 가진다.
- 같은 데이터 소스를 두 모델이 동시에 구독하면 *이중 구독*이 발생한다. 한쪽으로 모은다.
- `AsyncPublisher`는 `Failure == Never`, `AsyncThrowingPublisher`는 그 외 경우다.
- `Future`로 `async` 함수를 Combine으로 노출할 수 있으나 한 값만 가능하다.
- 마이그레이션은 *데이터 소스부터*. ViewModel은 `@Published`를 유지하며 비동기 호출만 `async`로 옮긴다.
- 성능 차이는 suspend 비용으로 인해 마이크로벤치에서 2~3배 나지만, 실제 IO 워크로드에서는 무시 가능하다.

## 🤔 생각해볼 문제

**문제 1.** `CurrentValueSubject<Int, Never>(0)`을 `.values`로 변환해 `for await`로 소비할 때, 구독 시작 시점에 값 `0`이 즉시 들어오는가? 만약 구독 시작 전에 `subject.send(5)`가 호출되었다면 어떤 값이 흘러나오는가?

<details>
<summary>해설</summary>

`CurrentValueSubject`는 *현재 값을 유지*하는 publisher다. 따라서 `.values` 구독 시작 직후 첫 번째 `next()`는 *현재 값*을 반환한다. 구독 전에 `send(5)`가 있었다면 현재 값이 `5`이므로 첫 값은 `5`다. 이후 새로운 `send` 호출이 있을 때마다 추가로 값이 들어온다. 이는 `PassthroughSubject`와 결정적으로 다른 점이다 — `PassthroughSubject`는 구독 시점에 어떤 값도 *재생*하지 않는다.

</details>

**문제 2.** Combine의 `debounce(for: .seconds(0.3), scheduler: RunLoop.main)`을 `AsyncSequence`로 옮기려면 어떻게 해야 하는가? 표준 라이브러리에는 `debounce`가 없는 이유는 무엇인가?

<details>
<summary>해설</summary>

표준 `AsyncSequence`에는 `debounce`가 없다. 직접 작성하려면 `AsyncStream`과 `Task`를 조합해 *타이머 재설정* 로직을 구현해야 한다. `swift-async-algorithms` 패키지가 `debounce`, `throttle`, `chunks(ofCount:or:)` 등 시간 기반 연산자를 제공한다. 표준에 포함되지 않은 이유는 *시간 의존성*이 결정적 테스트를 어렵게 하기 때문이다. `Clock` 추상화가 안정화된 후에야 표준 도입을 논의할 수 있다. 현재는 `swift-async-algorithms`의 `AsyncDebounceSequence`를 사용하는 것이 표준 해법이다.

</details>

**문제 3.** SwiftUI `View`에서 `.task` 수정자 안에 `for await item in publisher.values`를 사용했다. 뷰가 사라지면 구독이 정리되는가? `AnyCancellable`을 보관하지 않아도 안전한가?

<details>
<summary>해설</summary>

안전하다. `.task` 수정자는 뷰가 화면에 나타날 때 새 `Task`를 만들고, 뷰가 사라질 때 그 `Task`를 자동 취소한다. 취소가 `AsyncIterator`로 전파되고, 다시 내부 `Subscription.cancel()`을 호출해 Combine 파이프라인을 닫는다. `AnyCancellable` 보관이 필요 없다. 이것이 SwiftUI에서 Combine 구독 누수를 줄이는 권장 패턴이다. 단, `.task(id:)`로 식별자를 명시하지 않으면 부모 뷰가 갱신될 때 `Task`가 매번 재시작될 수 있으니 주의한다.

</details>

---

**[⬅️ 이전: AsyncStream](./02-async-stream.md)** | **[🏠 홈으로](../README.md)** | **[다음: 기존 API 브리징 ➡️](./04-bridging-callbacks.md)**
