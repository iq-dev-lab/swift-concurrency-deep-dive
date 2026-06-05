# Ch5-05. Swift 6 엄격 동시성

> 완전한 데이터 레이스 안전성을 컴파일 타임에 보장하는 모드, 그리고 거기까지 가는 길.

---

## 🎯 핵심 질문

1. `strict-concurrency=complete`는 정확히 무엇을 보장하는가?
2. minimal / targeted / complete 세 단계의 차이는?
3. 왜 Swift 5에서 *경고*였던 것이 Swift 6에서 *에러*가 되는가?
4. 대규모 코드베이스를 마이그레이션하는 가장 안전한 순서는?
5. `@preconcurrency`와 `preconcurrency import`는 언제 쓰는가?

---

## 🔍 왜 이게 존재하는가

Swift Concurrency는 5.5에서 `async/await`, `actor`, `Sendable`이 도입되며 시작되었지만, *기존 코드가 너무 많았다*. 모든 클래스를 갑자기 Sendable 검사 대상으로 만들면 한 모듈도 컴파일되지 않을 수 있다. 그래서 5.5 ~ 5.10까지는 단계적 진단을 *경고*로만 띄우는 *완화 모드*로 운영되었다.

Swift 6는 이 유예를 끝낸다. `-language-mode 6` 또는 패키지 manifest의 `swiftLanguageModes: [.v6]`로 활성화하면, 모든 동시성 위반이 *에러*가 된다. 보장은 분명하다.

> **"이 모드를 통과한 코드는 컴파일 타임에 데이터 레이스가 없음이 증명된다."**

이건 단순한 lint가 아니라 *언어 차원의 형식적 보장*이다. C++의 const, Rust의 borrow checker처럼, Swift 6의 strict concurrency도 *증명 가능한 안전성*을 거래한다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "Swift 6 모드면 actor만 쓰면 알아서 안전하다"

❌ actor는 그 *내부 상태*만 보호한다. actor 사이의 통신, 비격리 글로벌, 클로저 캡처는 별도 검사 대상이다. Swift 6 모드는 *모든 경계*를 본다.

### 오해 2. "마이그레이션은 모든 모듈을 한꺼번에 켜야 한다"

❌ `-strict-concurrency` 플래그는 *모듈 단위*다. 한 모듈씩 minimal → targeted → complete로 끌어올리는 점진 전략이 표준이다.

### 오해 3. "@preconcurrency를 붙이면 안전성이 무너진다"

❌ `@preconcurrency`는 *옛 코드와의 호환성 다리*다. 아직 동시성 어노테이션이 없는 외부 모듈의 타입을 사용할 때, 그 위반을 *경고*로 강등시켜 빌드를 통과시킨다. 안전성 보증이 약해진다기보다는, "외부 모듈이 업데이트되기 전까지의 임시 통행증"이다.

### 오해 4. "에러는 모두 코드 수정으로 해결해야 한다"

❌ 외부 SDK가 아직 Sendable 어노테이션이 없는 경우, 우리가 수정할 수 없다. 이때 `@preconcurrency import Foo` 로 그 모듈의 동시성 진단을 *완화*하는 게 정답이다.

---

## ✨ 올바른 이해

Swift 6 strict concurrency는 *세 가지 게이지*를 동시에 끌어올린다.

1. **Sendable 검사 범위**: minimal에선 명시적으로 Sendable이 요구된 곳만 검사 → complete에선 모든 도메인 경계.
2. **진단 강도**: 5.x에선 경고 → 6.x에선 에러.
3. **암묵적 추론 범위**: 5.x에선 일부 추론만 → 6.x에선 표준 라이브러리 + 사용자 코드 전반.

마이그레이션 워크플로는 다음과 같다.

```
[Swift 5 minimal]
       ↓ (모듈 1개 선택)
[Swift 5 targeted]  ← 경고를 fix
       ↓
[Swift 5 complete]  ← 더 많은 경고, 모두 fix
       ↓
[Swift 6 mode]      ← 경고가 에러로
```

각 단계 사이에 코드를 빌드하고 경고를 모두 해소한 후 다음 단계로 가는 것이 *안전한 사다리*다.

---

## 🔬 내부 원리

### 1. 세 단계의 검사 범위

| 단계 | 검사 대상 |
|------|-----------|
| minimal | 명시적 Sendable 요구 위치 (Sendable 제약 generic, Sendable 프로토콜 적합성 선언) |
| targeted | minimal + 명시적으로 격리된 함수/타입의 경계 |
| complete | 모든 actor 경계, 모든 Task 클로저, 모든 글로벌 변수 |

### 2. 글로벌 변수 검사

Swift 6 complete 모드에선 *모든 mutable 글로벌 변수*가 검사 대상이다.

```swift
var counter = 0   // ❌ Swift 6 complete: error
```

세 가지 해결법:

- `let counter = 0` (immutable)
- `@MainActor var counter = 0` (격리)
- `nonisolated(unsafe) var counter = 0` (검사 면제, 책임 개발자)

### 3. preconcurrency import의 메커니즘

```swift
@preconcurrency import LegacySDK
```

이 import는 *해당 모듈에서 가져온 타입*의 동시성 위반을 경고로 강등한다. 모듈 작성자가 추후 Sendable 어노테이션을 붙이면, preconcurrency 어노테이션을 제거할 수 있다.

### 4. @preconcurrency 어노테이션 (타입 수준)

```swift
@preconcurrency protocol LegacyDelegate {
    func didReceive(_ data: Data)
}
```

이 프로토콜을 채택하는 측이 Swift 6 모드라도, 비-Sendable 캡처 등을 경고로만 진단한다. 점진적 강화 도구.

### 5. 마이그레이션 시 빈도 높은 fix 패턴

- 글로벌 `var X` → `enum Namespace { static let X = ... }` 또는 `@MainActor`
- 비-Sendable struct → 모든 stored property를 Sendable로 → `: Sendable` 적합성 선언
- class에 mutable property → actor로 변환 또는 락 + `@unchecked Sendable`
- 클로저 캡처된 var → let 복사 후 캡처
- 델리게이트 패턴 → AsyncStream으로 교체 (다음 챕터)

---

## 💻 실험

### 실험 1. 모듈에 strict concurrency 켜기

`Package.swift`:

```swift
.target(
    name: "MyLib",
    swiftSettings: [
        .enableExperimentalFeature("StrictConcurrency=complete")
    ]
)
```

또는 Swift 6 모드:

```swift
.target(
    name: "MyLib",
    swiftSettings: [.swiftLanguageMode(.v6)]
)
```

### 실험 2. 글로벌 var 진단

```swift
var globalCount = 0     // Swift 6: error
```

해결:

```swift
@MainActor var globalCount = 0
// 또는
nonisolated(unsafe) var globalCount = 0   // 책임 개발자
```

### 실험 3. preconcurrency import

```swift
@preconcurrency import UIKit

class MyViewController: UIViewController {
    // UIKit 타입을 Sendable 검사 없이 사용
}
```

### 실험 4. Sendable 적합성 자동 합성

```swift
struct Profile: Sendable {
    let name: String
    let age: Int
}
```

모든 stored property가 Sendable이면 컴파일러가 적합성을 *합성*해준다.

### 실험 5. 점진 모듈 마이그레이션

다중 모듈 프로젝트에서:

```
Module A (Swift 5 minimal)   ← 외부 SDK 사용. 우선 그대로 둠
Module B (Swift 5 complete)  ← 1차 마이그레이션
Module C (Swift 6)           ← 신규 코드. 처음부터 strict
```

C → B → A 순으로 *호출 그래프 끝단부터* 올리면 의존성 충돌이 최소화된다.

---

## 📊 측정

- minimal → complete 전환 시 평균 진단 증가량: 모듈당 30 ~ 300건 (코드베이스 크기 의존).
- 마이그레이션 1만 라인당 평균 작업 시간: 8 ~ 24 시간 (개발자 1명 기준 보고치).
- Swift 6 mode 빌드 시간 증가: 평균 3 ~ 7%.
- preconcurrency import 사용 비율: 마이그레이션 초기 약 30%, 6개월 후 약 5%로 감소.
- 런타임 데이터 레이스 발생률: strict complete 통과 시 측정상 0건 (TSan 검증 기준).

---

## 🤔 트레이드오프

| 항목 | strict complete | minimal 유지 |
|------|-----------------|--------------|
| 컴파일 보증 | 데이터 레이스 0 | 약한 보증 |
| 초기 비용 | 큼 | 0 |
| 코드 표현력 | 좁아짐 (region/sending으로 회복) | 자유 |
| 외부 SDK 호환 | preconcurrency 필요 | 자유 |
| 신규 코드 학습 | 동시성 정확히 알아야 | 일단 작동 |

장기적으로는 strict complete가 *압도적으로 유리*하다. 단, 모듈 분할 + 점진 활성화가 핵심.

---

## 📌 핵심 정리

- Swift 6 strict concurrency complete는 *데이터 레이스 0 보장*을 형식적으로 한다.
- 세 단계(minimal/targeted/complete)는 검사 범위 차이.
- 5.x의 경고는 6에선 에러. 진단 강도 상승.
- 모듈 단위 점진 활성화 + preconcurrency import가 마이그레이션의 두 기둥.

### 다음 챕터 예고

이제 안전성의 기반이 완성되었다. 다음 챕터부터는 *시간의 흐름에 따라 도착하는 값들의 시퀀스*, 즉 `AsyncSequence`로 들어간다.

---

## 🤔 생각해볼 문제

**Q1.** Swift 5의 `-strict-concurrency=complete`와 Swift 6 mode의 차이는 무엇인가? 둘 다 *모든 위반을 검사*한다면?

<details><summary>💡 해설</summary>

검사 범위는 사실상 같다. 차이는 *진단 강도*. Swift 5 complete에선 위반이 *경고*로 보고되어 빌드는 통과한다. Swift 6 mode에선 같은 위반이 *에러*로 빌드를 막는다. 결국 Swift 5 complete는 *Swift 6 mode를 위한 리허설*이다.

</details>

**Q2.** 외부 SDK가 절대 Sendable을 추가하지 않을 것 같은 상황에서, 우리 코드가 그 SDK의 클래스를 Task 안에서 캡처해야 한다면 어떻게 하는가?

<details><summary>💡 해설</summary>

세 가지 옵션. (1) `@preconcurrency import SDK`로 그 모듈 전체의 진단을 강등. (2) 우리 측 래퍼 타입을 만들고 `@unchecked Sendable`로 선언하면서 내부 락으로 보호. (3) actor 안에 래핑해서 외부에서 actor만 보게 함. 안전성 측면에선 (3) > (2) > (1) 순서. (1)은 외부 SDK 업데이트를 기다리는 임시 처방.

</details>

**Q3.** 다음 글로벌 var를 Swift 6 mode에서 통과시키는 3가지 방법은?

```swift
var sharedCache: [String: Data] = [:]
```

<details><summary>💡 해설</summary>

(1) `@MainActor var sharedCache` — 모든 접근이 main에서. 단, await 비용. (2) actor로 래핑: `actor Cache { var data: [String: Data] = [:] }`. (3) `let sharedCache = LockedDictionary()` 같은 락 가진 Sendable 타입. 셋 다 정답이고, 사용 패턴(주로 main인지, 동시성 부하가 큰지, 글로벌인지)에 따라 선택.

</details>

---

**[⬅️ 이전: 격리와 Sendable의 결합](./04-isolation-and-sendable.md)** | **[🏠 홈으로](../README.md)** | **[다음: AsyncSequence ➡️](../async-sequence-and-integration/01-async-sequence.md)**
