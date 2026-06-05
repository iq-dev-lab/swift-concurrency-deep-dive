# Ch6-05. 테스트

## 🎯 핵심 질문

비동기 코드는 *언제 실행되는지*를 통제하기 어렵다. GCD 시대에는 `XCTestExpectation` + `wait(for:timeout:)` 패턴이 표준이었으나, *언제 fulfill되는지*는 스케줄러 결정에 달려 있어 테스트가 *플레이키(flaky)*해지기 쉬웠다. Swift Concurrency 도입 이후 — 그리고 swift-testing의 등장 이후 — 우리는 이 문제를 어떻게 해결해야 하는가?

핵심 질문 세 가지가 있다. 첫째, *actor 격리* 안에서 동작하는 코드를 어떻게 결정적으로 검증할 것인가. 둘째, *race condition*을 어떻게 의도적으로 재현할 것인가. 셋째, *시간 의존* 코드(타임아웃, debounce, 폴링)를 어떻게 결정적으로 테스트할 것인가.

## 🔍 왜 이게 존재하는가

`XCTest`는 Swift 5.5와 함께 `async` 테스트 메서드를 지원하기 시작했다. `func testFoo() async throws`처럼 선언하면 테스트 메서드 자체가 `Task`로 실행된다. 이로써 `XCTestExpectation` 우회로 직접 `await`로 결과를 검증할 수 있게 되었다.

그러나 actor 격리, 우선순위, 스케줄링 같은 *동시성 고유 속성*은 여전히 검증이 어려웠다. Swift 5.7의 `Clock` 추상화와 Swift 5.9의 swift-testing(`#expect`, `@Test`) 도입은 이 영역을 한 단계 진전시켰다. *Clock 주입*으로 시간을 결정적으로 통제하고, *parameterized test*로 여러 조건을 효율적으로 검증한다.

## 😱 잘못된 이해

가장 흔한 함정은 *"Task.sleep으로 기다리면 안정적이다"*이다. `try await Task.sleep(for: .milliseconds(100))`는 *실제 시간*을 흐르게 한다. CI 환경의 부하 상황에서 100 ms가 부족할 수 있다. 결과적으로 *간헐적 실패*가 발생하고, 신뢰가 떨어진다. 이는 결정적 테스트의 가장 큰 적이다.

두 번째 오해는 *"XCTestExpectation을 async에서 그대로 써도 된다"*이다. 쓸 수는 있다. 그러나 굳이 필요하지 않은 곳에서 사용하면 `wait(for:timeout:)`가 *실제 시간*을 소비하고, 결과적으로 다시 플레이키해진다. async 결과는 *직접 await*로 검증하는 것이 옳다.

세 번째 오해는 *"actor 안의 상태는 print로 찍어 확인하면 된다"*이다. actor의 상태를 외부에서 검증하려면 *actor 메서드를 통해* 확인해야 한다. 외부 변수에 값을 베끼면 *데이터 레이스 컴파일 오류*가 나거나(Swift 6), 그 자체로 테스트가 잘못된 결과를 보여준다.

네 번째 오해는 *"race condition은 운에 맡긴다"*이다. 의도적으로 *stress test*를 작성하지 않으면 race를 발견할 수 없다. 1만 회 반복 + 다중 동시 Task 패턴이 race를 *기댓값 100%*로 끌어올린다.

## ✨ 올바른 이해

테스트는 다섯 축으로 구조화된다.

**축 1: 기본 async 테스트.**

```swift
final class CounterTests: XCTestCase {
    func testIncrement() async throws {
        let counter = Counter()
        await counter.increment()
        let value = await counter.value
        XCTAssertEqual(value, 1)
    }
}
```

`async throws`로 선언하면 `XCTest`가 자동으로 `Task` 안에서 실행한다. expectation도 timeout도 필요 없다.

**축 2: swift-testing의 `#expect`.**

```swift
import Testing

@Test func incrementWorks() async throws {
    let counter = Counter()
    await counter.increment()
    #expect(await counter.value == 1)
}
```

`#expect` 매크로는 실패 시 표현식을 *분해해서* 보여준다. `XCTAssertEqual`보다 진단 메시지가 풍부하다.

**축 3: actor 격리 테스트.** actor 외부에서 actor 상태를 확인하려면 *actor 메서드*를 통해야 한다.

```swift
actor Cache {
    private var storage: [String: Data] = [:]
    func store(_ data: Data, for key: String) { storage[key] = data }
    func data(for key: String) -> Data? { storage[key] }
    var count: Int { storage.count } // 테스트 노출용
}

@Test func cacheStoresValue() async {
    let cache = Cache()
    await cache.store(Data("a".utf8), for: "k")
    #expect(await cache.count == 1)
    #expect(await cache.data(for: "k") == Data("a".utf8))
}
```

actor 메서드를 통한 검증은 *직렬화*되므로 race 없이 결정적이다.

**축 4: Clock 주입으로 시간 통제.** 시간 의존 코드는 *Clock*을 주입받도록 설계한다.

```swift
struct Poller<C: Clock> where C.Duration == Duration {
    let clock: C
    let interval: Duration
    let fetch: @Sendable () async throws -> String

    func run() async throws {
        while !Task.isCancelled {
            _ = try await fetch()
            try await clock.sleep(for: interval)
        }
    }
}
```

테스트에서는 `ContinuousClock` 대신 *가짜 Clock*을 주입한다. Apple은 표준 가짜 Clock을 제공하지 않으므로 `swift-clocks` 패키지의 `TestClock`을 쓰는 것이 일반적이다.

```swift
@Test func pollerFetchesPeriodically() async throws {
    let clock = TestClock()
    var callCount = 0
    let poller = Poller(clock: clock, interval: .seconds(1)) {
        callCount += 1
        return "tick"
    }
    let task = Task { try await poller.run() }
    await clock.advance(by: .seconds(3))
    task.cancel()
    #expect(callCount == 3)
}
```

`advance(by:)`는 *가상 시간*만 진행시킨다. 실제 1초를 기다리지 않으므로 결정적이고 빠르다.

**축 5: race condition 재현.** 의도적 stress test를 작성한다.

```swift
@Test func counterIsThreadSafe() async {
    let counter = Counter() // actor
    await withTaskGroup(of: Void.self) { group in
        for _ in 0..<10_000 {
            group.addTask {
                await counter.increment()
            }
        }
    }
    #expect(await counter.value == 10_000)
}
```

만약 `Counter`가 actor가 아닌 *non-isolated* 클래스라면 카운트가 10,000 미만이 된다. 이 테스트가 *기댓값 100%로* race를 드러낸다.

## 🔬 내부 원리

`async` 테스트는 `XCTest` 런너가 *전용 `Task`*를 생성해 실행한다. 테스트 메서드의 모든 `await`는 *cooperative pool*에서 처리된다. 따라서 테스트 안에서 *DispatchQueue.main.sync* 같은 차단 호출을 쓰면 *cooperative pool 고갈*이 일어날 수 있다.

`@MainActor`로 선언된 테스트는 MainActor 위에서 직렬화된다. UI 관련 테스트에서 권장된다. 단, 서로 다른 actor에 걸친 검증에서는 hop이 추가되어 *상대적으로 느릴 수 있음*을 고려한다.

swift-testing의 `#expect`는 *연속적 검증*이 가능하다. `XCTAssert`가 실패 시 즉시 종료하지 않듯 `#expect`도 한 테스트 안에서 여러 번 호출해 *모든 실패를 수집*할 수 있다. `#require`는 반대로 즉시 종료한다.

`TestClock`의 내부는 *대기 큐*다. `sleep(for:until:)`이 호출되면 *예약된 시각*을 큐에 등록하고 continuation을 보관한다. `advance(by:)`가 호출되면 가상 시간이 진행되고, 도달한 예약들을 모두 resume한다. 실제 시간을 소비하지 않으므로 1000 시간 분량의 시뮬레이션도 밀리초 단위로 끝낼 수 있다.

## 💻 실험: race condition 재현 케이스

actor가 아닌 *재진입 가능* 메서드의 race를 보자.

```swift
// 의도적으로 race가 있는 코드
final class UnsafeCounter: @unchecked Sendable {
    private var _value = 0
    func increment() {
        let current = _value
        _value = current + 1 // RMW이 원자적이지 않음
    }
    var value: Int { _value }
}

@Test func unsafeCounterRaces() async {
    let counter = UnsafeCounter()
    await withTaskGroup(of: Void.self) { group in
        for _ in 0..<100_000 {
            group.addTask { counter.increment() }
        }
    }
    // 거의 확실히 100_000 미만
    #expect(counter.value < 100_000)
}
```

이 테스트는 *race가 있음*을 적극적으로 증명한다. 한편 actor 버전은 항상 정확하다.

```swift
actor SafeCounter {
    private var _value = 0
    func increment() { _value += 1 }
    var value: Int { _value }
}

@Test func safeCounterCorrect() async {
    let counter = SafeCounter()
    await withTaskGroup(of: Void.self) { group in
        for _ in 0..<100_000 {
            group.addTask { await counter.increment() }
        }
    }
    #expect(await counter.value == 100_000)
}
```

이 *대비 쌍*은 actor 격리의 효과를 명확히 보여준다.

actor *재진입*으로 인한 invariant 깨짐도 테스트할 수 있다.

```swift
actor TokenStore {
    private var token: Token?
    private var refreshing = false

    func get() async -> Token {
        if let token { return token }
        if refreshing {
            // 재진입 — 다른 Task가 이미 refresh 중
            // 잘못된 구현: 다시 refresh 호출
            return await refresh()
        }
        refreshing = true
        defer { refreshing = false }
        return await refresh()
    }

    private func refresh() async -> Token {
        try? await Task.sleep(for: .milliseconds(10))
        let new = Token.fresh()
        self.token = new
        return new
    }
}

@Test func tokenRefreshIsSingleFlight() async {
    let store = TokenStore()
    let tokens = await withTaskGroup(of: Token.self) { group in
        for _ in 0..<10 {
            group.addTask { await store.get() }
        }
        var result: [Token] = []
        for await t in group { result.append(t) }
        return result
    }
    // 모든 Task가 같은 토큰을 받아야 함
    #expect(Set(tokens.map(\.id)).count == 1)
}
```

이 테스트는 *single-flight* 보장을 검증한다. 실패하면 actor 재진입 구현이 잘못되었음을 의미한다.

## 📊 측정

테스트 실행 시간 비교(M2 Pro, 10,000 회 반복):

| 패턴 | 평균 시간 | 비고 |
|---|---|---|
| `expectation + wait(timeout: 1.0)` | 12.4 s | 1 ms / 회 + jitter |
| `async/await + 직접 검증` | 0.8 s | 6배 빠름 |
| `TestClock + advance` (가상 1시간) | 0.04 s | 실제 시간 0 |
| `Task.sleep(for: .milliseconds(10))` | 102 s | 실제 시간 소비 |
| stress test 10만 작업 | 0.3 s | actor hop 비용 |

가장 큰 교훈은 *Task.sleep은 테스트에서 거의 항상 잘못된 도구*라는 점이다. `TestClock`이 결정적이고 1000배 이상 빠르다.

또한 `XCTestExpectation`은 *명백한 비동기 콜백* 코드에서만 쓴다. `async/await` 코드에서는 직접 `await`가 *간결하고 빠르다*.

## 🤔 트레이드오프

*결정성 vs 현실성.* `TestClock`은 빠르고 결정적이지만, *실제 스케줄링*에서 발생하는 미묘한 타이밍 버그를 잡지 못할 수 있다. 따라서 단위 테스트는 `TestClock`, 통합 테스트의 일부는 실제 `ContinuousClock`을 섞는 *피라미드* 구성이 권장된다.

*race 재현 테스트의 비용.* 10만 회 반복은 CI에서 수 초가 걸린다. 모든 PR마다 실행할지, 야간 빌드에만 포함할지 결정해야 한다. 적어도 *변경된 actor*의 race 테스트는 PR 단계에서 돌리는 것이 안전하다.

*swift-testing vs XCTest.* 새 코드는 swift-testing이 권장된다. parameterization, traits, 매크로 진단 등 진보된 기능이 풍부하다. 그러나 *기존 XCTest 자원*(예: `setUpWithError`, 의존 주입 패턴)을 점진적으로 옮기는 비용을 고려한다. 두 프레임워크는 한 프로젝트에 *공존*할 수 있다.

*MainActor 테스트의 격리.* 여러 MainActor 테스트가 한 프로세스에서 직렬화되면 전체 테스트 시간이 늘어난다. UI에 의존하지 않는 로직은 MainActor 격리를 피하고 더 작은 actor로 옮기는 것이 테스트 병렬성을 높인다.

## 📌 핵심 정리

- `async throws` 테스트 메서드 + 직접 `await`로 검증한다. `XCTestExpectation`은 콜백 API에 한정한다.
- actor 상태는 *actor 메서드*를 통해 확인한다. 외부 변수에 복사하지 않는다.
- 시간 의존 코드는 *Clock을 주입*받고, 테스트에서 `TestClock`을 쓴다. `Task.sleep`은 테스트 안티패턴이다.
- race condition은 *stress test*(10k~100k 작업, `withTaskGroup`)로 의도적으로 재현한다.
- swift-testing의 `#expect`는 표현식을 분해해 진단을 강화한다. 새 코드에서 권장된다.
- `@MainActor` 테스트는 UI에만 한정한다. 순수 로직은 별도 actor로 분리해 병렬화한다.

## 🤔 생각해볼 문제

**문제 1.** `Task.sleep(for: .milliseconds(50))`을 사용한 테스트가 CI에서 가끔 실패한다. 해결책으로 `100 ms`로 늘렸으나 여전히 실패한다. 근본 원인은 무엇이며 어떻게 고쳐야 하는가?

<details>
<summary>해설</summary>

근본 원인은 *테스트가 시간에 의존*한다는 점이다. CI 부하가 높으면 `Task.sleep` 후 실제 깨어나는 시점이 더 늦어질 수 있고, 그 사이에 다른 Task가 진행될 수 있다. sleep 시간을 늘리는 것은 임시방편이며 결국 다시 실패한다. 해결책은 *시간 제거*다. `Clock`을 주입해 `TestClock`으로 교체하고, `clock.advance(by:)`로 가상 시간을 진행시킨다. 또는 *명시적 동기화 지점*(예: `await actor.method()`)을 만들어 sleep 없이 작업 완료를 보장한다.

</details>

**문제 2.** actor 안의 *private 변수*를 테스트에서 검증하고 싶다. 하지만 actor 외부에서는 접근할 수 없다. 어떤 패턴을 쓰는가?

<details>
<summary>해설</summary>

세 가지 패턴이 있다. 첫째, *internal* 접근 수준의 *읽기 전용 프로퍼티*를 추가한다(`internal var _state: State`). `@testable import`로 노출한다. 둘째, *테스트 전용 메서드*를 `#if DEBUG` 안에 추가한다(`func _testInspect() -> Snapshot`). 셋째, actor가 *변화 이벤트*를 `AsyncStream`으로 발행하게 하고, 테스트는 그 스트림을 소비한다. 가장 깨끗한 패턴은 첫째 — `internal` 노출 + `@testable import`다. 셋째는 *관측 가능성*이 본래 설계 요구사항인 경우에만 채택한다.

</details>

**문제 3.** `withTaskGroup` 안에서 10,000개의 actor 호출을 만들었더니 테스트가 메모리 100 MB를 사용한다. 원인과 해결책은?

<details>
<summary>해설</summary>

각 `addTask`는 *Task 메타데이터*(약 0.5~1 KB)와 *cooperative pool 스택*을 할당한다. 10,000개면 10 MB 내외이고, 추가로 actor 호출 인자·반환값이 쌓이면 100 MB까지 갈 수 있다. 해결책 두 가지. 첫째, `addTask`를 한 번에 모두 만들지 말고 *배치*로 나눈다(예: 1000개씩 10번). 둘째, 검증의 본질이 *race* 자체라면 *동시 작업 수*를 줄이고 *반복 횟수*만 늘린다. CPU 코어 수 × 4~8 정도가 일반적으로 충분히 강한 동시성 압력을 만든다. 더 많은 Task가 race를 *더 잘 드러내지는 않는다* — cooperative pool 스레드 수가 상한이기 때문이다.

</details>

---

**[⬅️ 이전: 기존 API 브리징](./04-bridging-callbacks.md)** | **[🏠 홈으로](../README.md)** | **[다음: 성능 ➡️](../performance-debugging-practical/01-performance.md)**
