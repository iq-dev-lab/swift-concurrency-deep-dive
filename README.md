<div align="center">

# 🍎 Swift Concurrency Deep Dive

**"await는 스레드를 멈추지 않는다 — 컴파일러가 만든 상태머신이 멈춘다"**

<br/>

> *"async/await를 쓰는 것과, 그것이 상태머신으로 컴파일되고 Actor가 격리로 데이터 레이스를 컴파일 타임에 제거하는 방식을 아는 것은 다르다"*

async/await의 상태머신 변환부터 structured concurrency, Actor 격리, Sendable·@MainActor의 타입 시스템 검증까지
**왜 이렇게 동작하는가** 라는 질문으로 Swift Concurrency의 내부를 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Swift](https://img.shields.io/badge/Swift-6.x-FA7343?style=flat-square&logo=swift&logoColor=white)](https://swift.org)
[![Xcode](https://img.shields.io/badge/Xcode-16-1575F9?style=flat-square&logo=xcode&logoColor=white)](https://developer.apple.com/xcode/)
[![Concurrency](https://img.shields.io/badge/Strict_Concurrency-Complete-FA7343?style=flat-square&logo=swift&logoColor=white)](https://www.swift.org/documentation/concurrency/)
[![Docs](https://img.shields.io/badge/Docs-38개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

Swift Concurrency 자료는 넘쳐납니다. 하지만 대부분은 **"어떻게 쓰나"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "async/await로 비동기를 쉽게 쓸 수 있습니다" | async 함수가 `continuation`을 받아 상태머신으로 컴파일되고, `await` 지점에서 스레드를 양보·재개하는 SIL을 *직접 본다* |
| "`DispatchQueue.main.async`를 쓰면 됩니다" | GCD 위에 협력적 스레드 풀이 어떻게 얹히는지, `await` 한 번이 어떤 스레드 홉(hop)을 만드는지 |
| "`Task`로 비동기 작업을 만듭니다" | `Task` 트리·취소 전파가 *부모 스코프 종료 = 자식 자동 취소*를 보장하는 메커니즘, unstructured `Task`가 끊는 지점 |
| "Actor를 쓰면 thread-safe합니다" | 외부 호출이 `await`를 강제하는 격리 규칙, 데이터 레이스 위반을 *컴파일 에러*로 잡는 검사기의 동작 |
| "`@MainActor`는 UI에 붙이세요" | 전역 액터의 정체, SwiftUI의 view body가 메인 액터에 격리되는 결과, nonisolated 탈출구 |
| "Sendable 경고는 일단 무시" | 값 타입·불변·내부 동기화로 갈리는 Sendable 자동/수동 준수, `@Sendable` 클로저가 캡처를 검사하는 방식 |
| 이론 나열 | 실행 가능한 코드 + `-strict-concurrency=complete` 컴파일 진단 + Instruments Swift Concurrency + **GCD vs Actor 홉 실측** |

> **선행 학습 권장**: [Swift Deep Dive](https://github.com/dev-book-lab/swift-deep-dive) — 값 타입·클로저·ARC, async의 토대. [iOS Lifecycle & RunLoop Deep Dive](https://github.com/dev-book-lab/ios-lifecycle-runloop-deep-dive) — RunLoop과 메인 스레드의 정체.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![History](https://img.shields.io/badge/🔹_Ch1-동시성의_역사-FA7343?style=for-the-badge&logo=swift&logoColor=white)](./concurrency-history-and-basics/01-why-new-model.md)
[![async/await](https://img.shields.io/badge/🔹_Ch2-async/await_내부-FA7343?style=for-the-badge&logo=swift&logoColor=white)](./async-await-internals/01-async-function.md)
[![Structured](https://img.shields.io/badge/🔹_Ch3-Structured_Concurrency-FF6B35?style=for-the-badge)](./structured-concurrency/01-structured-concurrency.md)
[![Actor](https://img.shields.io/badge/🔹_Ch4-Actor와_격리-7F52FF?style=for-the-badge)](./actor-and-isolation/01-actor-concept.md)
[![Sendable](https://img.shields.io/badge/🔹_Ch5-Sendable-00C896?style=for-the-badge)](./sendable-and-data-safety/01-sendable.md)
[![AsyncSequence](https://img.shields.io/badge/🔹_Ch6-AsyncSequence-0052CC?style=for-the-badge)](./async-sequence-and-integration/01-async-sequence.md)
[![Practical](https://img.shields.io/badge/🔹_Ch7-성능과_실전-DC143C?style=for-the-badge)](./performance-debugging-practical/01-performance.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: 동시성의 역사와 기초

> **핵심 질문:** 왜 Swift는 GCD가 있는데도 새로운 동시성 모델을 도입했는가?

<details>
<summary><b>콜백 지옥·GCD의 한계부터 협력적 스레드 풀, 마이그레이션 지도까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 왜 새 모델인가](./concurrency-history-and-basics/01-why-new-model.md) | 콜백 지옥과 GCD의 구조적 한계, *스레드 폭발*과 우선순위 역전이 만든 안전성·구조의 필요, Swift Concurrency가 풀어야 했던 문제 정의 |
| [02. GCD 복습](./concurrency-history-and-basics/02-gcd-recap.md) | `DispatchQueue`·동기/비동기·QoS의 동작 정리, GCD가 *여전히 아래에서 도는* 이유, 새 모델과 공존하는 지점 |
| [03. 스레드 vs Task](./concurrency-history-and-basics/03-thread-vs-task.md) | Swift Concurrency의 *협력적 스레드 풀*(코어 수만큼), Task가 스레드가 아닌 이유, 스레드 폭발 방지 메커니즘 |
| [04. 동시성 vs 병렬성](./concurrency-history-and-basics/04-concurrency-vs-parallelism.md) | 개념 구분의 실전 함의, Swift Concurrency가 둘 중 무엇을 우선시하는지, `async let`이 만드는 병렬성의 한계 |
| [05. 마이그레이션 관점](./concurrency-history-and-basics/05-migration-overview.md) | GCD 기반 코드에서 async/await + Actor로의 전환 지도, completion handler 브리징 패턴, 부분 마이그레이션 전략 |

</details>

<br/>

### 🔹 Chapter 2: async/await 내부 — 상태머신

> **핵심 질문:** await는 어떻게 스레드를 막지 않고 일시정지·재개되는가?

<details>
<summary><b>async 함수, await의 의미, 상태머신 변환, continuation, 협력적 풀, async let까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. async 함수](./async-await-internals/01-async-function.md) | *일시정지 가능한 함수*의 정의, 호출 규약에 `continuation`이 숨어 들어가는 변환, async가 일반 함수와 시그니처가 다른 이유 |
| [02. await의 의미](./async-await-internals/02-await-semantics.md) | await가 *suspend 지점*임을 명시하는 키워드라는 사실, 스레드 양보와 재개가 일어나는 정확한 시점, await 이후에 스레드가 바뀔 수 있다는 결과 |
| [03. 상태머신 변환](./async-await-internals/03-state-machine.md) | 컴파일러가 async 함수를 상태머신으로 변환하는 원리, Kotlin 코루틴의 CPS 변환과 *동형*인 구조, SIL에서 확인하는 방법 |
| [04. continuation](./async-await-internals/04-continuation.md) | 저수준 일시정지/재개 객체로서의 `UnsafeContinuation`·`CheckedContinuation`, 콜백 API를 `withCheckedContinuation`으로 async에 브리징 |
| [05. 협력적 스레드 풀](./async-await-internals/05-cooperative-thread-pool.md) | 풀 크기 = CPU 코어 수, 스레드를 *막지 않고 양보*하는 규약, blocking 호출이 풀을 잠그는 시나리오와 회피 |
| [06. async let과 병렬](./async-await-internals/06-async-let.md) | `async let`이 자식 Task를 만들어 *구조적으로 병렬* 실행하는 방식, 직렬 await와 처리 시간 차이, `await` 누락이 만드는 컴파일 에러 |

</details>

<br/>

### 🔹 Chapter 3: Structured Concurrency

> **핵심 질문:** 코드 스코프가 끝나면 자식 작업도 자동으로 정리되는 보장은 어디서 오는가?

<details>
<summary><b>구조적 동시성, Task, TaskGroup, 취소·전파, 우선순위까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 구조적 동시성](./structured-concurrency/01-structured-concurrency.md) | 작업이 스코프에 묶이는 *부모-자식 트리* 모델, "누수 0"이 보장되는 이유, Kotlin의 `coroutineScope`와 동형인 사고법 |
| [02. Task](./structured-concurrency/02-task.md) | 작업의 단위, `Task { }`로 생성하기, *unstructured `Task`*가 부모-자식 트리에서 떨어져 나가는 위험과 사용처 |
| [03. TaskGroup](./structured-concurrency/03-task-group.md) | `withTaskGroup`으로 동적 병렬 작업, 자식 결과 수집, *부분 실패* 처리, `async let`과의 차이 |
| [04. 취소](./structured-concurrency/04-cancellation.md) | *협력적 취소*의 의미, `Task.isCancelled`·`Task.checkCancellation()`이 suspend 지점에서 취소를 확인하는 방식 |
| [05. 취소 전파](./structured-concurrency/05-cancellation-propagation.md) | 부모 취소가 자식 트리 전체로 *자동 전파*되는 메커니즘, 누수 방지의 핵심, Kotlin 구조적 동시성과 동형 |
| [06. 우선순위와 QoS](./structured-concurrency/06-priority-and-qos.md) | Task의 priority가 GCD QoS에 매핑되는 방식, *우선순위 역전·승계*의 처리, 메인 액터로의 홉이 만드는 우선순위 변화 |

</details>

<br/>

### 🔹 Chapter 4: Actor와 격리

> **핵심 질문:** Actor는 어떻게 데이터 레이스를 *컴파일 타임*에 제거하는가?

<details>
<summary><b>Actor·격리·@MainActor·nonisolated·global actor·reentrancy까지 (7개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Actor 개념](./actor-and-isolation/01-actor-concept.md) | 가변 상태를 보호하는 *격리 단위*, "한 번에 하나만 접근"이라는 직렬화 보장, 클래스와의 결정적 차이 |
| [02. Actor 격리 규칙](./actor-and-isolation/02-actor-isolation.md) | 외부 호출은 `await` 강제(비동기), 내부 호출은 동기, 직렬 실행 큐가 만드는 mutual exclusion |
| [03. 데이터 레이스 제거](./actor-and-isolation/03-data-race-elimination.md) | 컴파일러가 격리 위반을 *컴파일 에러*로 잡는 검사기, Rust의 `Send`/`Sync` 정적 검사와의 대조 |
| [04. reentrancy](./actor-and-isolation/04-reentrancy.md) | Actor가 *재진입 가능*하다는 사실, await 중 상태가 바뀔 수 있는 함정, "check-then-act" 패턴이 깨지는 시나리오 |
| [05. @MainActor](./actor-and-isolation/05-main-actor.md) | UI는 메인 스레드에서, 메인 액터로의 격리, SwiftUI view body가 자동으로 `@MainActor` 격리되는 결과 |
| [06. nonisolated](./actor-and-isolation/06-nonisolated.md) | 격리에서 제외하는 키워드, *언제 안전한가*의 기준, Sendable 프로토콜 준수 같은 안전한 사용처 |
| [07. global actor](./actor-and-isolation/07-global-actor.md) | 커스텀 전역 액터 정의, 도메인 격리(예: `@DatabaseActor`)로 모듈 단위 직렬화, `@MainActor`도 그중 하나 |

</details>

<br/>

### 🔹 Chapter 5: Sendable과 데이터 안전

> **핵심 질문:** 어떤 값이 스레드 경계를 넘어도 안전한가 — 타입 시스템이 검증한다

<details>
<summary><b>Sendable 프로토콜, 자동/수동 준수, @Sendable 클로저, Swift 6 엄격 동시성까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Sendable](./sendable-and-data-safety/01-sendable.md) | *스레드 경계를 넘어도 안전한 타입*을 표시하는 마커 프로토콜, 컴파일러가 actor 경계마다 요구하는 규약 |
| [02. Sendable 검사](./sendable-and-data-safety/02-sendable-checking.md) | 값 타입·불변·내부 동기화의 조건, 컴파일러의 *자동 준수* 추론, `@unchecked Sendable`로 수동 선언하는 책임 |
| [03. @Sendable 클로저](./sendable-and-data-safety/03-sendable-closure.md) | 클로저가 경계를 넘을 때의 *캡처 안전성* 검사, 캡처된 값들이 모두 Sendable이어야 한다는 규약 |
| [04. 격리와 Sendable의 결합](./sendable-and-data-safety/04-isolation-and-sendable.md) | actor 경계를 넘는 인자·반환값에 Sendable이 강제되는 이유, region-based isolation의 완화 |
| [05. Swift 6 엄격 동시성](./sendable-and-data-safety/05-swift6-strict-concurrency.md) | *완전한 데이터 레이스 안전*을 컴파일 타임에 보장하는 모드, 마이그레이션 전략, 단계적 경고 → 에러 |

</details>

<br/>

### 🔹 Chapter 6: 비동기 시퀀스와 통합

> **핵심 질문:** 콜백 기반 API와 Combine을 어떻게 async 세계로 흡수하는가?

<details>
<summary><b>AsyncSequence, AsyncStream, Combine 관계, 브리징, 테스트까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. AsyncSequence](./async-sequence-and-integration/01-async-sequence.md) | *비동기 이터레이션* 프로토콜, `for await ... in` 문법, 각 next가 suspend 지점이 되는 자연스러운 백프레셔 |
| [02. AsyncStream](./async-sequence-and-integration/02-async-stream.md) | 콜백·델리게이트 같은 *push 기반* API를 async 스트림으로 브리징, buffering policy, 종료 처리 |
| [03. Combine과의 관계](./async-sequence-and-integration/03-combine-relation.md) | 기존 Combine 파이프라인과 async/await의 관계, `.values` 프로퍼티로 publisher → AsyncSequence 전환 |
| [04. 기존 API 브리징](./async-sequence-and-integration/04-bridging-callbacks.md) | completion handler 기반 API를 `withCheckedContinuation`·`withCheckedThrowingContinuation`으로 async로 감싸기 |
| [05. 테스트](./async-sequence-and-integration/05-testing.md) | async 코드와 actor 격리의 *결정적 테스트*, `XCTest`의 async 지원, race condition 재현법 |

</details>

<br/>

### 🔹 Chapter 7: 성능·디버깅·실전

> **핵심 질문:** Actor 홉과 Task 생성은 정말 공짜인가 — 측정으로 답하라

<details>
<summary><b>성능 측정, Instruments, 흔한 함정, GCD→async 종합 마이그레이션까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 성능](./performance-debugging-practical/01-performance.md) | Task 생성 비용, *과한 actor 홉(hop)*이 만드는 지연, 메인 액터 블로킹의 실측, GCD와의 비교 |
| [02. 디버깅](./performance-debugging-practical/02-debugging.md) | Instruments의 *Swift Concurrency* 템플릿, Task·actor 추적, suspend 지점 시각화, Xcode 디버거의 async 스택 |
| [03. 흔한 함정](./performance-debugging-practical/03-common-pitfalls.md) | actor 재진입으로 깨지는 invariant, 우선순위 역전, 메인 액터 블로킹, blocking 함수가 협력적 풀을 잠그는 시나리오 |
| [04. 종합](./performance-debugging-practical/04-comprehensive.md) | GCD 기반 *실제 코드*를 async/await + Actor + Sendable로 마이그레이션, 컴파일 진단과 Instruments로 검증 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "await가 어떻게 멈추고 재개되는가" 정확히 알고 싶다 — 면접/실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — async가 상태머신이 되는 과정**
```
Ch2-01  async 함수
Ch2-02  await의 의미
Ch2-03  상태머신 변환  (SIL로 직접 확인)
Ch2-04  continuation
```

**Week 2 — 구조적 동시성과 협력적 풀**
```
Ch2-05  협력적 스레드 풀
Ch3-01  구조적 동시성
Ch3-04  취소
Ch3-05  취소 전파
```

</details>

<details>
<summary><b>🔵 Swift Concurrency를 원리로 이해하고 싶은 개발자 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 동시성의 역사와 기초
Week 2  Chapter 2 전체 — async/await 내부 (상태머신·continuation)
Week 3  Chapter 3 전체 — Structured Concurrency
Week 4  Chapter 4 전체 — Actor와 격리
Week 5  Chapter 5 전체 — Sendable과 Swift 6 엄격 동시성
Week 6  Chapter 6 전체 — AsyncSequence·브리징·테스트
Week 7  Chapter 7 전체 — 성능·디버깅·종합 마이그레이션
```

</details>

<details>
<summary><b>🔴 GCD 기반 코드를 Swift Concurrency로 마이그레이션할 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (컴파일 진단으로 검증하며 진행)

Step 1  Ch1-01~02   왜 새 모델인가 + GCD 복습
Step 2  Ch1-05      마이그레이션 관점
Step 3  Ch2-01~02   async 함수와 await의 의미
Step 4  Ch6-04      completion handler를 continuation으로 브리징
Step 5  Ch4-01~02   Actor와 격리 규칙
Step 6  Ch4-05      @MainActor — UI 마이그레이션
Step 7  Ch5-01~02   Sendable 도입
Step 8  Ch5-05      Swift 6 엄격 동시성 모드 적용
Step 9  Ch7-04      종합 — 실제 GCD 코드를 마이그레이션·측정

각 문서의 "📊 측정" 섹션에서 GCD vs async/await의 실측을 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 사용** | After — 원리를 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | 컴파일러 변환·상태머신·SIL + Actor 격리 검사기 + 협력적 스레드 풀 동작 |
| 💻 **실전 실험** | 실행 가능한 코드 + `-strict-concurrency=complete` 컴파일 진단 + Instruments Swift Concurrency |
| 📊 **측정** | GCD vs async/await · Actor 홉 비용 · Task 생성 시간 · `async let` 병렬 vs 직렬 |
| 🤔 **트레이드오프** | 이 설계의 장단점, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> Docker(Linux Swift) 또는 macOS+Xcode. 핵심은 **`-strict-concurrency=complete` 진단 + Instruments Swift Concurrency** 입니다.

```dockerfile
# 선택 — Linux Swift 6 (엄격 동시성 검사용)
FROM swift:6-jammy
```

```bash
# 핵심 검증 도구 1 — 엄격 동시성으로 데이터 레이스 컴파일 검출
swiftc -strict-concurrency=complete demo.swift
#  → Sendable 위반·격리 위반이 "컴파일 에러/경고"로 나옴
#  → 의도적으로 공유 가변 상태에 접근 → 컴파일러가 막는 것 확인 (이 레포의 핵심 실험)

# 핵심 검증 도구 2 — 상태머신을 SIL로 보기 (Kotlin 코루틴과 동형)
swiftc -emit-sil demo.swift | grep -A 10 'sil .* @.*async'
#  → async 함수의 continuation 받기·suspend 지점·분기 구조 확인

# 핵심 검증 도구 3 — Instruments Swift Concurrency
# Xcode → Open Developer Tool → Instruments → Swift Concurrency 템플릿
#   현재 실행 중인 Task 목록, actor 홉(hop), suspend 지점 시각화

# 실측 실험
# - actor 카운터에 동시 접근 → 격리로 직렬화 확인 (레이스 없음)
# - GCD 동일 코드 vs actor 버전 → 안전성·코드 길이 비교
# - async let 병렬 vs 순차 await → wall-clock 시간 측정
# - 협력적 풀: 수천 Task vs 수천 스레드 메모리/생성 시간 비교
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  swift-deep-dive                  → 값 타입·클로저·ARC (async의 토대)
  ios-lifecycle-runloop-deep-dive  → RunLoop·메인 스레드 (메인 액터의 기반)

🤝 시너지
  kotlin-deep-dive                 → 코루틴 상태머신 (async/await와 동형)
  rust-deep-dive                   → 소유권·Send/Sync (정적 검사의 다른 길)
  swiftui-internals-deep-dive      → @MainActor·async UI·SwiftUI 격리

🧬 수렴 (다른 동시성 모델과의 비교)
  concurrency-models-compared      → async/Actor ↔ 코루틴 ↔ 고루틴 ↔ Virtual Thread ↔ Event Loop
```

---

## 🙏 Reference

- [The Swift Programming Language — Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
- [Swift Evolution — Concurrency Proposals](https://github.com/apple/swift-evolution) (SE-0296 async/await, SE-0306 actors, SE-0302 Sendable 등)
- ["Meet async/await in Swift" — WWDC21](https://developer.apple.com/videos/play/wwdc2021/10132/)
- ["Protect mutable state with Swift actors" — WWDC21](https://developer.apple.com/videos/play/wwdc2021/10133/)
- ["Swift concurrency: Behind the scenes" — WWDC21](https://developer.apple.com/videos/play/wwdc2021/10254/)
- ["Eliminate data races using Swift Concurrency" — WWDC22](https://developer.apple.com/videos/play/wwdc2022/110351/)
- ["Migrate your app to Swift 6" — WWDC24](https://developer.apple.com/videos/play/wwdc2024/10169/)
- [Swift 컴파일러 — apple/swift](https://github.com/apple/swift)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"async/await를 쓰는 것과, 그것이 상태머신으로 컴파일되고 Actor가 격리로 안전을 보장하는 원리를 아는 것은 다르다"**

</div>
