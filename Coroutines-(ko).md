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
계속 비유하자면, `await()` 은 특정 계산이 완료되고 그 결과를 반환할 때 까지 중단하는 중단 함수가 될 수 있다. (물론, `async {}` 블록에서 호출 가능한 함수도 되고)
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
