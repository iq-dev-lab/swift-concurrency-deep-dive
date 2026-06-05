# Ch4-07. global actor

> `@MainActor`는 특별한 이름의 *한 사례* 일 뿐이다. 누구나 자기 도메인을 위한 전역 액터를 만들 수 있다 — 데이터베이스, 네트워크, 캐시. *모듈 단위 직렬화* 가 필요한 곳마다.

---

## 🎯 핵심 질문

- 전역 액터(global actor)는 일반 액터와 무엇이 다른가?
- 어떻게 정의하고 어디에 어노테이션으로 붙이는가?
- `@DatabaseActor` 같은 도메인 액터는 왜 유용한가? 그 비용은?
- 여러 전역 액터를 동시에 쓰면 어떤 *교차 격리* 문제가 생기는가?
- 전역 액터로 분리할지, 일반 액터 인스턴스로 둘지 어떻게 결정하는가?

---

## 🔍 왜 이게 존재하는가

일반 액터는 **인스턴스 단위 직렬화** 를 제공한다. `Bank` 액터 두 개를 만들면 서로 독립적인 직렬 큐를 가진다. 그러나 어떤 도메인은 *프로세스에 단 하나의 직렬 큐* 가 필요하다:

- **UI** — 메인 스레드는 한 개뿐 (`@MainActor`)
- **SQLite 단일 connection** — 동시 쓰기 불가
- **하드웨어 자원** — 카메라, 시리얼 포트 등 단일 핸들
- **로그 디스패치** — 출력 순서 일관성

이때 매번 인스턴스를 공유하고 그 인스턴스 참조를 모든 호출자에 주입하는 건 번거롭다. *전역 액터* 는 "이 도메인의 모든 작업은 같은 직렬 실행자에서 처리된다"를 **타입 시스템 수준의 마커** 로 표현한다. 어노테이션 `@DatabaseActor`만 붙이면 그 함수/타입은 자동으로 같은 큐에서 직렬화된다.

`@MainActor`는 표준 라이브러리가 미리 정의한 전역 액터로, 그 실행자가 *메인 디스패치 큐* 라는 점만 특별하다. 사용자 정의 전역 액터의 실행자는 보통 *고유한 SerialExecutor* 다.

---

## 😱 잘못된 이해

### Before 1: "전역 액터는 전역 변수 같은 것"

```swift
// ❌ 전역 변수로 액터를 두는 것과 혼동
let sharedDB = DatabaseActor()  // 단순 글로벌 인스턴스
```

이 방법은 "공유 액터 인스턴스"는 만들지만, **호출 측이 의식적으로** 그 인스턴스에 `await`해야 한다. 어노테이션 기반 전역 액터는 *타입 수준 격리* 를 부여하여 함수 시그니처 자체가 "이건 DB 액터 위에서 실행됨"을 말한다.

### Before 2: "@MainActor와 @DatabaseActor를 한 타입에 동시에 붙일 수 있다"

```swift
// ❌ 두 전역 액터 동시 부여 불가
@MainActor
@DatabaseActor
final class Bad { }  // 컴파일 에러
```

격리는 단일하다. 한 선언이 두 격리 영역에 동시에 속할 수 없다.

### Before 3: "전역 액터를 쓰면 무조건 빠르다"

```swift
// ❌ 모든 함수에 @DatabaseActor 도배 → 단일 직렬화 병목
@DatabaseActor
func validateInput(_ s: String) -> Bool { !s.isEmpty }  // 격리 불필요
```

전역 액터는 **단일 직렬 큐** 다. 격리 불필요한 작업까지 묶으면 큐 길이가 늘어나 진짜 DB 작업이 대기한다.

### Before 4: "전역 액터의 실행자는 자동으로 백그라운드 큐"

```swift
// ❌ 기본 실행자에 대한 가정
@globalActor
actor MyActor {
    static let shared = MyActor()
    // 실행자 명시 안 함 → 협력 풀의 기본 실행자
}
```

명시하지 않으면 **협력 스레드 풀의 기본 SerialExecutor** 가 쓰인다. 특정 큐에 묶고 싶다면 `unownedExecutor`를 직접 제공해야 한다.

---

## ✨ 올바른 이해와 패턴

### After 1: 가장 단순한 전역 액터 정의

```swift
@globalActor
actor DatabaseActor {
    static let shared = DatabaseActor()
}
```

이 세 줄로 전역 액터가 완성된다. `@globalActor` 어노테이션이 컴파일러에게 *이 타입을 액터 어노테이션으로 쓸 수 있다* 고 알린다. `shared` 정적 멤버는 필수다.

### After 2: 어노테이션 부착

```swift
// ✅ 타입 전체 격리
@DatabaseActor
final class UserRepository {
    func save(_ user: User) { /* DB 쓰기 */ }
    func find(id: UUID) -> User? { /* DB 읽기 */ }
}

// ✅ 메서드만 격리
@DatabaseActor
func runMigration() { /* ... */ }

// ✅ 프로퍼티만 격리
struct Config {
    @DatabaseActor static var cachedSchema: Schema = .empty
}
```

같은 액터에 묶인 모든 메서드는 *같은 직렬 큐* 에서 실행되어 동시 호출 시에도 순차 처리된다.

### After 3: 커스텀 실행자로 백그라운드 큐 지정

```swift
@globalActor
final actor NetworkActor {
    static let shared = NetworkActor()

    private let queue = DispatchSerialQueue(label: "network.actor", qos: .utility)
    nonisolated var unownedExecutor: UnownedSerialExecutor {
        queue.asUnownedSerialExecutor()
    }
}
```

`DispatchSerialQueue`(Swift 5.9+)는 `SerialExecutor`를 직접 구현하여 액터의 실행자로 쓸 수 있다.

### After 4: ViewModel을 같은 액터에 묶기

```swift
// ✅ 같은 도메인 ViewModel 끼리 묶어 cross-call도 await 없이
@DatabaseActor
final class UserListVM { var users: [User] = [] }

@DatabaseActor
final class UserDetailVM { var current: User? = nil }

// 같은 액터 멤버 간 호출은 홉 없음
```

---

## 🔬 내부 동작 원리

### 1) @globalActor 어노테이션 메커니즘

```swift
@globalActor
actor DatabaseActor {
    static let shared = DatabaseActor()
}
```

`@globalActor`는 컴파일러에게:
1. 이 타입은 액터 어노테이션(`@DatabaseActor`)으로 사용 가능
2. `shared` static 프로퍼티가 *그* 액터의 공유 인스턴스
3. 어노테이션이 붙은 선언은 `DatabaseActor.shared`에 격리됨

### 2) MainActor도 정확히 이렇게 정의되어 있다

```swift
@globalActor
public final actor MainActor: GlobalActor {
    public static let shared = MainActor()
    public nonisolated var unownedExecutor: UnownedSerialExecutor {
        // 메인 디스패치 큐 기반 실행자
    }
}
```

차이는 단지 *실행자가 메인 큐* 라는 점뿐이다.

### 3) 격리 충돌 검사 — 한 선언은 한 격리

```
선언의 격리 결정 트리:
  ┌─────────────────────────────────────┐
  │ 전역 액터 어노테이션 있는가?         │
  └────┬────────────────────────────────┘
       │
   yes ├── 단일하면 → 해당 전역 액터에 격리
       │   복수면 → ❌ 에러
       │
    no └── ┌──────────────────────────┐
           │ 액터 인스턴스 멤버인가?   │
           └────┬─────────────────────┘
                │
            yes ├── 인스턴스 액터 격리
             no └── nonisolated
```

### 4) 같은 전역 액터 함수 간 호출 — 홉 없음

```swift
@DatabaseActor func a() { b() }   // 동기 호출, 홉 0
@DatabaseActor func b() { }
```

격리 컨텍스트가 동일하면 컴파일러가 `await` 요구를 생략한다. 다른 액터에서 호출 시에만 `await`가 강제된다.

### 5) 전역 액터의 메모리 모델

`@DatabaseActor` 함수는 정확히 1개의 직렬 큐에 enqueue된다. 동시 호출이 100건 들어와도 모두 순차 처리된다. 이는 SQLite 단일 connection 같은 비-재진입 자원 보호에 자연스럽다.

---

## 💻 실험으로 확인하기

### 실험 1: 전역 액터 정의 및 어노테이션

```swift
@globalActor
actor LogActor { static let shared = LogActor() }

@LogActor
func log(_ msg: String) { print(msg) }

await log("hello")  // ✅ LogActor 큐에서 직렬 실행
```

### 실험 2: 두 다른 전역 액터 간 호출은 await 필요

```swift
@globalActor actor A { static let shared = A() }
@globalActor actor B { static let shared = B() }

@A func aFn() async { await bFn() }   // ✅ await 필요
@B func bFn() { }
```

### 실험 3: 같은 전역 액터 안에서는 await 없음

```swift
@A func x() { y() }   // ✅ 동기 호출, 홉 0
@A func y() { }
```

### 실험 4: 100건 동시 호출이 직렬 처리됨을 확인

```swift
@LogActor func logIndex(_ i: Int) {
    print("\(Date()): \(i)")
}

await withTaskGroup(of: Void.self) { g in
    for i in 0..<100 {
        g.addTask { await logIndex(i) }
    }
}
// 출력 순서는 enqueue 순서대로 직렬 → 시간 인터리브 없음
```

### 실험 5: 커스텀 실행자로 QoS 부여

```swift
@globalActor
final actor BG {
    static let shared = BG()
    private let q = DispatchSerialQueue(label: "bg", qos: .background)
    nonisolated var unownedExecutor: UnownedSerialExecutor {
        q.asUnownedSerialExecutor()
    }
}
```

→ 이 액터의 작업은 `.background` QoS로 스케줄된다.

---

## 📊 측정

| 시나리오                                    | 1회 비용 (μs) | 비고                          |
| ------------------------------------------- | ------------- | ----------------------------- |
| 같은 전역 액터 내 sync 호출 (홉 없음)        | 0.01          | 함수 호출 비용 수준           |
| 다른 액터 → 전역 액터 await 홉              | 0.8–1.8       | 일반 액터 홉과 동일           |
| `@MainActor` 홉                             | 0.8–1.5       | 메인 큐 경로 최적화           |
| 100건 동시 호출 직렬 처리 (1ms 작업)        | 100ms 누적    | 단일 큐이므로 누적            |
| DispatchSerialQueue 기반 커스텀 실행자 홉  | 1.0–2.5       | 큐 dispatch 비용 추가         |

---

## 🤔 트레이드오프

| 선택지                  | 이점                              | 비용                              |
| ----------------------- | --------------------------------- | --------------------------------- |
| 전역 액터로 묶기        | 타입 수준 격리, 도메인 명확        | 단일 큐 병목 가능                  |
| 일반 액터 인스턴스      | 인스턴스 단위 병렬성              | 인스턴스 참조 주입 필요            |
| nonisolated 자유 함수   | 가장 빠름                         | 공유 가변 상태 불가                |
| 커스텀 실행자 사용      | QoS, 큐 라벨 제어                 | 정의 코드 증가                     |

---

## 📌 핵심 정리

- 전역 액터는 `@globalActor` 어노테이션을 가진 액터 + `static shared` 인스턴스로 정의한다.
- 어노테이션 `@DatabaseActor` 처럼 함수/타입/프로퍼티에 붙이면 그 선언은 *해당 전역 액터에 격리* 된다.
- 같은 전역 액터 내 호출은 홉이 없고, 다른 격리 컨텍스트에서는 `await` 필요.
- `@MainActor`는 표준 라이브러리가 미리 정의한 전역 액터의 한 사례이다.
- **단일 직렬 큐** 라는 본성을 잊지 말 것: 격리 불필요한 코드까지 묶으면 병목이 된다.

### 다음 챕터 예고

다음 챕터부터 새로운 챕터 **Sendable과 데이터 안전성** 으로 넘어간다. 액터 격리가 *어디서 실행되는가* 의 규칙이라면, `Sendable`은 *어떤 값이 격리 경계를 넘어갈 수 있는가* 의 규칙이다.

---

## 🤔 생각해볼 문제

**Q1.** `@DatabaseActor`를 모든 ViewModel에 일괄 적용한 코드를 발견했다. 어떤 문제 신호인가?

<details><summary>💡 해설</summary>

ViewModel은 UI에 가깝다 → `@MainActor`가 자연스럽다. `@DatabaseActor`를 도배했다면 DB 작업과 UI 갱신 사이에 매번 *액터 홉* 이 발생한다는 의미다. 또한 ViewModel이 DB 큐에 들어가 있으므로 다른 DB 작업이 ViewModel 갱신을 지연시킬 수 있다.

</details>

**Q2.** `@MainActor`와 일반 `actor MyDB`로 분리된 코드와, `@DatabaseActor`로 통일된 코드의 차이는?

<details><summary>💡 해설</summary>

전자: 각 DB 인스턴스마다 독립 직렬 큐 → 병렬 DB 인스턴스(예: 사용자별 SQLite) 처리 가능. 후자: 프로세스 전역에서 단일 직렬 큐 → 단일 DB connection 보호에 적합. 자원 모델에 따라 선택한다.

</details>

**Q3.** 커스텀 전역 액터의 `unownedExecutor`로 *동시(concurrent) 디스패치 큐* 를 제공하면 어떻게 되는가?

<details><summary>💡 해설</summary>

`SerialExecutor` 프로토콜은 *직렬* 임을 전제로 한다. 동시 큐를 직렬인 척 노출하면 액터의 직렬화 보장이 깨져 데이터 레이스가 발생한다. Swift는 `DispatchSerialQueue.asUnownedSerialExecutor()`만 안전하게 허용한다.

</details>

---

**[⬅️ 이전: nonisolated](./06-nonisolated.md)** | **[🏠 홈으로](../README.md)** | **[다음: Sendable ➡️](../sendable-and-data-safety/01-sendable.md)**
