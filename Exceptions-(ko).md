## 예외
### 예외 클래스
Kotlin 의 모든 예외 클래스들은 `Throwable` 클래스의 파생 클래스들이다. 모든 예외는 메시지와 스택 트레이스와 부가적으로 원인을 가지고 있다.

예외 오브젝트를 던지기 위해서, `throw` 표현식을 사용해라.
```kotlin
throw MyException("Hi There!")
```
예외를 잡기 위해서 `try` 표현식을 사용하자.
```kotlin
try {
    // some code
}
catch (e: SomeException) {
    // handler
}
finally {
    // optional finally block
}
```
여기엔 없을수도 있고, 하나 이상의 **catch** 블록이 있을 수 있다. **finally** 블록은 생략될 수 있다. 하지만 적어도 **catch** 혹은 **finally** 블록 둘 중 하나는 존재 해야 한다.

### Try 는 표현식이다.
**try** 는 표현식이며 반환값을 가질 수 있다.
```kotlin
val a: Int? = try { parseInt(input) } catch (e: NumberFormatException) { null }
```
**try** 표현식의 반환값은 **try** 블록의 마지막 표현식이거나 **catch** 블록(혹은 블록들)의 마지막 표현식이다. **finally** 블록의 내용은 표현식의 결과에 영향을 미치지 못한다.

### Checked Exceptions
Kotlin 은 checked exception 을 가지고 있지 않다. 여기엔 많은 이유가 있지만 간단한 예제 하나를 보여주겠다.

다음은 `StringBuilder` 클래스에 의해 구현된 JDK 인터페이스 예제이다.
```java
Appendable append(CharSequence csq) throws IOException;
```
메서드 형식이 나타내는것이 무엇인가? 그것은 매번 내가 무언가(`StringBuilder`, 로그관련이나, 콘솔 등등)에 문자열을 붙일 때 마다 이러한 `IOExceptions` 을 잡아야 함을 의미한다. 왜야? 이유는 이것이 IO (`Writer` 도 `Appendable` 을 구현한다) 작업을 수행하기 때문이다. 그러므로 이것을 아래와 같은 형식의 코드를 모든 곳에 만들어낸다.
```java
try {
    log.append(message)
}
catch (IOException e) {
    // Must be safe
}
```
그리고 이건 좋지 않다. (Effective Java, Item 65 : Don't ignore exceptions 참고)

Bruce Eckel은 **Java 에 Checked Exception 이 필요한가?** 에서 다음과 같이 말한다.
> 작은 프로그램에서 실험해보면 예외 처리의 요구가 개발자 생산성과 코드 품질을 모두 높인다는 결론을 얻게 된다. 하지만 큰 소프트웨어 프로젝트는 다른 결과를 제시한다. 그것은 생산성 저하와 거의 혹은 전혀 증가하지 않는 코드 품질이다.

이런 종류의 다른 인용구들은 다음과 같다.
[Java's checked exceptions were a mistake](http://radio-weblogs.com/0122027/stories/2003/04/01/JavasCheckedExceptionsWereAMistake.html) (Rod Waldhoff)
[The Trouble with Checked Exceptions](http://www.artima.com/intv/handcuffs.html) (Anders Hejlsberg)

### Nothing 타입
Kotlin 에서 `throw` 는 표현식이다. 그러므로 여러분은 표현식으로써 사용 가능하며, 예를 들면 Elvis 표현의 한 부분으로써 사용 할 수 있다.
```kotlin
val s = person.name ?: throw IllegalArgumentException("Name required")
```
`throw` 표현식의 타입은 특수한 타입인 `Nothing` 이다. 이 타입은 값을 가지고 있지 않으며 절대 도달할 수 없는 코드 위치를 표시하기 위해 사용된다. 여러분의 코드에서 여러분은 절대 반환하지 않는 함수에서 `Nothing` 을 사용할 수 있다.
```kotlin
fun fail(message: String): Nothing {
    throw IllegalArgumentException(message)
}
```
여러분이 이 함수를 부르면 컴파일러는 이 호출 이후로 더이상 실행 흐름이 이어지지 않을 것을 알 것이다.
```kotlin
val s = person.name ?: fail("Name required")
println(s)     // 's' is known to be initialized at this point
```
여러분이 이 타입을 만날 수 있는 다른 경우는 타입 추론이다. 이 타입의 Nullable 변형은 `Nothing?` 이며, 오직 하나의 가능한 값을 갖는데 그 값은 `null` 이다. 만약 여러분이 `null` 추론된 타입의 값의 초기값으로 `null` 을 사용하면, 구체적인 타입을 알기위한 더 자세한 정보가 없게되고, 컴파일러는 `Nothing?` 타입을 추론할 것이다.
```kotlin
val x = null           // 'x' has type `Nothing?`
val l = listOf(null)   // 'l' has type `List<Nothing?>
```

### Java Interoperability
Java interoperability section 의 예외 부분을 참고하자.