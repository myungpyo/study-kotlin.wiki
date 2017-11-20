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
위 함수는 전달 된 두 함수의 합성을 반환한다.: `compose(f, g) = (f(g(*)))`. 이제 여러분은 callable reference 에 그것을 적용할 수 있다.
```kotlin
fun length(s: String) = s.length

val oddLength = compose(::isOdd, ::length)
val strings = listOf("a", "ab", "abc")

println(strings.filter(oddLength)) // Prints "[a, abc]"
```

### 속성 레퍼런스
Kotlin 에서 first-class 오브젝트로써 속성에 접근하기 위해서 `::` 연산자 또한 사용할 수 있다.
```kotlin
val x = 1

fun main(args: Array<String>) {
    println(::x.get()) // prints "1"
    println(::x.name)  // prints "x"
}
```
`::x` 표현은 타입 `KProperty>Int>` 의 속성 오브젝트를 평가해서 `get()` 으로 그 값을 읽거나 `name` 속성으로 속성 이름을 가져올 수 있게 해준다. 더 자세한 정보를 위해서는 [KProperty class](http://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-property/index.html) 문서를 참고하자.

변경 가능한 속성 `var y = 1` 에서 `::y` 는 `set()` 메서드를 갖는 `KMutableProperty<Int>` 타입의 값을 반환한다.
```kotlin
var y = 1

fun main(args: Array<String>) {
    ::y.set(2)
    println(y) // prints "2"
}
```

파라미터가 없는 함수가 전달 될 수 있는 경우, 속성 참조가 사용될 수 있다.
```kotlin
val strs = listOf("a", "bc", "def")
println(strs.map(String::length)) // prints [1, 2, 3]
```

클래스 멤버 속성에 접근하기 위해서 우린 클래스 명을 사용한다.
```kotlin
class A(val p: Int)

fun main(args: Array<String>) {
    val prop = A::p
    println(prop.get(A(1))) // prints "1"
}
```

확장 속성에 대해서는
```kotlin
val String.lastChar: Char
    get() = this[length - 1]

fun main(args: Array<String>) {
    println(String::lastChar.get("abc")) // prints "c"
}
```

### Java 리플렉션과 상호 운용
Java 플랫폼에서 표준 라이브러리는 Java 리플렉션 오브젝트와 상호 매핑을 위한 리플렉션 클래스 확장을 포함한다. (`kotlin.reflect.jvm` 패키지 참조). 예를들어, Kotlin 속성을 위해서 getter 로 동작하는 backing field 나 Java method 를 찾을 때, 여러분은 아래와 같이 할 수 있다.
```kotlin
import kotlin.reflect.jvm.*
 
class A(val p: Int)
 
fun main(args: Array<String>) {
    println(A::p.javaGetter) // prints "public final int A.getP()"
    println(A::p.javaField)  // prints "private final int A.p"
}
```
Java 클래스에 상응하는 kotlin 클래스를 얻기위해서는 `.kotlin` 확장 속성을 사용하라.
```kotlin
fun getKClass(o: Any): KClass<Any> = o.javaClass.kotlin
```

### 생성자 참조
생성자들은 메서드나 속성과같이 참조될 수 있다. 그것들은 생성자와 동일한 파라미터를 취하거나 적절한 타입의 오브젝트를 반환하는 함수타입이 예상될 경우 언제든 사용할 수 잇다. 생성자들은 `::` 연산자를 사용하여 참조되며 클래스명을 붙인다. 다음과 같은 파라미터가 없고 반환 타입이 `Foo` 인 함수를 생각해보자.
```kotlin
class Foo

fun function(factory: () -> Foo) {
    val x: Foo = factory()
}
```
`::Foo` 를 사용하여, 클래스 Foo 의 아규먼트 없는 생성자를 아래와같이 손쉽게 호출할 수 있다.
```kotlin
function(::Foo)
```

### Bound 함수와 속성 레퍼런스 (Kotlin 1.1 부터)
여러분은 특정 오브젝트의 인스턴스 메서드를 나타낼 수 있다.
```kotlin
val numberRegex = "\\d+".toRegex()
println(numberRegex.matches("29")) // prints "true"
 
val isNumber = numberRegex::matches
println(isNumber("29")) // prints "true"
```
`matches` 메서드를 직접 호출하는 것 대신에 우리는 그 레퍼런스를 저장할 수 있다. 그런 레퍼런스는 그 리시버에 연결된다. 이것은 직접 호출 되거나(위 예처럼) 함수타입 표현이 예상되는 부분에 사용될 수 있다.
```kotlin
val strings = listOf("abc", "124", "a70")
println(strings.filter(numberRegex::matches)) // prints "[124]"
```
Bound 된 타입과 그에 상응하여 unbound 된 레퍼런스를 비교해보자. Bound 된 호출가능한 레퍼런스는 그것에 부착된 리시버를 가지며, 그렇기 때문에 리시버 타입은 더이상 파라미터가 아니다.
```kotlin
val isNumber: (CharSequence) -> Boolean = numberRegex::matches

val matches: (Regex, CharSequence) -> Boolean = Regex::matches
```

속성 참조 또한 Bound 될 수 있다.
```kotlin
val prop = "abc"::length
println(prop.get())   // prints "3"
```