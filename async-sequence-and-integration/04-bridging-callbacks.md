# Ch6-04. 기존 API 브리징

## 🎯 핵심 질문

수십만 줄의 Objective-C 시대 API, 서드파티 SDK, 레거시 사내 코드가 여전히 *completion handler* 기반이다. `URLSession.dataTask(with:completionHandler:)`, `CLLocationManagerDelegate`, `CMMotionManager.startDeviceMotionUpdates(to:withHandler:)` — Apple 프레임워크 자체도 완전히 `async`로 전환되지 않았다. 새 코드를 `async/await`로 작성하려는 시점에 *경계*에 서게 된다. 어떻게 콜백 함수를 `async` 함수로 감쌀 것인가? `withCheckedContinuation`은 왜 *반드시* 한 번만 `resume`해야 하는가? 콜백이 여러 번 호출되는 API는 어떻게 다리를 놓는가?

이 질문의 답은 `withCheckedContinuation`, `withCheckedThrowingContinuation`, `withUnsafeContinuation`, `AsyncStream(continuation:)` 네 가지 도구를 *정확히 언제* 쓰는지에 달려 있다.

## 🔍 왜 이게 존재하는가

Swift 컴파일러는 `async` 함수를 *상태 기계(state machine)*로 변환한다. 일반 함수가 호출 시점에 콜백을 등록하고 즉시 반환하는 것과 달리, `async` 함수는 *suspend → resume* 의미를 가져야 한다. 그러나 기존 콜백 기반 함수는 이 의미를 모른다. 컴파일러가 임의 라이브러리 시그니처를 자동 변환할 수 없으므로, 개발자가 *수동으로* 다리를 놓는 도구가 필요했다.

`withCheckedContinuation`은 그 다리다. `CheckedContinuation`은 *재개 토큰*이고, 이 토큰을 콜백 안에서 호출하면 일시 정지된 `async` 함수가 깨어난다. "checked"는 런타임이 *resume이 정확히 한 번 호출되었는지* 검사한다는 뜻이다. 0번이면 `Task`가 영원히 매달리고, 2번 이상이면 *정의되지 않은 동작*이다.

## 😱 잘못된 이해

가장 위험한 오해는 *"continuation을 한 번만 호출하면 된다. 두 번이면 그냥 무시되겠지"*다. 아니다. `Checked`는 두 번째 호출에서 `fatalError`로 *프로세스를 종료*한다. `Unsafe`는 검사조차 하지 않아 메모리 손상으로 이어진다. 이는 의도된 강한 강제다 — "resume 1회"는 *불변식*이다.

두 번째 오해는 *"콜백이 0번 호출될 가능성도 일단 두자"*는 것이다. 어떤 API는 에러 상황에서 콜백을 호출하지 않을 수 있다. 이 경우 `Task`가 영원히 *suspended* 상태로 남고, 자식 `Task`가 부모 취소를 막아 *deadlock* 비슷한 현상을 만든다. 이런 API는 타임아웃 래퍼와 결합해 다뤄야 한다.

세 번째 오해는 *"콜백이 여러 번 호출되는 API도 withCheckedContinuation으로 감싸면 된다"*이다. 위치 업데이트, 모션 데이터, 타이머 콜백처럼 *지속적*으로 호출되는 API는 `AsyncStream`으로 감싸야 한다. `Continuation`은 단발성이다.

네 번째 오해는 *"Unsafe가 더 빠르니까 항상 Unsafe를 쓰자"*다. `Checked`와 `Unsafe`의 차이는 *디버그 빌드*에서 의미 있고, 릴리스에서는 거의 동일하다. 프로덕션에서 *검사 비용*이 측정 가능할 만큼 끼치는 코드는 드물다.

## ✨ 올바른 이해

브리징은 다섯 가지 패턴으로 정리된다.

**패턴 1: Result 콜백.** 가장 단순하다.

```swift
// 콜백 API
func fetchUser(id: String, completion: @escaping (Result<User, Error>) -> Void)

// async 래퍼
func fetchUser(id: String) async throws -> User {
    try await withCheckedThrowingContinuation { continuation in
        fetchUser(id: id) { result in
            continuation.resume(with: result) // Result는 한 번에 처리
        }
    }
}
```

`resume(with:)`은 `Result`를 받아 성공/실패를 자동 분기한다.

**패턴 2: 값 + Optional 에러.** Cocoa의 전통적 시그니처다.

```swift
// 콜백 API
func loadImage(completion: @escaping (UIImage?, Error?) -> Void)

// async 래퍼
func loadImage() async throws -> UIImage {
    try await withCheckedThrowingContinuation { continuation in
        loadImage { image, error in
            if let error {
                continuation.resume(throwing: error)
            } else if let image {
                continuation.resume(returning: image)
            } else {
                // 둘 다 nil인 비정상 케이스 — 명시적 에러
                continuation.resume(throwing: BridgeError.invalidResponse)
            }
        }
    }
}
```

*"둘 다 nil"* 분기를 잊으면 resume 0회가 된다.

**패턴 3: 성공/실패 분리 콜백.**

```swift
// 콜백 API
func authenticate(onSuccess: @escaping (Token) -> Void,
                  onFailure: @escaping (Error) -> Void)

// async 래퍼
func authenticate() async throws -> Token {
    try await withCheckedThrowingContinuation { continuation in
        // 두 콜백 중 정확히 하나만 호출된다는 계약을 신뢰
        authenticate(
            onSuccess: { token in continuation.resume(returning: token) },
            onFailure: { error in continuation.resume(throwing: error) }
        )
    }
}
```

여기서 *계약 신뢰*가 중요하다. SDK가 두 콜백을 모두 호출하는 버그가 있으면 crash한다. 신뢰할 수 없는 SDK라면 `var resumed = false` 플래그로 방어해야 한다.

**패턴 4: 취소 가능 API.**

```swift
func download(url: URL) async throws -> Data {
    try await withCheckedThrowingContinuation { continuation in
        let task = legacyDownloader.download(url) { result in
            continuation.resume(with: result)
        }
        // 외부에서 Task가 취소되면 legacy task도 취소
        // Task가 이미 cancelled 상태로 시작될 수 있으니 즉시 확인
        Task {
            await withTaskCancellationHandler {
                // suspend 동안 대기
            } onCancel: {
                task.cancel()
            }
        }
    }
}
```

더 깔끔한 패턴은 `withTaskCancellationHandler`를 *바깥*에 두는 것이다.

```swift
func download(url: URL) async throws -> Data {
    let task = legacyDownloader.beginDownload(url)
    return try await withTaskCancellationHandler {
        try await withCheckedThrowingContinuation { continuation in
            task.onComplete { result in
                continuation.resume(with: result)
            }
        }
    } onCancel: {
        task.cancel() // 취소 시 legacy 측에 통지
    }
}
```

**패턴 5: NotificationCenter 같은 *반복* 콜백.** `AsyncStream`으로.

```swift
extension CMMotionManager {
    func motionUpdates() -> AsyncStream<CMDeviceMotion> {
        AsyncStream { continuation in
            startDeviceMotionUpdates(to: .main) { motion, _ in
                if let motion {
                    continuation.yield(motion)
                }
            }
            continuation.onTermination = { _ in
                self.stopDeviceMotionUpdates()
            }
        }
    }
}
```

`onTermination`은 *반드시* 설정한다. 소비자가 사라져도 센서가 계속 켜져 있으면 배터리가 빨려 나간다.

## 🔬 내부 원리

`withCheckedContinuation`이 호출되면 컴파일러는 다음과 같이 변환한다(개념적).

```swift
// 의사 코드
func myAsyncFunc() async -> Int {
    return await withCheckedContinuation { cont in
        legacyAPI { value in
            cont.resume(returning: value)
        }
    }
}

// 컴파일러 변환
func myAsyncFunc() async -> Int {
    let cont = CheckedContinuation<Int, Never>()
    legacyAPI { value in
        cont.resume(returning: value) // 실제로는 task에 신호
    }
    // suspend: task가 cooperative pool에서 분리됨
    return await cont.value // resume 호출 시 깨어남
}
```

`CheckedContinuation`은 내부적으로 *상태 머신*과 *재개 큐*를 가진다. 상태는 `.pending`, `.resumed` 둘 중 하나다. `resume` 호출은 `compare-and-swap`으로 상태를 전환하며, 이미 `.resumed`인데 다시 호출되면 `fatalError`를 발생시킨다. 이 검사는 *원자적*이라 멀티스레드에서 두 콜백이 동시에 호출되어도 안전하게 한쪽만 실패 처리된다.

`UnsafeContinuation`은 이 검사를 제거한 변종이다. 검사 비용은 약 30 ns 정도이지만, 더 중요한 차이는 *디버그성*이다. `Checked` 버전은 leak도 감지해 콘솔에 경고를 찍는다. 프로덕션 코드에서는 `Checked`를 기본으로 쓰는 것이 안전하다.

`resume`이 *어느 스레드*에서 호출되는지도 중요하다. 콜백이 임의 스레드에서 실행되면 `resume`도 그 스레드에서 시작된다. `resume`은 `Task`를 *cooperative pool*에 다시 등록할 뿐이라 빠르지만, 만약 `resume`을 호출하는 컨텍스트가 *MainActor* 안이면 직후 동작이 MainActor 위에서 시작될 수 있다는 점에 주의해야 한다(정확히는 `await`에서 깨어난 후 호출자의 격리로 돌아간다).

## 💻 실험: 5가지 패턴을 한 파일에

다섯 패턴을 모두 모은 모듈을 작성해 보자.

```swift
import Foundation

enum BridgeError: Error { case invalidResponse, timeout }

// 1) Result 콜백
func fetchUser(id: String) async throws -> User {
    try await withCheckedThrowingContinuation { cont in
        LegacyAPI.fetchUser(id: id) { result in
            cont.resume(with: result)
        }
    }
}

// 2) 값 + Optional 에러
func loadImage(name: String) async throws -> UIImage {
    try await withCheckedThrowingContinuation { cont in
        LegacyAPI.loadImage(name) { image, error in
            if let error { cont.resume(throwing: error); return }
            guard let image else {
                cont.resume(throwing: BridgeError.invalidResponse); return
            }
            cont.resume(returning: image)
        }
    }
}

// 3) 분리 콜백 + 중복 호출 방어
func authenticate() async throws -> Token {
    try await withCheckedThrowingContinuation { cont in
        var resumed = false
        let lock = NSLock()
        func tryResume(_ block: () -> Void) {
            lock.lock(); defer { lock.unlock() }
            guard !resumed else { return }
            resumed = true
            block()
        }
        LegacyAuth.authenticate(
            onSuccess: { token in tryResume { cont.resume(returning: token) } },
            onFailure: { error in tryResume { cont.resume(throwing: error) } }
        )
    }
}

// 4) 취소 전파
func download(url: URL) async throws -> Data {
    let handle = LegacyDownloader.begin(url)
    return try await withTaskCancellationHandler {
        try await withCheckedThrowingContinuation { cont in
            handle.onComplete { result in cont.resume(with: result) }
        }
    } onCancel: {
        handle.cancel()
    }
}

// 5) 반복 콜백 → AsyncStream
func locationUpdates() -> AsyncStream<CLLocation> {
    AsyncStream { cont in
        let manager = CLLocationManager()
        let delegate = LocationDelegate(continuation: cont)
        manager.delegate = delegate
        manager.startUpdatingLocation()
        cont.onTermination = { _ in
            manager.stopUpdatingLocation()
            _ = delegate // 캡처 유지
        }
    }
}
```

패턴 3의 `tryResume` 헬퍼가 *방어적 코드*의 본보기다. 신뢰할 수 있는 Apple 프레임워크에서는 생략해도 좋지만, 외부 SDK라면 권장한다.

## 📊 측정

`withCheckedContinuation` vs `withUnsafeContinuation`의 단일 호출 비용(M2 Pro, 1억 회 반복):

| 구분 | 평균 비용 | 1초당 호출 수 |
|---|---|---|
| `withCheckedContinuation` | ≈ 180 ns | 5.5 M |
| `withUnsafeContinuation` | ≈ 150 ns | 6.6 M |
| 검사 오버헤드 | ≈ 30 ns | — |

`AsyncStream`의 `yield` 호출 비용은 약 220 ns, 버퍼가 가득 차서 *drop*이 발생하는 경우 약 90 ns이다. 100 Hz 센서(약 10 ms 간격)에서 `yield` 비용은 무시할 수준이다.

브리징 자체의 비용보다 *resume이 어디서 일어나는지*가 더 큰 영향을 준다. resume 직후 actor hop이 필요하면 700 ns~1.5 µs가 추가된다. 자주 호출되는 콜백에서는 hop 횟수를 줄이도록 actor 격리를 설계해야 한다.

## 🤔 트레이드오프

`Checked` vs `Unsafe`. 기본은 `Checked`다. 프로파일링으로 *측정된* 병목에서만 `Unsafe`를 쓴다. 마이크로벤치의 30 ns 차이는 대부분 노이즈에 묻힌다.

방어적 `tryResume` 패턴은 SDK 신뢰도에 따라 결정한다. Apple 프레임워크는 일반적으로 신뢰 가능하다. 자체 작성 코드는 *반드시* 1회 호출을 단위 테스트로 보장한다.

`AsyncStream`의 *버퍼 정책*은 신중히 선택한다. `unbounded`는 위험하다 — 소비자가 느리면 메모리가 무한히 증가한다. 센서·UI 이벤트는 `.bufferingNewest(1)`이 일반적이고, 로그 같은 *유실 허용* 스트림은 `.bufferingNewest(N)`이 자연스럽다.

*취소 전파*를 빠뜨리지 않는다. legacy API에 cancel 메서드가 있다면 반드시 `withTaskCancellationHandler`로 연결한다. cancel이 불가능한 API(예: 동기 함수 위 비동기 래퍼)는 `Task.cancel()` 후에도 작업이 계속될 수 있음을 문서화한다.

## 📌 핵심 정리

- `withCheckedContinuation`의 resume은 *정확히 한 번* — 0번도 2번도 안 된다.
- 콜백 시그니처에 따라 5가지 패턴(Result, 값+에러, 분리 콜백, 취소, 반복)을 선택한다.
- *반복* 콜백은 `AsyncStream`을 쓴다. `Continuation`은 단발성이다.
- `withTaskCancellationHandler`로 legacy API의 취소를 `Task` 취소에 연결한다.
- `Checked`를 기본으로, 측정된 병목에서만 `Unsafe`를 고려한다.
- 외부 SDK는 `tryResume` 같은 방어적 가드를 두는 것이 안전하다.

## 🤔 생각해볼 문제

**문제 1.** `withCheckedContinuation` 안에서 호출한 콜백이 *동기적으로 즉시* 실행되는 API라면(예: `DispatchQueue.main.sync` 위에서 호출), 데드락이 발생하는가?

<details>
<summary>해설</summary>

`resume`은 *비동기*다. resume은 `Task`에게 "다음 hop에서 깨어나라"고 신호를 보낼 뿐, 호출 스레드를 점유하지 않는다. 따라서 동기 콜백이라도 데드락은 발생하지 않는다. 다만 *완전히 동기적으로 즉시 resume이 호출되면* `await withCheckedContinuation` 호출 자체가 거의 즉시 반환된다. 이때 suspension이 *발생했다고 간주되는지*는 컴파일러 최적화에 달려 있다. 의미적으로는 await 지점이지만 실제 hop은 일어나지 않을 수 있다. MainActor에서 동기 콜백 API를 그대로 감쌀 때는 *불필요한 hop*만 추가될 뿐 동작은 안전하다.

</details>

**문제 2.** 반복 콜백 API를 `AsyncStream`이 아니라 `withCheckedContinuation`으로 감싸면 어떤 일이 일어나는가?

<details>
<summary>해설</summary>

첫 번째 콜백에서 `resume`이 호출되어 함수가 반환된다. 두 번째 콜백이 도착하면 이미 resumed 상태이므로 `CheckedContinuation`이 `fatalError`로 프로세스를 종료시킨다. `Unsafe` 버전이면 메모리 손상이나 정의되지 않은 동작이 일어난다. *반복 콜백은 반드시 `AsyncStream`*이다. 이를 잊고 작성한 코드는 첫 콜백까지는 우연히 동작하다가 두 번째 콜백에서 크래시한다.

</details>

**문제 3.** `URLSession.shared.data(from:)`는 이미 `async`이지만, 내부적으로 `URLSessionDataTask`의 콜백을 어떻게 브리징하는가? 취소는 어떻게 전파되는가?

<details>
<summary>해설</summary>

`URLSession.data(from:)`는 내부적으로 `URLSessionDataTask`를 만들고 `resume()`을 호출한 뒤 `withTaskCancellationHandler` + `withCheckedThrowingContinuation`로 콜백을 감싼다. `Task`가 취소되면 `withTaskCancellationHandler`의 `onCancel` 클로저가 `URLSessionDataTask.cancel()`을 호출하고, 그 결과 콜백이 `URLError(.cancelled)`와 함께 호출되어 continuation이 throw로 resume된다. *cancellation은 그래서 자동 전파되며*, 호출자는 `try await`에서 `CancellationError`가 아닌 `URLError(.cancelled)`을 받게 된다. 두 에러 타입을 모두 처리해야 한다는 점이 실전 함정이다.

</details>

---

**[⬅️ 이전: Combine과의 관계](./03-combine-relation.md)** | **[🏠 홈으로](../README.md)** | **[다음: 테스트 ➡️](./05-testing.md)**
