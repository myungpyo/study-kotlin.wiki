## 클래스와 상속
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/ClassesAndInheritance.kt)

### 클래스
Kotlin 에서 클래스는 `class` 키워드로 정의한다.
```kotlin
class Invoice {
}
```

클래스 정의는 클래스 명, 클래스 헤더(타입 파라미터, 주 생성자 등등 명시), 중괄호로 감싸진 클래스 바디 로 구성된다. 클래스 헤더와 클래스 바디는 필수는 아니다. 만약 클래스가 바디를 가지고 있지 않으면 중괄호는 생략될 수 있다.
```kotlin
class Empty
```
### 생성자
Kotlin 에서 클래스는 **주 생성자**와 하나 이상의 **보조 생성자**를 갖는다. 주 생성자는 클래스 헤더의 일부이며 클래스 명 다음, 타입 파라미터들이(Optional) 있다면 그 다음에 위치한다.
```kotlin
class Person constructor(firstName: String) {
}
```

만약 주생성자가 어노테이션이나 접근 제어 지시자(visibility modifier) 를 갖고 있지 않으면 `constructor` 키워드는 생략할 수 있다.
```kotlin
class Person(firstName: String) {
}
```

주 생성자는 어떠한 코드도 가질 수 없다. 초기화 코드는 `init` 으로 시작하는 미리 정의된 **initializer block** 에 위치할 수 있다.

인스턴스 초기화동안, 초기화 블록은 클래스 바디에서 그것들이 정의 된 순서에따라 실행되며 속성 초기화와 사이에 정의 될 수도 있다.
```kotlin
class InitOrderDemo(name: String) {
    val firstProperty = "First property: $name".also(::println)

    init {
        println("First initializer block that prints ${name}")
    }

    val secondProperty = "Second property: ${name.length}".also(::println)

    init {
        println("Second initializer block that prints ${name.length}")
    }
}
```

주 생성자의 파라미터들은 초기화 블록에서 사용될 수 있으며, 클래스 바디에 정의된 프로퍼티 초기화에도 사용될 수 있다.
```kotlin
class Customer(name: String) {
    val customerKey = name.toUpperCase()
}
```
사실, Kotlin 은 주 생성자에서 속성을 정의하고 초기화할 수 있는 간결한 방법을 제공한다.
```kotlin
class Person(val firstName: String, val lastName: String, var age: Int) {
    // ...
}
```
일반적인 속성들과 같이, 주 생성자에 정의된 속성들도 가변(var) 혹은 불변(val) 타입으로 정의될 수 있다.

만약 주 생성자가 어노테이션이나 접근 제어 지시자를 갖는다면, `constructor` 키워드가 필요하며, 앞서 언급한 Modifier 들은 이 키워드 앞에 위치해야 한다.
```kotlin
class Customer public @Inject constructor(name: String) { ... }
```
(자세한 사항은 visibility modifiers 확인)

### 부 생성자들
클래스는 또한 부 생성자들을 정의할 수 있으며 `constructor` 키워드로 미리 정의되어 있다.
```kotlin
class Person {
    constructor(parent: Person) {
        parent.children.add(this)
    }
}
```
만약 클래스가 주 생성자를 갖고 있으면, 각각의 부 생성자는 직접적으로든 다른 부 생성자를 통해 간접적으로든 주 생성자를 델리게이션(호출)해야 한다.
동일 클래스의 다른 생성자에 대한 델리게이션은 `this` 키워드를 사용한다.
```kotlin
class Person(val name: String) {
    constructor(name: String, parent: Person) : this(name) {
        parent.children.add(this)
    }
}
```
초기화 블록의 코드는 효율적으로 주 생성자의 일부가 된다는 것을 기억하자. 주 생성자로의 델리게이션은 부 생성자의 첫 statement 로 실행된다. 그러므로 모든 초기화 블록들의 코드는 부 생성자 바디 전에 실행된다. 혹은 심지어 주 생성자가 없는 클래스라 하더라도, 이 델리게이션은 암시적으로 발생하기 때문에 초기화 블록은 원래대로 실행된다.
```kotlin
class Constructors {
    init {
        println("Init block")
    }

    constructor(i: Int) {
        println("Constructor")
    }
}
```

만약 추상클래스가 아닌 클래스가 어떠한 생성자도 정의하지 않으면(주/부 생성자), 그 클래스는 아규먼트가 없는 주 생성자를 생성하여 가질 것이며 클래스 가시성은 public 이다. 만약 여러분의 클래스가 public 생서자를 갖는것을 원하지 않을 경우, 여러분은 그에 맞는 visibility 키워드와 함께 비어있는 생성자를 정의해야 한다.
```kotlin
class DontCreateMe private constructor () {
}
```
Note: JVM 에서 주 생성자의 모든 파라미터가 기본값을 가지고 있으면, 컴파일러는 기본값을 사용하는 파라미터가 없는 생성자를 만들 것이다. 이것은 Kotlin을 Jackson 이나 JPA 같이 파라미터 없는 생성자를 통해 클래스를 생성하는 라이브러리들과 함께 사용하기에 쉽게 만들어 준다.
```kotlin
class Customer(val customerName: String = "")
```

### 클래스 인스턴스 생성
클래스의 인스턴스를 생성하기 위해서 우리는 일반적인 함수를 호출 하듯이 생성자를 호출하면 된다.
```kotlin
val invoice = Invoice()

val customer = Customer("Joe Smith")
```
Kotlin 은 `new` 키워드가 없다는 것을 기억하자.
중첩되거나 내부 혹인 익명 클래스의 생성은 Nested class section 에 설명되어 있다.

### 클래스 멤버
클래스들은 다음을 포함할 수 있다.
- 생성자들과 초기화 블록
- 함수들
- 속성들
- 중첩 그리고 내부 클래스
- 오브젝트 선언(Object Declarations)

### 상속
Kotlin 의 모든 클래스들은 공통적으로 부모클래스 Any 를 갖으며, Any 는 부모 타입이 지정되어 있지 않은 모든 클래스의 기본 부모 클래스이다.
```kotlin
class Example // Implicitly inherits from Any
```

`Any` 는 `java.lang.Object` 가 아니며 특히, `equals()`, `hashCode()`, `toString()` 이외에 어떠한 멤버도 갖지 않는다. (더 자세한 정보를 위해서는 Java interoperability 를 참고)

명시적으로 부모 타입을 정의하기 위해서는 클래스 헤더에 :(colon) 을 붙이고 부모 타입을 쓰면 된다.
```kotlin
open class Base(p: Int)

class Derived(p: Int) : Base(p)
```

클래스의 `open` 어노테이션은 Java 의 `final`의 반대 개념이다. 이를 통해 다른 클래스들이 이 클래스로부터 상속할 수 있도록 해준다. 기본적으로 Kotlin 에서 모든 클래스들은 final 이다. (Effective java 3rd Edition, Item 19 : 상속을 위해서는 설계하고 문서화하고, 그렇지 못하다면 금지해라.)

만약 클래스가 주 생성자를 가지고 있으면, 부모 타입은 주 생성자의 파라미터를 통해 바로 그 부분에서 초기화 되어야 한다.

만약 클래스가 주 생성자를 가지고 있지 않으면, 각각의 부 생성자들은 `super` 키워드를 이용하여 부모 타입을 초기화 하거나, 그런 동작을 수행하는 다른 생성자를 델리게이트 해야 한다. 이 경우 부 생성자들은 부모 타입의 다른 생성자를 호출 할 수 있음을 알아두자.
```kotlin
class MyView : View {
    constructor(ctx: Context) : super(ctx)

    constructor(ctx: Context, attrs: AttributeSet) : super(ctx, attrs)
}
```

### Overriding methods
전에 언급한 것처럼, 우리는 Kotlin 에 존재하는 것들을 가능한 명시적으로 하려고 했고, 그래서 Java와 다르게 Kotlin 은 오버라이드 가능한 멤버에 대해서는 명시적인 어노테이션을 필요로 한다(`open`이라 정의함). 오바라이드를 위해서는:
```kotlin
open class Base {
    open fun v() {}
    fun nv() {}
}
class Derived() : Base() {
    override fun v() {}
}
```
`Derived.v()` 에는 `override` 어노테이션이 요구되어 진다. 만약 해당 어노테이션을 누락하면 컴파일러가 불평할 것이다. 만약 `Base.nv()` 함수와 같이 함수에 `open` 어노테이션이 없으면, 하위클래스에서 동일한 시그니처(메서드 형식)로 메서드를 선언하는 것은 `override` 키워드의 사용과 관계 없이 규칙에 어긋난다. final 클래스(open 어노테이션이 없는 클래스) 에서 open 멤버는 금지된다.

`override` 로 마킹된 멤버는 그 자체로 `open`이다. 그러므로 서브클래스에서 오버라이드 할 수 있다. 만약 함수를 오버라이드 하였는데 하위 클래스에서는 이 함수를 오버라이드 하지 않길 원한다면 `final` 키워드를 사용하라.
```kotlin
open class AnotherDerived() : Base() {
    final override fun v() {}
}
```

### 속성 오버라이드
속성의 오버라이드는 메서드 오버라이드와 유사하게 이루어진다. 부모 클래스에 정의 된 속성이 하위 클래스에서 재정의 될 때는 반드시 `override` 키워드가 앞에 붙어야 하며, 호환되는 타입이어야 한다. 각각의 정의된 속성은 초기화문과 함꼐 정의 된 속성으로 오버라이드 하거나, getter 메서드와 함께 정의 된 속성으로 오버라이드 할 수 있다.
```kotlin
open class Foo {
    open val x: Int get { ... }
}

class Bar1 : Foo() {
    override val x: Int = ...
}
```
또한 부모클래스에 `val` 속성을 `var` 속성으로 오버라이드 할 수 있으나 그 역은 안된다. 이것이 허용되는 이유는 `val` 속성은 본질적으로 getter 메서드를 선언하며, 그것을 `var` 로 오버라이드하는 것은 추가적으로 setter 메서드를 자식 클래스에 정의하게 되기 때문이다.

여러분은 `override` 키워드를 주 생성자의 속성 정의의 일부로 사용할 수 있음을 기억하자.
```kotlin
interface Foo {
    val count: Int
}

class Bar1(override val count: Int) : Foo

class Bar2 : Foo {
    override var count: Int = 0
}
```

### 상속 클래스 초기화 순서
상속된 클래스의 인스턴스 생성동안 기반 클래스의 초기화는 제일 처음으로 이루어진다. (기반 클래스 생성자의 이규먼트 평가 후에) 이는 곧 상속 된 클래스의 초기화 로직 전에 실행됨을 의미한다.

```kotlin
open class Base(val name: String) {

    init { println("Initializing Base") }

    open val size: Int = 
    name.length.also { println("Initializing size in Base: $it") }
}

class Derived(
    name: String,
    val lastName: String
) : Base(name.capitalize().also { println("Argument for Base: $it") }) {

    init { println("Initializing Derived") }

    override val size: Int =
    (super.size + lastName.length).also { println("Initializing size in Derived: $it") }
}
```
이는 기반 클래스 실행 시점에 상속한 클래스에 선언 혹은 오버라이드 된 속성들은 아직 초기화 되지 않았음을 의미한다. 만약 이 속성들 중 어떤 것이 기반클래스 초기화 로직에서 사용되면 (직접적으로든 간접적으로든 다른 오버라이드 된 `open` 멤버 구현을 통해서), 그것은 비 정상적인 동작과 실행시간 오류를 초래한다. 그러므로 기반 클래스를 설계할 때 여러분은 생성자, 속성 초기화 블록, `init` 블록에서 `open` 멤버를 사용하는 것을 피해야한다.

### 상위 클래스 구현 호출
상속한 클래스의 코드는 그 상위 클래스의 함수들이나 속성 접근자 구현에 `super` 키워드를 통해 접근할 수 있다.
```kotlin
open class Foo {
    open fun f() { println("Foo.f()") }
    open val x: Int get() = 1
}

class Bar : Foo() {
    override fun f() { 
        super.f()
        println("Bar.f()") 
    }
    
    override val x: Int get() = super.x + 1
}
```

내부 클래스에서 외부 클래스의 상위 클래스에 접근하는 것은 외부 클래스 명을 붙인 `super` 키워드를 통해 이루어진다. `super@Outer`

```kotlin
class Bar : Foo() {
    override fun f() { /* ... */ }
    override val x: Int get() = 0
    
    inner class Baz {
        fun g() {
            super@Bar.f() // Calls Foo's implementation of f()
            println(super@Bar.x) // Uses Foo's implementation of x's getter
        }
    }
```

### 오버라이드 규칙
Kotlin 에서 구현부 상속은 다음과 같은 규칙에 의해 제어된다: 만약 클래스가 바로 상위 클래스들(인터페이스 포함)로부터 동일 멤버에 대해서 다중 상속을 하였다면, 이 멤버는 반드시 오버라이드 해야하며, 그 자체 구현을 제공해야 한다.(아마도, 상속된 것들 중 하나를 사용하여). 상속된 구현부의 부모 타입을 나타내기 위해, 우리는 `super` 키워드을 <> angle brackets 과 함께 사용한다. (super<Base>) 
```kotlin
open class A {
    open fun f() { print("A") }
    fun a() { print("a") }
}

interface B {
    fun f() { print("B") } // interface members are 'open' by default
    fun b() { print("b") }
}

class C() : A(), B {
    // The compiler requires f() to be overridden:
    override fun f() {
        super<A>.f() // call to A.f()
        super<B>.f() // call to B.f()
    }
}
```
A 와 B 양쪽에서 상속받는 것은 괜찮으며 a(), b() 메서드는 아무 문제가 없다. 왜냐하면 C 는 이 함수들에 대해서 오로지 하나의 구현체만 상속했기 때문이다. 그러나 f() 는 C 입장에서 두개의 구현이 존재하므로 우리는 f() 를 오버라이드하고 우리 자체 구현을 제공하여 모호함을 해결해야 한다.

### 추상 클래스
클래스와 그 안의 몇몇 멤버는 `abstract` 로 정의될 수 있다. 추상 멤버는 클래스 내에 구현부를 가지고 있지 않다. 추상 클래스나 추상 함수에 대해서 open 이라고 명시 하지 않아도 됨을 기억하자. 추상 타입은 그 자체로 open 이다. 이것은 너무 명백한 것이다.

우리는 비-추상 클래스 open 멤버를 추상 타입으로 오버라이드 할 수 있다.
```kotlin
open class Base {
    open fun f() {}
}

abstract class Derived : Base() {
    override abstract fun f()
}
```

### Companion Object
Java 나 C# 과 달리 Kotlin 에서 클래스들은 정적 메서드(static method)를 가지지 않는다. 대부분의 경우에 패키지 레벨 함수를 대신 사용하는 것이 권장 된다.

만약 여러분이 인스턴스 없이 호출될 수 있으면서 동시에 클래스 내부에서만 호출되어야 하는 함수를 디자인 한다면 (예를 들어 팩토리 메서드), 여러분은 그것을 클래스 내부의 Object declaration 으로 정의할 수 있다. (후에 Objects 에서 다룸)

좀더 설명하자면, 만약 여러분이 클래스 내부에 companion object 를 정의하면 여러분은 그 멤버들을 Java 나 C# 과 같이 클래스 명을 지시자로 이용하는 문법으로 호출 할 수 있을 것이다.