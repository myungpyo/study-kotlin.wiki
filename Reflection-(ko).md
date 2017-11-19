## 리플렉션
리플렉션은 실행시간에 여러분 프로그램의 구조를 introspecting 하는 것을 허용하기 위한 언어와 라이브러리가 제공하는 기능 세트이다.
Kotlin 은 언어에서 함수와 속성을 first-class citizen 으로 만들고, 그것들을 introspecting 하는 것은 단순히 함수형 혹은 리액티브 스타일과 밀접하게 interwined 되어 있다.
> Java 플랫폼에서 리플렉션 기능들을 사용하기 위해 필효한 런타임 컴포넌트는 별도의 JAR 파일로 배포된다.(kotlin-reflect.jar). 이것은 리플렉션 기능을 사용하지 않는 애플리케이션에 요구되는 런타임 라이브러리 용량을 줄이기 위한 의도이다. 만약 여러분이 리플렉션을 사용한다면, 해당 .jar 파일이 여러분 프로젝트의 클래스패스에 추가되어야 함을 기억하자.

### 클래스 레퍼런스
가장 기본적인 리플렉션 기능은 Kotlin 클래스의 런타임 레퍼런스를 가져오는 것이다. 정적으로 알려진 Kotlin 클래스 레퍼런스를 얻기위해서 여러분은 class 리터럴 문법을 사용하면 된다.
```kotlin
val c = MyClass::class
```
레퍼런스는 타입 KClass 의 값이다.  
Kotlin 클래스 레퍼런스는 Java 클래스 레퍼런스와 다름을 알아두자. Java 클래스 레퍼런스를 얻기 위해서는 `KClass` 인스턴스의 `.java` 속성을 사용하자.

### Bound 클래스 레퍼런스 (Kotlin 1.1부터)
여러분은 특정 오브젝트의 클래스 레퍼런스를 얻기위해서 오브젝트를 리시버로 하여 동일한 `::class` 문법을 사용할 수 있다.
```kotlin
val widget: Widget = ...
assert(widget is GoodWidget) { "Bad widget: ${widget::class.qualifiedName}" }
``` 
여러분은 `GoodWidget` 혹은 `BadWidget` 과 같이 리시버 표현식(`Widget`)과 무관하게 어떤 오브젝트의 정확한 클래스 레퍼런스를 얻게된다. 

### 함수 레퍼런스
우리가 아래와같은 명명된 함수를 갖는다면:
```kotlin
fun isOdd(x: Int) = x % 2 != 0
```
우리는 손쉽게 그것을(`isOdd(5)`) 직접 호출할 수 있지만, 값으로써 전달 할 수도 있다 (예를 들어 다른 함수로).
이렇게 하기 위해서 우리는 `::` 연산자를 사용한다.
```kotlin
val numbers = listOf(1, 2, 3)
println(numbers.filter(::isOdd)) // prints [1, 3]
```
여기서 `::isOdd`는 함수 타입 `(Int) -> Boolean` 의 값이다.

`::` 는 컨텍스트를 통해 타입이 예측가능하다면 오버로드된 함수에 사용될 수 있다. 예를들어
```kotlin
fun isOdd(x: Int) = x % 2 != 0
fun isOdd(s: String) = s == "brillig" || s == "slithy" || s == "tove"

val numbers = listOf(1, 2, 3)
println(numbers.filter(::isOdd)) // refers to isOdd(x: Int)
``` 
대안으로, 여러분은 메서드 레퍼런스를 변수에 명시적으로 타입을 지정하여 제공함으로써 필요한 컨텍스르를 제공할 수 있다.
```kotlin
val predicate: (String) -> Boolean = ::isOdd   // refers to isOdd(x: String)
```
만약 우리가 클래스 멤버나 확장함수를 사용할 필요가 있다면, 클래스를 명시하여 나타낼 필요가 있다.
`String::toCharArray` 는 우리에게 `String`: `String.() -> CharArray` 타입 확장함수를 전달해준다.

### 예제 : 함수 합성
다음 함수를 살펴보자.
```kotlin
fun <A, B, C> compose(f: (B) -> C, g: (A) -> B): (A) -> C {
    return { x -> f(g(x)) }
}
```