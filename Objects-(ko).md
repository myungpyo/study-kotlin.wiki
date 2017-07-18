## Object Expressions and Declarations
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/Objects.kt)

때때로 우린 어떤 클래스에서 조금 변형된 오브젝트가 필요한데 명시적으로 새로운 서브클래스를 생성하고 싶진 않을 때가 있다. Java 에서는 이런 케이스를 익명 내부 클래스로 다룬다. Kotlin 이런류의 컨셉을 **object expressions** 와 **object declarations** 로 일반화 하였다.

### Object expressions
어떤 타입 (혹은 타입들) 로부터 상속된 익명 클래스의 오브젝트를 만들기 위해 다음과 같이 작성한다.
```kotlin
window.addMouseListener(object : MouseAdapter() {
    override fun mouseClicked(e: MouseEvent) {
        // ...
    }

    override fun mouseEntered(e: MouseEvent) {
        // ...
    }
})
```
만약 상위 클래스가 생성자를 가지고 있으면 적절한 생성자 파라미터가 전달되어야 한다. 다양한 슈퍼 타입이 사용된다면 : (colon) 뒤에 , (comma) 로 구분하여 명시되어야 한다.
```kotlin
open class A(x: Int) {
    public open val y: Int = x
}

interface B {...}

val ab: A = object : A(1), B {
    override val y = 15
}
```
언제든 슈퍼 타입까진 필요 없고 그저 오브젝트가 필요한 경우에는 다음과 같이 쓸 수 있다.
```kotlin
fun foo() {
    val adHoc = object {
        var x: Int = 0
        var y: Int = 0
    }
    print(adHoc.x + adHoc.y)
}
```
익명 오브젝트는 로컬 스코프, 그리고 private 정의에서만 사용될 수 있음을 알아두자. 만약 여러분이 public 함수의 반환 타입으로 익명 오브젝트를 사용하거나 public 속성의 타입으로 사용하면, 그 함수의 반환타입이나 속성의 실제 타입은 익명 오브젝트의 슈퍼타입으로 정의되거나, 여러분이 어떠한 슈퍼타입도 정의하지 않았다면 `Any`가 될 것이다. 익명 오브젝트에 추가된 멤버들은 접근이 불가할 것이다.
```kotlin
class C {
    // Private function, so the return type is the anonymous object type
    private fun foo() = object {
        val x: String = "x"
    }

    // Public function, so the return type is Any
    fun publicFoo() = object {
        val x: String = "x"
    }

    fun bar() {
        val x1 = foo().x        // Works
        val x2 = publicFoo().x  // ERROR: Unresolved reference 'x'
    }
}
```
Java의 익명 내부 클래스와 같이, object expression 의 코드는 함수 블록 외부의 변수에 접근 가능하다. (Java와 다른점은 외부의 변수가 final 변수로 제한되지 않는다는 점이다.)
```kotlin
fun countClicks(window: JComponent) {
    var clickCount = 0
    var enterCount = 0

    window.addMouseListener(object : MouseAdapter() {
        override fun mouseClicked(e: MouseEvent) {
            clickCount++
        }

        override fun mouseEntered(e: MouseEvent) {
            enterCount++
        }
    })
    // ...
}
```

### Object 선언
**Singleton** 은 아주 유용한 패턴이다. 그리고 Kotlin (Scala 이후로)은 Singleton 을 정의하는 것을 쉽게 만들었다.
```kotlin
object DataProviderManager {
    fun registerDataProvider(provider: DataProvider) {
        // ...
    }

    val allDataProviders: Collection<DataProvider>
        get() = // ...
}
```
이것은 오브젝트 선언이라 불린며 `object` 키워드를 붙인 이름을 가지고 있다. 변수 선언과 마찬가지로, 오브젝트 선언은 표현식이 아니며, 할당 연산은 우측에 올 수 없다. 

이런 오브젝트에 접근하기 위해서는 이름 자체를 사용하면 된다.
```kotlin
DataProviderManager.registerDataProvider(...)
```
이러한 오브젝트는 슈퍼타입을 가질 수 있다.
```kotlin
object DefaultListener : MouseAdapter() {
    override fun mouseClicked(e: MouseEvent) {
        // ...
    }

    override fun mouseEntered(e: MouseEvent) {
        // ...
    }
}
```
오브젝트 선언은 로컬이 될 수 없다.(함수 블록에서 바로 중첩되어 선언되는), 하지만 다른 오브젝트선언이나 내부클래스가 아닌곳에는 중첩될 수 있다.

### Companion Object
클래스 내부에서의 오브젝트 정의는 `companion` 키워드로 정의할 수 있다.
```kotlin
class MyClass {
    companion object Factory {
        fun create(): MyClass = MyClass()
    }
}
```
컴패니언 오브젝트는 단순히 클래이명을 이용하여 호출될 수 있다.
```kotlin
val instance = MyClass.create()
```
컴패니언 오브젝트의 이름은 `Companion` 이라는 이름으로 사용할 것이라면 생략될 수 있다.
```kotlin
class MyClass {
    companion object {
    }
}

val x = MyClass.Companion
```
컴패니언 오브젝트의 멤버들이 다른 언어들의 정적 멤버처럼 보인다 하더라도, 실행시간에 컴패니언 오브젝트들은 인터페이스를 구현한 오브젝트처럼 여전히 실제 오브젝트의 인스턴스 멤버라는 점을 기억하자.
```kotlin
interface Factory<T> {
    fun create(): T
}


class MyClass {
    companion object : Factory<MyClass> {
        override fun create(): MyClass = MyClass()
    }
}
```
하지만, JVM 환경에서는 `@JvmStatic` 어노테이션을 사용한다면 정적 메서드와 필드를 갖는 컴패니언 오브젝트 멤버를 가질 수 있다.

### object expressions 과 object declarations 와의 의미상 차이
object expressions 와 object declarations 사이에는 한가지 중요한 차이가 있다.
- object expressions 는 사용되는 순간 즉시 초기화되고 실행된다.
- object declarations 는 처음 접근 시 까지 지연되어 초기화된다.
- 컴패니언 오브젝트는 그에 상응하는 클래스가 로드될 때 초기화 된다. (Java 정적 초기화에 맞추어)
