## Coroutines
[관련 작성 예제 보기]()

(Kotlin 1.1 에서 실험적 적용)
어떤 API 들은 긴 시간이 걸리는 연산을 수행한다. (네트워크 호출, 파일 탐색, CPU 혹은 GPU 를 많이 사용하는 작업 등등) 그리고 그것들은 작업이 끝날때까지 호출자를 블록한다. Coroutine 은 스레드를 블록하는 것을 회피하고, 쉽고 조절 가능한 연산으로 대체해 준다: 코루틴 서스펜션

Coroutine 은 비동기의 복잡함을 라이브러리로 넣음으로써 보다 단순화 시켜준다. 프로그램의 로직은 Coroutine 에서 순차적으로 표현되며, Coroutine 라이브러리가 하부에서 우리를 위해 비동기 관련 처리를 수행한다. 라이브러리는 사용자 코드에서 관련된 부분들을 콜백으로 래핑하고, 관련 이벤트를 구독하고, 서로 다른 스레드에서의 실행을 스케쥴링 한다.(심지어 서로 다른 머신에서 까지도) 코드는 마치 순차적으로 실행하는 것과 같이 남아있게 된다.

다른 언어들에서 이용가능한 비동기 매커니즘들은 코틀린의 Coroutine 을 통해서 라이브러리화되어 구현될 수 있다. 이것은 C#과 ECMAScript 의 `async/await` 과 Go 의 `channels` 그리고 `select` 그리고 C# 과 Python 의 `generators/yield` 를 포함한다. 이런 구성을 제공하는 라이브러리는 아래 설명을 참고하자.

### Blocking 과 Sespending
기본적으로, Coroutine 은 스레드의 블록킹 없이 수행이 정지될 수 있는 계산들이다. 스레드를 블록킹하는 것은 종종 비싼 연산이며 많은 부하 상황에서는 더욱 그렇다. 왜냐하면 상대적으로 적은 수의 스레드들 만을 실제적으로 유지할 수 있기 때문에, 그것들 중 하나를 블록킴하는 것은 중요한 어떤 태스크들이 지연될 것임을 의미한다.

반면 Coroutine 의 일시 중단은 거의 무료에 가깝다. 스레드 간 컨텍스트 스위칭은 물론 OS 의 어떠한 관여도 필요치 않다. 그리고 무엇보다도, 일시 중단은 사용자 라이브러리를 통해 넓은 범위로 컨트롤 될 수 있다: 라이브러리 개발자로서, 우리는 중단 상황에 어떤 일이 일어날 것인가를 결정할 수 있고, 요구사항에 따라서 최적화/로깅/인터셉터 등의 것들에 대해 결정할 수 있다.

또 다른 점은 무작위로 아무 곳에서나 중단될 수는 없고, **suspension points** 라고 불리는 부분들에서만 중단될 수 있다는 점이다. 이것들은 특별히 **marked functions** 라고 불린다.

### 함수 중단
중단은 우리가 특별한 지시자인 `suspend` 가 붙은 함수를 호출할 때 발생한다.
```kotlin
suspend fun doSomething(foo: Foo): Bar {
    ...
}
```
이러한 함수는 `suspending functions` 라고 불리는데, 그것들을 호출하는 것이 Coroutine을 중단할 수 있기 때문이다 (라이브러리가 요구되는 결과가 이미 가용한지 확인 후 중단 없이 진행될 수 있을지 결정할 수 있다). 중단 함수는 파라미터들을 받을 수 있고, 일반적인 함수들과 같은 방식으로 값을 반환할 수 있지만 이러한 함수들은 Coroutine 이나 다른 중단 함수들로부터만 호출될 수 있다. 사실, Coroutine 을 시작 시키기 위해서는 적어도 하나의 중단 함수가 필요하며 보통 익명이다(중단 람다). 예제로 단순화된 `async()` 함수를 살펴보자. (kotlinx.coroutines 라이브러리)
```kotlin
fun <T> async(block: suspend () -> T)
```
위 `async()` 는 보통의 함수이지만(중단 함수가 아님) `block()` 파라미터가 `suspend` 지시자가 붙은 함수타입을 가지고 있다(`suspend () -> T`). 그러므로 우리가 `async()` 로 람다를 넘기면 그것은 **중단 람다**가 되는 것이고 우리는 그지점에서 중단 함수를 호출할 수 있다.
```kotlin
async {
    doSomething(foo)
    ...
}
```
계속 비유하자면, `await()` 은 특정 계산이 완료되고 그 결과를 반환할 때 까지 중단하는 중단 함수가 될 수 있다. (물론, `async {}` 블록에서 호출 가능한 함수이다.)
```kotlin
async {
    ...
    val result = computation.await()
    ...
}
```
`kotlinx.coroutines` 에서 실제로 `async/await` 함수가 어떻게 동작하는지에 대한 정보는 [이곳](https://github.com/Kotlin/kotlinx.coroutines/blob/master/coroutines-guide.md#composing-suspending-functions) 에서 찾을 수 있다.

`await()` 과 `doSomething()` 같은 중단 함수들은 `main()` 과 같은 일반 함수에서 호출될 수 없음을 기억하자.
```kotlin
fun main(args: Array<String>) {
    doSomething() // ERROR: Suspending function called from a non-coroutine context 
}
```
또한 중단함수는 가상함수가 될 수 있고, 만약 오버라이드 될 때는 `suspend` 지시자도 함께 명시되어야 한다.
```kotlin
interface Base {
    suspend fun foo()
}

class Derived: Base {
    override suspend fun foo() { ... }
}
```

### @RestrictsSuspension annotation
확장 함수 (람다 포함) 역시 일반 함수와 마찬가지로 `suspend` 로 지정 될 수 있다. 이것은 DSL 이나 사용자가 확장한 다른 API의 생성을 활성화한다. 몇몇 경우에서 라이브러리 개발자는 사용자가 Coroutine 을 중단하는 새로운 방법을 추가하는 것을 방지해야할 필요가 있다.

이렇게 하기 위해서, **@RestrictsSuspension** 어노테이션이 사용될 수 있다. 리시버 클래스나 인터페이스 `R` 에 이 어노테이션이 붙으면, 모든 중단 확장 함수들은 `R` 의 멤버 혹은 그것의 확장 함수로 위임되어야 한다. 확장 함수는 서로 무한정 위임될 수 없기 때문에(프로그램이 끝나지 않음), 이러한 제약은 모든 중단이 라이브러리 개발자가 완전히 통제할 수 있는 `R`의 멤버를 호출함으로써 발생하는 것을 보장한다.

이것은 드문 케이스에 적절한데, 모든 중단이 라이브러리 안에서 특별한 방법으로 처리될 때가 그 경우이다. 예를들어, 아래 설명한 `buildSequence()`함수를 통한 제너레이터를 구현할 때, 우리는 Coroutine 에서 어떠한 중단 호출이라도 결국 `yield()` 혹은 `yieldAll()` 이 호출됨을 확실히 해야한다. 이것이 바로 `SequenceBuilder` 가 `@RestrictsSuspension` 어노테이션이 붙은 이유이다.
```kotlin
@RestrictsSuspension
public abstract class SequenceBuilder<in T> {
    ...
}
```

### Coroutine 의 내부 동작
이 챕터에서 Coroutine 이 하부에서 어떻게 동작하는지에 대한 모든것을 설명하지는 않을 것이다. 하지만 어떤일이 실제로 발생하는지에 대한 아이디어의 전달은 중요하다고 생각한다.

Coroutine 은 오로지 컴파일 기술을 통해 구현되었다. (VM 이나 OS 지원은 필요치 않다) 그리고 중단은 코드 변형을 통해서 동작한다. 기본적으로, 모든 중단 함수는(최적화가 적용되겠지만 여기서 그 내용을 다루진 않겠다) State machine 으로 변형되는데, 이는 중단 호출에 부합하는 상태를 나타낸다. 중단 직전에 컴파일러에 의해 생성된 클래스의 필드에 현재 로컬 변수들의 상태가 쓰여진다. Coroutine 이 재개되면, 로컬 변수들은 복구되고 State machine 은 중단 직후 시점으로 이동하여 계속 수행된다.

중단된 Coroutine 은 그 중단 상태와 로컬 변수들의 정보를 갖는 오브젝트로 저장되고 전달될 수 있다. 그런 오브젝트의 타입은 `Continuation` 이며, 여기서 설명하는 전반적인 코드 변형은 전통적인 [Continuation-passing style](https://en.wikipedia.org/wiki/Continuation-passing_style) 을 따른다. 따라서, 중단 함수는 하부에서 부가적인 `Continuation` 타입의 파라미터를 취한다.

Coroutine 이 어떻게 동작하는지에 대한 더 자세한 내용은 [Design document](https://github.com/Kotlin/kotlin-coroutines/blob/master/kotlin-coroutines-informal.md) 에서 확인 가능하다. 다른 언어들(C#, ECMAScript 2016 같은)의 async/await 같은 표현이 Kotlin Coroutine 만큼 일반적으로 구현되어 있진 않지만 여기서도 동일하게 적용된다.

### Coroutine 의 실험 상태
Coroutine 의 디자인은 실험적이다. 이는 다음 배포 시 변경될 수 있음을 의미한다. Kotlin 1.1 에서 Coroutine 을 컴파일하면 기본적으로 경고가 발생한다. **The feature "coroutines" is experimental.** 경고를 제거하기 위해서, **opt-in flag** 를 명시할 필요가 있다.

그 실험적인 상태로 인해서, 표준 라이브러리의 Coroutine 관련 API 는 `kotlin.coroutines.experimental` 패키지에 위치해 있다. 디자인이 확정되고 실험적인 상태를 끝내게 되면, 최종 API 는 `kotlin.coroutines` 로 옮겨질 것이다. 그리고 실험 적용되었던 패키지는 하위 호환을 위해 유지될 것이다.(아마도 별도의 arifact 로. e.g. maven artifact)

**중요**: 우리는 라이브러리 개발자가 동일한 규칙을 따를 것을 추천하다. Coroutine 기반의 API를 노출하는 패키지 마지막에 "experimental" 을 붙여서 라이브러리가 binary compatible 하도록 만들어라(`com.example.experimental). 최종 API 가 배포되면, 다음의 단계를 따르면 된다.

- 모든 API 를 `com.example` 로 옮기자. (패키지 마지막의 experimental 제거)
- 하위 호환성을 위해서 experimental 패키지는 유지

이것은 라이브러리 사용자의 마이그레이션 문제를 최소화 시켜줄 것이다.

### 표준 API
Coroutine은 세가지 주 요소로 이루어 진다.
- 언어 지원(위에 언급한 중단 함수 같은)
- 코틀린 표준 라이브러리의 저수준 Core API
- 사용자 코드에서 바로 사용할 수 있는 고수준 API

### 저수준 API: kotlin.coroutines
저수준 API 는 상대적으로 작고 고수준 라이브러리의 생성 이외의 목적으로 사용되어서는 안된다. 그것은 두개의 주 패키지들로 구성된다.
- kotlin.coroutines.experimental 의 메인 타입들과 원시 타입들
  - `createCoroutine()`
  - `startCoroutine()`
  - `suspendCoroutine()`
- kotlin.coroutines.experimental.intrinsics 의 더 낮은 레벨의 intrinsics
  - `suspendCoroutineOrReturn`

이러한 API 들의 더 자세한 사용법은 [이곳](https://github.com/Kotlin/kotlin-coroutines/blob/master/kotlin-coroutines-informal.md)에서 찾을 수 있다.

### kotlin.coroutines 의 Generators API
제공되는 유일한 **애플리케이션 수준** 의 함수들은 `kotlin.coroutines.experimental` 의 아래 함수들이다.
- buildSequence()
- buildIterator()

이것들은 `kotlin-stdlib` 에 위치하는데, 이것들이 Sequence 와 관련이 있기 때문이다. 사실, 이러한 함수들은(여기선 우리 스스로 `buildSequence()` 로만 제한) generators 를 구현한다. (손쉽게 지연 시퀀스를 생성할 수 있도록 지원하는)
```kotlin
val fibonacciSeq = buildSequence {
    var a = 0
    var b = 1

    yield(1)

    while (true) {
        yield(a + b)

        val tmp = a + b
        a = b
        b = tmp
    }
}
```
이것은 지연을 생성하며, 잠재적으로 무한 피보자치 시퀀스를 만들며, `yield()`함수의 호출에 의한 연속된 피보나치 수를 발생시키는 Coroutine 을 생성함으로써 그 동작을 수행한다. 이러한 시퀀스의 매 단계를 순회할 때 우리는 Coroutine 을 다음 수를 발생시키는 부분을 실행하게 된다. 그러므로 우리는 이 시퀀스로부터 유한한 수의 목록을 얻을 수 있다. `fibonacciSeq.take(8).toList()` 은 '[1, 1, 2, 3, 5, 8, 13, 21]` 의 유한 시퀀스를 만들어낸다. Coroutine 을 이용하여 이렇게 저비용으로 쉽게 시퀀스를 구현해 낼 수 있다.

그러한 시퀀스의 참된 지연을 보여주기위해서, `buildSequence()` 의 디버그용 출력을 확인해보자.
```kotlin
val lazySeq = buildSequence {
    print("START ")
    for (i in 1..5) {
        yield(i)
        print("STEP ")
    }
    print("END")
}

// Print the first three elements of the sequence
lazySeq.take(3).forEach { print("$it ") }
```
위 코드를 실행하여 처음 세개의 항목만 출력하는지 확인하자. 수들은 `STEP` 이 중간에 계속적으로 나함께 나타난다. 이것은 로직의 흐름이 사실상 지연됨을 나타낸다. `1` 을 출력하기위해서 우리는 처음 `yield(i)` 까지만 실행했다 (`START` 호출 후에). 그리고 `2`를 출력하기 위해서 다음번 `yield(i)`까지 진행했다.(그 이전에 `STEP` 출력 후) `3`도 마찬가지다. 그리고 그 이후엔 `STEP`이 출력되지 않았다 (`END` 도 역시 미출력).
이것은 우리가 해당 시퀀스에서 이후의 항목을 요청하지 않았기 때문이다.

컬렉션이나 값의 시퀀스를 한번에 산출하기 위해서는 `yieldAll()` 함수를 사용할 수 있다.
```kotlin
val lazySeq = buildSequence {
    yield(0)
    yieldAll(1..10) 
}

lazySeq.forEach { print("$it ") }
```

`buildIterator()` 는 지연된 이터레이터를 반환한다는 점만 제외하면 `buildSequence()` 와 유사하게 동작한다.

`buildSequence()` 에 넣을 수 있는 사용자 정의 값 산출 로직중 하나는 `SequenceBuilder` 클래스에 중단 확장 함수를 작성하는 것이다. (that bears the @RestrictsSuspension annotation described above)
```kotlin
suspend fun SequenceBuilder<Int>.yieldIfOdd(x: Int) {
    if (x % 2 != 0) yield(x)
}

val lazySeq = buildSequence {
    for (i in 1..10) yieldIfOdd(i)
}
```

### kotlinx,coroutines의 다른 고수준 API 들
코틀린 표준 라이브러리에서 Coroutine 과 관련된 Core API 들만 이용 가능하다. 이것은 대부분 사용될법한 Coroutine 기반의 라이브러리들인 Core primitives 와 인터페이스들로 구성된다.

대부분의 Coroutine 기반의 애플리케이션 레벨 API 들은 별도의 분리된 라이브러리로 배포된다: kotlinx.coroutines.  
이 라이브러리는 다음을 지원한다.
- `kotlinx-coroutines-core`를 이용한 플랫폼에 의존적이지 않은 비동기 프로그래밍
  - 이 모듈은 `select` 와 다른 편리한 원시 타입들을 지원하는 Go 에서와 같은 채널을 지원한다.
  - 이 라이브러리에 대한 전체적인 가이드는 [여기](https://github.com/Kotlin/kotlinx.coroutines/blob/master/coroutines-guide.md)에서 확인 가능하다.
- JDK8의 `CompletableFuture` 기반 API : `kotlinx-coroutines-jdk8`
- JDK7 이상에서 Non-blocking IO(NIO) 기반의 API : 'kotlinx-coroutines-nio`
- Swing 지원(`kotlinx-coroutines-swing`), JavaFx(`kotlinx-coroutines-javafx`)
- RxJava 지원('kotlinx-coroutines-rx`)

이 라이브러리들은 일반적인 태스크들을 쉽게 만들어주는 편의를 위한 API들과 Coroutine 기반의 라이브러리를 만드는 방법에 대한 End-To-End 예제들을 포함하고 있다.