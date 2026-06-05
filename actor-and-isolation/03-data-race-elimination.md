# 데이터 레이스 제거 — 컴파일러가 잡는 격리 위반

---

## 🎯 핵심 질문
- Swift 6의 데이터 레이스 안전성은 정확히 무엇을 보장하는가?
- `-strict-concurrency=complete`는 어떤 검사를 추가하는가?
- Rust의 `Send`/`Sync` 정적 검사와 Swift의 격리 검사는 어떻게 다른가?
- Go의 채널 + race detector와 비교하면 어디가 강하고 어디가 약한가?
- Sendable 프로토콜은 컴파일러가 어떻게 추론·강제하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "데이터 레이스는 런타임에야 드러난다"

전통적 언어에서 데이터 레이스는 거의 항상 런타임 현상이다. 운이 좋으면 Thread Sanitizer가 잡지만, 그것조차 **그 경로가 실행되어야** 검출된다. 드물게 발생하는 레이스는:

- CI에서 한 번 통과 → 프로덕션에서 한 달에 한 번 크래시
- 디버그 빌드에서 안 보임 → 릴리스 최적화 후 발생
- 재현 어려움 → 며칠짜리 디버깅

따라서 "런타임 검출 도구"는 근본적으로 사후 대응이다. 데이터 레이스는 **존재 자체가 정의되지 않은 동작(UB)**이므로, 컴파일 타임에 차단되어야 한다.

### 해법: 격리 + Sendable의 정적 검사

Swift 6는 다음을 **컴파일 에러**로 만든다:

1. Actor 격리 위반 (외부에서 actor 상태에 sync 접근)
2. Non-Sendable 값을 격리 경계 너머로 전송
3. `@Sendable` 클로저 안에서 가변 캡처
4. 글로벌 변수의 비안전한 공유

이 검사는 **0런타임 비용**으로 동작한다 — 코드가 컴파일되면, 데이터 레이스는 (unsafe escape hatch 없이는) 발생할 수 없다.

---

## 😱 잘못된 이해

### Before: "Swift 6는 그냥 actor를 강제하는 거잖아"

**패턴 1: "actor만 쓰면 자동으로 안전하다"**

```swift
actor Cache { var dict: [String: NSMutableString] = [:] }
let c = Cache()
let s = NSMutableString(string: "hi")
await c.dict["k"] = s     // dict 자체는 격리되지만...
s.append(" world")        // ❌ s는 actor 밖에서 변경 가능
```
컨테이너가 격리되어도 **참조 타입 원소**가 mutable이면 레이스가 가능하다. `NSMutableString`은 `Sendable`이 아니므로 strict mode에서 경계 통과 자체가 에러.

**패턴 2: "let으로만 캡처하면 @Sendable 클로저는 안전하다"**

```swift
class Box { var v = 0 }
let box = Box()
Task { box.v += 1 }       // ❌ Box는 non-Sendable class
```
`let` 캡처여도 참조하는 **객체가 Sendable이 아니면** 에러.

**패턴 3: "Thread Sanitizer만 통과하면 데이터 레이스 없다"**

TSan은 **실행된 경로**만 검출한다. 1% 확률 코드 경로는 100번 실행해도 1번 캐치. 정적 검사는 그 경로 존재만으로 에러.

**패턴 4: "Rust의 Send/Sync랑 똑같은 거 아닌가"**

비슷한 목표지만 메커니즘이 다르다. Rust는 **소유권 + 차용**으로 "한 시점에 가변 참조는 하나뿐"을 보장. Swift는 **격리 도메인**으로 "한 시점에 가변 상태에 진입하는 task는 하나뿐"을 보장. (자세한 대조는 아래에서.)

---

## ✨ 올바른 이해와 패턴

### After: 격리 + Sendable이 만드는 정적 안전망

**패턴 A: Sendable 적합성을 명시**

```swift
struct Point: Sendable {
    let x: Double
    let y: Double
}

actor Canvas {
    func draw(_ p: Point) { /* ... */ }
}

let canvas = Canvas()
let p = Point(x: 0, y: 0)
await canvas.draw(p)        // OK: Point는 Sendable
```

**패턴 B: 자동 Sendable 추론**

```swift
struct Color { let r, g, b: UInt8 }  // 모든 멤버가 Sendable이면 자동 Sendable
```
컴파일러는 `public` 아닌 struct/enum의 Sendable 적합성을 자동 추론한다.

**패턴 C: `@unchecked Sendable` — 자체 동기화를 갖춘 타입**

```swift
final class Counter: @unchecked Sendable {
    private let lock = OSAllocatedUnfairLock<Int>(initialState: 0)
    func inc() { lock.withLock { $0 += 1 } }
}
```
컴파일러 검사를 끄지만, **개발자가 자체 동기화를 보장**한다고 선언.

**패턴 D: Region-based isolation (Swift 6)**

```swift
func transfer() async {
    let box = NonSendableBox()
    await actor1.consume(box)   // box가 actor1으로 "이전"됨
    // box.use()                // ❌ 이미 다른 region으로 이동
}
```
컴파일러는 non-Sendable 값의 "region"을 추적해, 한 region에서 다른 region으로 옮긴 뒤에는 원래 region이 접근하지 못하게 한다. Rust의 ownership move와 유사.

**패턴 E: 글로벌 변수는 격리 또는 immutable**

```swift
// ❌ Swift 6 strict mode
var cache: [String: String] = [:]

// ✅ 방법 1: 글로벌 actor 격리
@MainActor var cache1: [String: String] = [:]

// ✅ 방법 2: 불변
let cache2: [String: String] = ["a": "b"]

// ✅ 방법 3: 자체 동기화
let cache3 = OSAllocatedUnfairLock(initialState: [String: String]())
```

---

## 🔬 내부 동작 원리

1. **Sendable 검사 단계**: 타입 체크 중 컴파일러는 모든 격리 경계 횡단 호출에 대해 인자/반환값 타입이 `Sendable`인지 검사한다. struct/enum은 멤버가 모두 Sendable이면 자동 추론, class는 명시 필요.

2. **격리 경계 분류**:
   - Actor 경계
   - `@MainActor` 등 글로벌 actor 경계
   - `Task` 시작 시점
   - `withCheckedContinuation` 등 continuation 경계

3. **Region inference (SE-0414)**: 함수 본문 안에서 컴파일러는 "value region"을 추적한다. 한 region 안의 모든 값은 동일한 격리 도메인에서만 접근. region이 다른 도메인으로 이동(transfer)하면 원래 region은 그 값을 못 만진다.

4. **글로벌 변수 검사**: 모든 글로벌 `var`는 격리되거나 Sendable이거나 `nonisolated(unsafe)`여야 한다. Strict mode에서 위반은 에러.

5. **런타임 비용**: 위 검사는 모두 컴파일 타임. 런타임에는 hop 비용만 남는다. ARC, retain/release 외 추가 동기화 코드는 생성되지 않는다.

### Rust와의 대조

| 측면 | Rust | Swift |
|---|---|---|
| 핵심 메커니즘 | 소유권 + 차용 | 격리 도메인 + Sendable |
| 단일 가변 참조 보장 | borrow checker | actor 직렬 executor |
| 스레드 간 이동 가능성 | `Send` 트레이트 | `Sendable` 프로토콜 |
| 스레드 간 공유 가능성 | `Sync` 트레이트 | actor 격리 또는 `Sendable` |
| 추론 | 자동 (구조 기반) | 자동 (struct/enum) + 명시 (class) |
| 런타임 비용 | 0 | hop (~200ns) |
| Escape hatch | `unsafe` | `@unchecked Sendable`, `nonisolated(unsafe)` |

**핵심 차이**: Rust는 **컴파일러가 모든 가변 접근의 라이프타임을 추적**해서 race 자체를 정적으로 차단한다 (런타임 hop도 없음). Swift는 **actor가 직렬화를 런타임에 보장**하고, 컴파일러는 그 격리를 위반하지 않는지만 검사한다. Rust는 더 강력하지만 학습 곡선과 표현 제약이 크다.

### Go와의 대조

| 측면 | Go | Swift |
|---|---|---|
| 패턴 | "공유 메모리 대신 채널" | "공유 메모리를 격리" |
| 데이터 레이스 검출 | **런타임** race detector (`-race`) | **컴파일 타임** |
| 비용 | race detector: 메모리 5~10x, CPU 2~20x | 0 (컴파일 타임만) |
| 강제력 | 권고 (race detector 안 켜면 못 잡음) | 강제 (컴파일 에러) |

Go는 "관행"으로 통신을 강제하지만 mutable 공유를 막지는 않는다. 그래서 실수가 가능하고, race detector는 사후 검출.

---

## 💻 실험으로 확인하기

### 실험 1: 격리 위반은 컴파일 에러

```swift
actor Counter { var n = 0 }
let c = Counter()
c.n += 1
// error: actor-isolated property 'n' can not be mutated from
//        a non-isolated context
```

### 실험 2: non-Sendable 캡처는 컴파일 에러

```swift
class Mutable { var v = 0 }
let m = Mutable()
Task { m.v += 1 }
// error: capture of 'm' with non-sendable type 'Mutable'
//        in a `@Sendable` closure
```

### 실험 3: Region inference

```swift
actor Sink { func eat(_ b: Box) {} }
class Box { var v = 0 }

func go() async {
    let b = Box()
    await Sink().eat(b)
    // b.v = 1
    // error: value of non-Sendable type 'Box' accessed after being
    //        transferred; later accesses could race
}
```

### 실험 4: @unchecked Sendable

```swift
import os

final class TSCounter: @unchecked Sendable {
    private let lock = OSAllocatedUnfairLock(initialState: 0)
    func inc() { lock.withLock { $0 += 1 } }
    var value: Int { lock.withLock { $0 } }
}

let tc = TSCounter()
await withTaskGroup(of: Void.self) { g in
    for _ in 0..<1_000_000 { g.addTask { tc.inc() } }
}
print(tc.value)   // 1000000
```

### 실험 5: Sendable 자동 추론

```swift
struct A { let x: Int }       // 자동 Sendable
struct B { let a: A }         // 자동 Sendable
struct C { var ref: UIView }  // ❌ 자동 추론 안 됨 (UIView는 Sendable 아님)
```

---

## 📊 측정

| 측면 | Swift 6 strict | Rust | Go (race det.) |
|---|---|---|---|
| 데이터 레이스 검출 | 컴파일 타임 100% | 컴파일 타임 100% | 런타임 (실행 경로만) |
| 런타임 CPU 오버헤드 | hop ~200ns | 0 | 2–20x |
| 런타임 메모리 오버헤드 | continuation 프레임 | 0 | 5–10x |
| 빌드 시간 영향 | +5–15% | +20–50% (borrow check) | +0% |
| 표현력 손실 | 중 (Sendable 제약) | 큼 (borrow checker) | 적음 |
| Escape hatch 빈도 | 가끔 (`@unchecked`) | 빈번 (`unsafe`) | 자주 (Mutex) |

---

## 🤔 트레이드오프

**장점**:
- 컴파일러가 사실상 모든 데이터 레이스를 차단 (escape hatch 제외)
- 런타임 오버헤드는 hop뿐 (보통 200–300ns)
- 새 코드는 자연스럽게 안전한 패턴으로 유도
- C 라이브러리 interop에 `@unchecked Sendable`이라는 명확한 출구

**단점**:
- 레거시 코드 마이그레이션 부담 큼 (`@unchecked Sendable` 남발 위험)
- struct/enum 자동 추론과 class 명시의 비대칭이 헷갈림
- 글로벌 actor 격리가 strict mode에서 다소 침습적
- Region inference는 멘탈 모델이 어렵다

**선택 가이드**:
- 신규 프로젝트 → `-strict-concurrency=complete` 처음부터
- 기존 프로젝트 → `minimal` → `targeted` → `complete` 단계 마이그레이션
- C/Obj-C 경계 → `@unchecked Sendable` + 자체 동기화 검증

---

## 📌 핵심 정리

- Swift 6의 데이터 레이스 안전성은 **격리 + Sendable + region inference**의 합작.
- 검사는 컴파일 타임에 끝나고 런타임에는 hop만 비용으로 남는다.
- Rust의 소유권 검사와 목표는 같지만 메커니즘이 다르다 — Swift는 actor의 동적 직렬화를 정적 격리가 보호.
- Go의 race detector와 달리 **실행되지 않은 경로의 레이스도** 잡는다.

**다음 챕터**: 격리는 강력하지만 **actor는 재진입 가능**하다. await 사이에 상태가 바뀔 수 있다는 사실이 어떻게 새로운 종류의 race condition을 만드는지 본다.

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드가 Swift 6 strict mode에서 컴파일되지 않는 이유는?

```swift
final class Cache {
    var dict: [String: String] = [:]
}
let cache = Cache()
Task { cache.dict["a"] = "b" }
```

> 💡 `Cache`는 mutable class이므로 자동 Sendable이 아니다. `@Sendable` Task 클로저가 non-Sendable을 캡처하려 해서 에러. 해결: actor로 바꾸거나, `final` + 자체 락 + `@unchecked Sendable`.

**Q2.** `@unchecked Sendable`은 정당한 사용처가 무엇인가?

> 💡 (1) 자체 동기화(lock/atomic)를 갖춘 thread-safe 타입, (2) immutable이지만 컴파일러가 추론 못하는 경우(예: lazy initialization), (3) C 라이브러리 wrapper. 그 외에는 거의 모두 안전성 회피.

**Q3.** Rust의 `Sync`에 정확히 대응하는 Swift 개념은 무엇인가?

> 💡 직접 대응은 없다. Rust의 `Sync`는 "여러 스레드에서 동시에 참조 가능"을 뜻하는데, Swift는 그것 자체를 격리로 막는다 — actor 경계 안의 가변 상태는 한 번에 하나의 task만 본다. immutable한 `Sendable` 값은 사실상 `Sync`와 비슷하지만 메커니즘은 다르다.

---

<div align="center">

**[⬅️ 이전: Actor 격리 규칙](./02-actor-isolation.md)** | **[🏠 홈으로](../README.md)** | **[다음: reentrancy ➡️](./04-reentrancy.md)**

</div>
