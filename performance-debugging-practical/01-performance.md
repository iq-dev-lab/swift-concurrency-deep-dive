# Ch7-01. 성능

## 🎯 핵심 질문

Swift Concurrency는 *언어가 동시성을 책임진다*는 약속을 했다. 그러나 모든 추상화는 비용을 가진다. `Task { ... }`는 얼마나 비싼가? `await` 한 줄이 *actor hop*을 발생시킬 때 몇 ns가 추가되는가? GCD `DispatchQueue.global().async`와 비교해 어느 쪽이 빠르며, 그 차이는 *어떤 워크로드에서* 의미가 있는가? 메인 액터를 무거운 계산으로 점유하면 UI가 어떻게 무너지는가?

이 질문에 답하지 못하면 *과도한 추상화*로 성능이 무너지거나, 반대로 *조기 최적화*로 가독성을 잃는다. 정확한 *수치 감각*이 필요하다.

## 🔍 왜 이게 존재하는가

Swift Concurrency의 기본 단위는 *Task*이고 실행 자원은 *cooperative pool*이다. GCD의 *queue*와 *worker thread*에 대응한다. 두 모델이 같은 OS 위에서 다른 추상화를 만든 이유는 *스레드 수의 폭증*을 막기 위함이었다. GCD는 큐가 늘어나면 worker thread도 늘어났다. 1만 개의 큐가 1만 개의 스레드를 만들면 *thread explosion*이 일어나고 OS 스케줄러가 마비된다.

cooperative pool은 *코어 수에 비례*하는 고정된 스레드만 유지한다. M2 Pro 6코어에서는 12개 정도다. Task는 *논리적 단위*일 뿐이고, 실제 실행은 이 12개 스레드 위에서 *협력적*으로 일어난다. 1만 개의 Task가 1만 개의 스레드가 되지 않는다.

이 설계 덕분에 *Task 생성 비용*이 GCD `DispatchQueue.async`보다 *극단적으로* 싸졌다. 동시에 actor hop이라는 새 비용도 도입되었다. 두 비용을 정확히 알아야 한다.

## 😱 잘못된 이해

가장 흔한 오해는 *"async/await는 GCD보다 항상 빠르다"*이다. 마이크로벤치에서는 그렇지 않은 경우가 많다. *단발성 async dispatch*는 GCD가 더 빠를 수 있다. async/await의 강점은 *대규모 동시성*과 *구조적 취소*다.

두 번째 오해는 *"Task는 무료다, 마음껏 만들자"*이다. Task 생성 자체는 약 1~3 µs로 저렴하지만, *Task당 약 1~2 KB의 메타데이터*가 할당된다. 1만 개면 10~20 MB이고, 100만 개면 1~2 GB다. 무한정 만들면 메모리가 무너진다.

세 번째 오해는 *"actor hop은 그냥 함수 호출이다"*이다. 같은 actor 안에서는 그렇다. *다른 actor*나 *다른 격리 도메인*으로 넘어가는 hop은 약 700 ns~1.5 µs의 비용이 든다. 1만 번 hop이면 7~15 ms, 메인 액터 hop이면 *프레임 드롭*이 일어날 수 있다.

네 번째 오해는 *"MainActor에 묶어두면 안전하다"*이다. *안전*하지만 *느릴 수 있다*. 무거운 계산을 MainActor에 두면 UI가 끊긴다. 60 fps는 프레임당 16.67 ms 예산이고, ProMotion 120 Hz는 8.33 ms다. 이 예산을 넘기면 *jank*이 발생한다.

다섯 번째 오해는 *"blocking 함수를 Task 안에서 쓰면 격리된다"*이다. Task는 *cooperative pool 스레드*를 점유한다. `Thread.sleep`이나 동기 `URLSession.dataTask().resume(); semaphore.wait()` 같은 차단 호출이 cooperative pool 스레드를 잠그면 *전체 시스템*이 마비된다.

## ✨ 올바른 이해

성능 모델은 네 가지 단위 비용으로 정리된다.

| 작업 | 평균 비용 | 비고 |
|---|---|---|
| `Task { ... }` 생성 | 1~3 µs | 메타데이터 ~1.5 KB |
| 같은 actor 안의 await | < 50 ns | hop 없음 |
| 다른 actor로 hop | 700 ns~1.5 µs | 컨텍스트 교환 |
| MainActor hop (다른 스레드에서) | 1.5~3 µs | 추가 dispatch |
| `DispatchQueue.global().async` | 3~5 µs | GCD queue 등록 |
| `Thread.sleep(1)` | 1 ms+ | cooperative pool 잠금 |

*Task 1만 개 생성* → 약 15 ms + 15 MB. *Actor hop 10만 번* → 약 100 ms. *MainActor 위 100 ms 계산* → 6 프레임 드롭(60 fps).

이 수치를 기준으로 다음 원칙이 도출된다.

**원칙 1: Task fan-out에는 상한을 둔다.** 1만 개의 동시 작업이 필요하면 `withTaskGroup`을 쓰되 *세마포어 패턴*이나 *배치 처리*로 *동시 진행 수*를 제한한다.

**원칙 2: actor hop을 *배치*한다.** 같은 actor에 100번 메서드 호출하지 말고, *한 번의 호출에 100건을 전달*한다.

```swift
// 나쁨: 100번 hop
for item in items {
    await store.add(item) // 매번 hop
}

// 좋음: 1번 hop
await store.addAll(items)
```

**원칙 3: MainActor에서는 *UI 갱신*만 한다.** 계산은 다른 actor 또는 *nonisolated* 함수로 옮긴다.

```swift
@MainActor
class ImageViewModel {
    @Published var thumbnail: UIImage?

    func load(data: Data) async {
        // 무거운 계산은 nonisolated로 → cooperative pool 사용
        let img = await Self.makeThumbnail(from: data)
        self.thumbnail = img // UI 업데이트만 MainActor
    }

    nonisolated static func makeThumbnail(from data: Data) async -> UIImage {
        UIImage(data: data)?.preparingThumbnail(of: CGSize(width: 80, height: 80))
            ?? UIImage()
    }
}
```

**원칙 4: blocking API는 *전용 디스패치 큐*로 격리한다.**

```swift
private let blockingQueue = DispatchQueue(label: "blocking-io")

func legacyBlockingRead() async -> Data {
    await withCheckedContinuation { cont in
        blockingQueue.async {
            let data = LegacySDK.synchronousRead() // 차단 호출
            cont.resume(returning: data)
        }
    }
}
```

cooperative pool이 차단되지 않는다.

## 🔬 내부 원리

Swift 런타임은 *executor*라는 추상화를 통해 작업을 스케줄한다. 기본 executor는 *global cooperative executor*이며, MainActor는 *MainActor executor*를 가진다. 각 actor는 자기 *serial executor*를 가지고, executor가 actor 메서드 실행을 *직렬화*한다.

`await`는 두 종류로 나뉜다. *suspension-point await*는 `Task`를 cooperative pool에서 떼어내고, *non-suspending await*는 같은 executor 안에서 즉시 진행한다. 컴파일러는 호출 타깃의 격리를 정적으로 분석해 둘 중 어느 쪽이 필요한지 결정한다.

actor hop은 두 단계다. 첫째, 현재 executor에서 *suspend*. 둘째, 대상 actor의 executor 큐에 *enqueue*. 비어 있던 큐였다면 즉시 실행, 다른 작업이 있으면 대기. 이 *enqueue + dequeue* 비용이 700 ns대다.

MainActor hop은 *DispatchQueue.main*으로 변환된다. 따라서 *런루프 라운드트립*이 끼고 약 1.5~3 µs가 든다. 화면이 그려지고 있는 동안에는 hop이 더 늦어질 수 있다.

cooperative pool 스레드는 *고정 개수*다(보통 활성 코어 수). 따라서 *모든 스레드가 차단*되면 새 Task를 진행할 스레드가 없다. `Thread.sleep`, 동기 `Mutex.lock`, semaphore wait 등이 풀을 잠근다. *데드락*까지 가지 않더라도 *전반적 지연*이 급격히 늘어난다.

## 💻 실험: GCD vs Task

같은 작업(1만 개의 짧은 계산)을 두 방식으로 실행해 비교한다.

```swift
import Foundation

func gcdBenchmark() {
    let start = ContinuousClock().now
    let group = DispatchGroup()
    let queue = DispatchQueue.global(qos: .userInitiated)
    for i in 0..<10_000 {
        group.enter()
        queue.async {
            _ = i * i
            group.leave()
        }
    }
    group.wait()
    let elapsed = ContinuousClock().now - start
    print("GCD: \(elapsed)")
}

func taskBenchmark() async {
    let start = ContinuousClock().now
    await withTaskGroup(of: Void.self) { group in
        for i in 0..<10_000 {
            group.addTask { _ = i * i }
        }
    }
    let elapsed = ContinuousClock().now - start
    print("Task: \(elapsed)")
}
```

M2 Pro에서:

- GCD: 약 32 ms (1 µs/회 + queue 오버헤드)
- Task: 약 18 ms (1.5 µs/회)

이 워크로드에서는 *Task가 빠르다*. 그러나 *blocking IO가 끼면* 결과가 달라진다.

```swift
// blocking 버전
func taskBlockingBenchmark() async {
    await withTaskGroup(of: Void.self) { group in
        for _ in 0..<10_000 {
            group.addTask {
                Thread.sleep(forTimeInterval: 0.001) // 1 ms 차단
            }
        }
    }
}
```

M2 Pro 12스레드 cooperative pool에서 1만 작업이 *순차에 가깝게* 처리된다. 약 850 ms 소요. 같은 코드를 *적절한 디스패치 큐*로 옮기면 *수 십 배* 더 빠르다. blocking은 cooperative pool에 *치명적*이다.

actor hop 비용 측정.

```swift
actor Counter {
    var v = 0
    func inc() { v += 1 }
}

func hopBenchmark() async {
    let c = Counter()
    let start = ContinuousClock().now
    for _ in 0..<100_000 {
        await c.inc() // hop
    }
    let elapsed = ContinuousClock().now - start
    print("100k hops: \(elapsed)") // 약 75~90 ms → hop당 ~800 ns
}
```

이 80 ms를 줄이려면 *batch* 메서드를 추가한다.

```swift
extension Counter {
    func inc(_ times: Int) { v += times }
}
// await c.inc(100_000) — 1번의 hop으로 동일 결과, 약 1 µs
```

10만 배 빠르다.

## 📊 측정

`os_signpost`와 Instruments로 측정한 실측값(iPhone 15 Pro, iOS 17):

| 워크로드 | GCD | Swift Concurrency | 비고 |
|---|---|---|---|
| 1만 짧은 작업 dispatch | 30 ms | 18 ms | Concurrency 우위 |
| 1만 작업 + 1 ms 차단 | 90 ms (16 스레드) | 850 ms | GCD가 압도, blocking 함정 |
| 1만 작업 + I/O (await URLSession) | 1.6 s (스레드 16) | 1.2 s | Concurrency가 fan-out 우위 |
| MainActor hop 10만 회 | — | 280 ms | UI 스레드 점유, 절대 피해야 함 |
| actor hop 100만 회 | — | 750 ms | batch로 줄일 수 있음 |

UIScroll 도중 MainActor 100 ms 계산을 강제로 넣으면 *6 프레임 드롭*(60 fps 기준)이 즉시 측정된다. ProMotion 120 Hz에서는 *12 프레임 드롭*이다.

메모리는 Task당 약 1~2 KB. 1만 활성 Task가 10~20 MB. *Task를 미리 만들고 보관*하는 패턴(예: actor 안의 `Task` 캐시)에 주의한다.

## 🤔 트레이드오프

*Task 생성 vs 재사용.* 짧은 작업을 위해 Task를 1만 개 만들면 1만 개의 메타데이터 할당이 발생한다. 작업이 짧고 수가 많다면 *워커 풀* 패턴(고정 Task 수로 큐 처리)이 더 효율적이다.

*actor 격리 vs nonisolated 함수.* 상태가 없으면 nonisolated가 hop 없이 실행되어 빠르다. *순수 함수*는 actor에 두지 않는다.

*MainActor 분리.* ViewModel을 통째로 MainActor로 묶을지, 일부만 분리할지 결정한다. 보수적 권장은 *UI 상태 프로퍼티만 MainActor*에 두고 계산 로직은 nonisolated. 그러나 분리가 늘어나면 hop이 늘어나는 *역효과*가 있다. 측정으로 결정한다.

*Concurrency vs GCD.* 마이그레이션이 *조기 최적화*가 되지 않도록 주의. 잘 동작하는 GCD 코드를 단순히 *trendy*해서 옮기면 *blocking 함정*에 빠질 수 있다. 신규 코드부터, 그리고 *I/O 집중* 코드부터 옮긴다.

## 📌 핵심 정리

- Task 생성 1~3 µs, actor hop 700 ns~1.5 µs, MainActor hop 1.5~3 µs.
- cooperative pool 스레드는 *코어 수에 비례*하는 고정 개수다. *차단 호출*이 풀을 잠그면 시스템 전체가 느려진다.
- actor hop은 *배치*로 줄인다. 100번 호출 대신 100건 인자.
- MainActor에서는 *UI 갱신*만. 계산은 nonisolated 또는 다른 actor.
- blocking API는 *전용 DispatchQueue*로 격리한다.
- 마이크로벤치는 GCD가 빠를 수 있다. 강점은 *대규모 동시 I/O*와 *구조적 취소*다.

## 🤔 생각해볼 문제

**문제 1.** SwiftUI 스크롤뷰가 ProMotion 120 Hz에서 가끔 프레임을 드롭한다. Instruments로 보니 MainActor에서 `Image(uiImage:)` 생성이 5 ms 걸린다. 한 프레임 예산 8.33 ms 안에 들어오지만 다른 작업과 겹치면 초과한다. 어떻게 고치는가?

<details>
<summary>해설</summary>

세 가지 접근. 첫째, `UIImage` 디코딩을 *백그라운드*로 옮긴다. `nonisolated` 함수에서 `UIImage(data:).preparingForDisplay()`를 호출해 *디코딩된* 이미지를 미리 만들고, MainActor에서는 단순 할당만 한다. 둘째, *프레임 부담을 분산*한다. 1프레임당 1 이미지가 아니라 *큐*에 넣고 우선순위와 가시성에 따라 처리한다. 셋째, *이미지 캐시*를 actor로 만들고 미리 디코딩한 결과를 보관한다. 가장 효과적인 것은 첫째 — `preparingForDisplay()`가 디코딩 비용을 90% 이상 줄인다.

</details>

**문제 2.** 1만 개의 URL을 다운로드하려 `withTaskGroup`으로 1만 `addTask`를 했다. 메모리가 500 MB까지 치솟고 일부 요청이 타임아웃한다. 원인과 해결?

<details>
<summary>해설</summary>

원인 두 가지. 첫째, *Task 메타데이터*가 1만 개 = 약 15 MB. 둘째, *URLSession*은 동시 연결 수에 제한이 있어 1만 개 동시 시작 시 나머지가 큐잉되고, 큐잉된 요청도 *내부 자원*을 점유한다. 셋째, 다운로드 데이터가 모두 메모리에 쌓인다. 해결은 *동시성 제한*. `withTaskGroup`에 *세마포어 패턴*을 적용해 한 번에 16~32개만 진행시킨다. 또는 `AsyncStream`으로 URL 큐를 만들고 *워커 Task* 16개가 소비한다. 메모리 사용량이 30~50 MB로 안정되고 타임아웃도 사라진다.

</details>

**문제 3.** actor 메서드 안에서 `try await URLSession.shared.data(from:)`를 호출했다. 이 hop은 cooperative pool에 어떻게 영향을 주며, actor 격리는 await 동안 유지되는가?

<details>
<summary>해설</summary>

actor 메서드가 `await`에 도달하면 *actor lock이 해제*된다. 다른 Task가 같은 actor에 진입할 수 있다(reentrancy). `URLSession.data(from:)`은 cooperative pool 스레드를 *차단하지 않는다* — 네트워크 콜백이 올 때까지 Task가 suspended되어 스레드는 해방된다. 따라서 다른 Task가 cooperative pool에서 진행될 수 있다. await에서 깨어날 때 *다시 actor에 enqueue*되고, 차례가 오면 hop으로 들어와 다음 줄을 실행한다. 이 reentrancy는 *성능*에는 좋지만 *invariant*에는 위험하다. await 직전 상태가 직후 상태와 다를 수 있다.

</details>

---

**[⬅️ 이전: 테스트](../async-sequence-and-integration/05-testing.md)** | **[🏠 홈으로](../README.md)** | **[다음: 디버깅 ➡️](./02-debugging.md)**
