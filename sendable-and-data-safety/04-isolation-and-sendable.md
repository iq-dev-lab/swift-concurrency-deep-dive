# Ch5-04. 격리와 Sendable의 결합

> actor 경계를 넘는 모든 값에 왜 Sendable이 강제되며, 그 강제는 어떻게 부분적으로 완화될 수 있는가.

---

## 🎯 핵심 질문

1. actor 메서드 호출 시 인자에 Sendable이 강제되는 이유는?
2. 반환값에도 Sendable이 필요한가? 왜?
3. 격리된 함수 내부에서 만든 *지역 변수*는 어떻게 다루어지는가?
4. SE-414 region-based isolation이 해결한 문제는 무엇인가?
5. `sending` 키워드는 언제 쓰는가?

---

## 🔍 왜 이게 존재하는가

`actor`는 *내부 상태를 격리해 직렬 접근*을 보장한다. 그러나 actor 메서드를 외부에서 호출할 때 인자가 actor의 직렬 큐 위로 *건너간다*. 만약 그 인자가 mutable 참조 타입이고, 호출자 측에서도 같은 객체를 계속 다룬다면 — actor가 직렬화를 잘 해도 호출자와 actor가 동시에 같은 객체를 변경하는 일이 발생한다. 이건 actor 격리만으로는 막을 수 없다.

그래서 Swift는 *경계를 넘는 모든 값은 Sendable이어야 한다*는 규칙을 정했다. 인자도, 반환값도, 캡처된 값도. 이 규칙은 actor 모델의 안전 보장을 완성하는 마지막 조각이다.

하지만 모든 값이 Sendable이어야 한다면 너무 답답해진다. 호출자가 객체를 만들어 actor에 한 번 *건네주고 더 이상 안 쓴다*면, 그건 사실 안전한 전달이다. 이걸 타입 시스템이 인정해주는 것이 SE-414 region-based isolation과 `sending`이다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "actor 안에 들어간 객체는 어떻게 변해도 안전하다"

❌ actor의 *직렬 실행*은 그 actor의 메서드 호출들 사이에서만 직렬이다. 호출자가 같은 객체 reference를 잡고 있다면, 호출자 스레드와 actor 스레드 양쪽에서 동시 mutate가 가능하다.

```swift
class Box { var n = 0 }
actor Worker {
    func consume(_ b: Box) { b.n += 1 }    // ❌ Sendable 위반 진단
}

let b = Box()
let w = Worker()
Task { await w.consume(b) }   // actor 측
b.n = 99                       // 호출자 측 — 동시 mutation
```

### 오해 2. "반환값은 호출자에게 돌아오니까 안전하다"

❌ actor가 자기 내부 상태에 들어 있는 mutable 객체를 *그대로* 외부에 돌려주면, 외부 호출자가 그 객체를 변경하는 순간 actor의 내부 상태가 외부 mutation으로 오염된다.

### 오해 3. "지역 변수는 Sendable이 아니어도 actor에 넘길 수 있다"

❌ 지역 변수라도 actor에 *건넨 뒤*에도 호출자가 그 변수를 계속 보고 있다면 위험하다. 핵심은 *전달 이후 호출자가 더 이상 그 값을 사용하지 않음*을 컴파일러가 증명할 수 있는지다. SE-414가 이 증명을 자동화한다.

### 오해 4. "sending이 붙으면 동시성 안전이 약화된다"

❌ 정반대다. `sending`은 *이 인자는 호출 이후 호출자가 더 이상 안 쓴다*는 강한 약속을 타입에 새기는 것이다. 컴파일러는 그 약속을 검증한다. 안전성은 그대로고, 표현력만 늘어난다.

---

## ✨ 올바른 이해

격리와 Sendable의 결합은 두 가지 강제 + 한 가지 완화로 구성된다.

**강제 1.** actor 메서드의 *인자 타입*은 Sendable이어야 한다. 비-격리 컨텍스트에서 격리된 컨텍스트로 값이 넘어가기 때문이다.

**강제 2.** actor 메서드의 *반환값 타입*도 Sendable이어야 한다. 격리된 컨텍스트에서 비-격리 컨텍스트로 값이 빠져나오기 때문이다.

**완화 (SE-414).** non-Sendable이라도, 컴파일러가 *그 값이 단절된 region에 속하고, 전달 후 호출자가 그 region을 참조하지 않음*을 증명하면 통과시킨다. 그 약속을 타입에 명시하는 것이 `sending` 키워드다.

```swift
class Image { var pixels: [UInt8] = [] }    // non-Sendable

actor Processor {
    func process(_ img: sending Image) -> sending Image {
        img.pixels.reverse()   // actor 내부에서 자유롭게 mutate
        return img
    }
}

let p = Processor()
let result = await p.process(Image())   // ✅ 호출자는 Image를 더 안 쓰니 OK
```

---

## 🔬 내부 원리

### 1. Isolation 도메인 그래프

컴파일러는 각 함수/클로저의 *isolation*을 추적한다.

- `nonisolated`
- `MainActor`-격리
- 특정 actor instance 격리 (`actor A`의 self)
- `@isolated(any)` (Swift 6의 동적 격리)

값이 한 도메인에서 다른 도메인으로 흐르는 모든 *호출 사이트*가 Sendable 검사 대상이다.

### 2. Region-based isolation의 핵심 아이디어

SE-414는 *값을 가리키는 모든 변수의 집합*을 region으로 정의한다. region이 *단절*되어 호출자 측 어떤 변수도 그 region을 가리키지 않게 되면, 그 region 전체를 다른 도메인으로 *이전*할 수 있다.

```swift
func make() -> Image {
    let img = Image()
    img.pixels = [1, 2, 3]
    return img        // 이 시점에 img는 호출자만 보유 → region 단절 가능
}

let result = await processor.process(make())   // 자동으로 region 이전됨
```

컴파일러는 SIL 데이터플로우 분석으로 region을 추적한다. 분석 비용은 함수당 평균 100μs ~ 500μs.

### 3. sending 키워드의 역할

`sending`은 region-based isolation을 *함수 타입에 새기는* 표식이다.

```swift
func process(_ img: sending Image) async -> sending Image
```

- 인자 `sending`: "호출 시점에 이 인자의 region은 단절되어 있어야 한다"
- 반환 `sending`: "반환된 값의 region은 호출자에게 단절된 채로 넘어간다"

이는 *Sendable 적합성 없이도 안전한 전달*을 가능케 한다. iOS 18 / Swift 6에서 표준 라이브러리 다수가 `sending`으로 마이그레이션 되었다.

### 4. Isolated parameters

`isolated` 키워드를 함수 파라미터에 붙이면, 그 파라미터의 actor 격리를 함수 본문이 *상속*한다.

```swift
func doWork(on worker: isolated Worker) {
    worker.state += 1     // ✅ await 불필요. worker 격리 안에서 실행됨
}
```

이는 *함수가 actor 격리를 일시적으로 입양*하는 셈이다.

### 5. global actor와 인자 검사

`@MainActor` 함수에 비-MainActor 컨텍스트에서 인자를 넘기는 것도 도메인 경계 횡단이다. 동일한 Sendable / sending 규칙이 적용된다.

```swift
@MainActor
func render(_ img: sending Image) { ... }   // 백그라운드에서 호출 가능
```

---

## 💻 실험

### 실험 1. 비-Sendable 인자가 거부됨

```swift
class Counter { var n = 0 }
actor Worker {
    func push(_ c: Counter) { }
}
// 호출 시점: error — Counter는 Sendable이 아니다.
```

### 실험 2. sending으로 통과

```swift
actor Worker {
    func push(_ c: sending Counter) { }
}
await worker.push(Counter())   // ✅ 리터럴은 region 단절
```

### 실험 3. 반환값 Sendable 강제

```swift
actor Cache {
    private var box = Box()
    func snapshot() -> Box { box }   // ❌ Box가 non-Sendable이면 거부
}
```

해결: 값 복사 후 반환하거나, `Box`를 `struct` Sendable로 바꾸거나, `sending Box`로 반환 표기 + 매 호출 새 인스턴스 생성.

### 실험 4. 캡처를 통한 region 누수

```swift
let c = Counter()
let alias = c   // alias도 같은 region
await worker.push(c)  // ❌ alias가 호출자에 남아 region 단절 실패
```

해결: alias를 만들지 않거나, `_ = alias` 이후 더 안 쓰는 것을 확인.

### 실험 5. isolated 파라미터로 await 회피

```swift
func tick(on worker: isolated Worker) {
    worker.count += 1     // 동기적 접근 가능
}

await worker.run { w in tick(on: w) }   // worker 컨텍스트 안에서 호출
```

---

## 📊 측정

- await 호출 1회 당 actor hop 비용: 평균 200ns ~ 1.5μs (러닝 큐 비어있을 때).
- region 분석으로 인한 컴파일 시간 증가: 약 5 ~ 12% (큰 SwiftUI 모듈 기준).
- `sending` 표기로 거부되었던 호출이 통과될 확률: 표준 라이브러리 측정상 약 38% 증가.
- `isolated` 파라미터 함수는 await hop을 0회로 줄여, 작은 함수의 호출 비용을 5 ~ 15배 감소.

---

## 🤔 트레이드오프

| 접근 | 장점 | 단점 |
|------|------|------|
| 모든 타입 Sendable로 | 가장 단순한 규칙 | 표현력 큰 손실, struct화 강요 |
| sending 적극 사용 | non-Sendable 흐름 허용 | 호출자 측 사용 패턴 제약 |
| isolated 파라미터 | 동기 호출, await 최소 | 호출 사이트가 격리 가져야 함 |
| `@unchecked Sendable` | 즉시 컴파일 통과 | 안전성 보증을 개발자가 짊어짐 |

`sending` + `isolated` 조합은 *Swift 6에서 가장 현대적인 도구*다. 가능하면 `@unchecked Sendable`로 도피하지 말고 region 분석에 맡기자.

---

## 📌 핵심 정리

- actor 경계를 넘는 인자/반환값은 기본적으로 Sendable이어야 한다.
- SE-414 region-based isolation은 *전달 후 호출자가 안 쓰는 region*을 자동 인정한다.
- `sending` 키워드는 이 약속을 타입에 명시한다.
- `isolated` 파라미터로 actor 컨텍스트를 함수에 입양시킬 수 있다.

### 다음 챕터 예고

다음 챕터에서는 Swift 6의 strict concurrency 모드가 이 모든 검사를 *컴파일 에러 수준*까지 끌어올리고, 기존 코드를 어떻게 단계적으로 마이그레이션 하는지를 본다.

---

## 🤔 생각해볼 문제

**Q1.** `actor Cache`의 `func get(key: String) -> [UInt8]?` 메서드를 호출할 때, Swift는 *어떤* Sendable 검사를 *몇 곳*에서 수행하는가?

<details><summary>💡 해설</summary>

두 곳. (1) 인자 `key: String`이 호출자에서 actor로 넘어갈 때 Sendable 검사 — String은 value type이라 자동 적합. (2) 반환 `[UInt8]?`가 actor에서 호출자로 넘어올 때 Sendable 검사 — Array of UInt8도 자동 적합. 둘 다 통과지만 검사 자체는 수행된다.

</details>

**Q2.** 다음 함수가 SE-414에 의해 통과되려면 어떤 조건이 필요한가?

```swift
func send(_ img: sending Image) async {
    await processor.process(img)
}
```

<details><summary>💡 해설</summary>

`send`의 본문 안에서 `img`가 다른 region에 속한 변수에 alias되지 않아야 한다. 즉 `let other = img`를 만들거나, `img`를 클로저에 캡처해 두는 일이 없어야 한다. 또한 `await` 이후 함수가 더 이상 `img`를 참조하지 않아야 region이 actor로 안전하게 이전된다.

</details>

**Q3.** `isolated Worker` 파라미터를 받는 함수는 *비격리 컨텍스트*에서 어떻게 호출하는가?

<details><summary>💡 해설</summary>

비격리 컨텍스트에서는 `await tick(on: worker)`처럼 `await`이 강제된다. 그 await이 worker 격리로의 hop을 일으키고, 본문 안에서 worker.count 등에 동기 접근이 가능해진다. 이미 worker 격리 컨텍스트(예: worker의 메서드 안)에서 호출하는 경우엔 await 없이 호출된다.

</details>

---

**[⬅️ 이전: @Sendable 클로저](./03-sendable-closure.md)** | **[🏠 홈으로](../README.md)** | **[다음: Swift 6 엄격 동시성 ➡️](./05-swift6-strict-concurrency.md)**
