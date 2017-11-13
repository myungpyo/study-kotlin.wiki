## 위임 속성
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/DelegatedProperties.kt)

필요할 때마다 수동으로 기능을 구현할 수 있긴 하지만, 한번 구현 후 라이브러리에 넣어 공유하는 것이 더 좋은 그런 종류의 프로퍼티가 존재한
다. 대표적으로 아래와 같은 프로퍼티들이 이런 종류에 속한다.
- lazy 프로퍼티: 최초에 접근할 때 값을 계산
- observable 프로퍼티: 이 프로퍼티가 바뀔 때 리스너에 통지
- 별도 필드가 아닌 맵에 저장한 프로퍼티

이를 포함한 여러 경우를 처리하기 위해 코틀린은 _위임 프로퍼티(Delegated Properties)_를 지원한다.
```kotlin
class Example {
    var p: String by Delegate()
}
```
위임 프로퍼티 구문은 val/var <property name>: <Type> by <expression> 이다. by 뒤에 식이 _대리 객체
(delegate)_이며, 프로퍼티에 대한 get() 과 set() 을 대리 객체의 getValue() 와 setValue() 메서드로 위임한다. 프로퍼티 대리 객체는 인터페이스를 아무렇게나 구현하면 안 되고, getValue() 함수를 (그리고 var의 경우 setValue() 함수를) 제공해야 한다. 다음 예를 보자:
```kotlin
class Delegate {
    operator fun getValue(thisRef: Any?, property: KProperty<*>): String {
        return "$thisRef, thank you for delegating '${property.name}' to me!"
    }
 
    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: String) {
        println("$value has been assigned to '${property.name} in $thisRef.'")
    }
}
```
Delegate 인스턴스에 위임하는 프로퍼티 p 에서 값을 읽으면 Delegate 의 getValue() 함수를 실행한다. 이 메서드의 첫
번째 파라미터는 p 를 포함한 객체이고 두 번째 파라미터는 p 자체에 대한 설명을 포함한다(예를 들어, 프로퍼티의 이름을 구할 수
있다). 다음은 예이다.
```kotlin
val e = Example()
println(e.p)
```
이것은 다음을 출력한다.
```kotlin
Example@33a17727, thank you for delegating ‘p’ to me!
```

유사하게, 우리가 `p`에 할당하면 `setValue()` 함수가 호출된다. 처음 두 파라미터는 같고, 세번째 파라미터는 할당 될 값이다.
```kotlin
e.p = "NEW"
```
위 할당인 다음을 출력한다.
```kotlin
NEW has been assigned to ‘p’ in Example@33a17727.
```
위임 오브젝트를 위한 상세 요구사항은 아래에서 기술한다.

Kotlin 1.1 부터 위임 속성을 함수나 코드 블록 내부에 기술할 수 있기 때문에, 위임 속성이 특정 클래스의 멤버일 필요는 없다. 아래에서 그 예를 볼 수 있다.

### 표준 위임
표준 Kotlin 라이브러리는 많은 종류의 위임을 위한 팩토리 메서드를 제공한다.

#### Lazy
lazy() 는 Lambda 를 파라미터로 받고 Lazy<T> 인스턴스를 반환하는 함수이다. Lazy<T> 는 지연 속성을 구현하기 위한 위임자이며 `get()` 이 처음호출될 때 `lazy()` 로 전달 된 lambda 를 실행하며, 그 결과를 캐시해 두었다가 이어지는 `get()` 호출에서는 단순히 그 결과를 반환한다.
```kotlin
val lazyValue: String by lazy {
    println("computed!")
    "Hello"
}

fun main(args: Array<String>) {
    println(lazyValue)
    println(lazyValue)
}
```
이 예제는 다음을 출력한다.  
computed!  
Hello  
Hello  

기본적으로 지연 속성의 평가는 동기화된다. 즉, 값은 하나의 스레드에서만 계산되며, 모든 스레드는 같은 값을 보게된다. 만약 위임 속성의 초기화에 동기화가 필요하지 않으며 다중 스레드가 동시에 실행하도록 하고 싶은 경우에는 `lzay()` 함수의 파라미터로 `LazyThreadSafetyMode.PUBLICATION` 을 넘겨라. 그리고 만약 여러분이 위임 속성의 초기화가 한 스레드에서만 일어날 것을 확신한다면 `LazyThreadSafetyMode.NONE` 모드를 사용할 수 있다. 이렇게 하면 스레딩 안전성을 보장받지 못하지만 그와 관련된 오버헤드도 없다.

#### Observable
`Delegates.observable()` 은 두개의 파라미터를 받는다. 초기값과 변경에 대한 핸들러가 그것이다. 핸들러는 우리가 속성에 값을 할당할 때마다 불린다 (정확히는 할당이 수행된 후에). 이 핸들러는 3개의 파라미터를 갖는데, 값이 할당된 속성, 이전 값, 새로운 값이 그것이다.
```kotlin
import kotlin.properties.Delegates

class User {
    var name: String by Delegates.observable("<no name>") {
        prop, old, new ->
        println("$old -> $new")
    }
}

fun main(args: Array<String>) {
    val user = User()
    user.name = "first"
    user.name = "second"
}
```
이 예제는 아래를 출력한다.

<no name> -> first  
first -> second

만약 여러분이 할당 시점을 가로채고 거부하고 싶다면, `observable()` 대신 `vetoable()`을 사용해라. `vetoable()` 의 핸들러는 새로운 값을 할당이 일어나기 전에 호출된다.

### 맵에 속성 저장하기
속성의 일반적인 사용례로 속성의 값들을 맵에 쓰는 경우가 있다. 이런 경우는 JSON 을 파싱하거나 그와 비슷한 어떤 동적인 것들을 하는 애플리케이션에서 종종 발생한다. 이런 경우에, 여러분은 속성의 위임으로 맵 인스턴스 그 자체를 사용할 수 있다.
```kotlin
class User(val map: Map<String, Any?>) {
    val name: String by map
    val age: Int     by map
}
```
이 예제에서 생성자는 맵을 파라미터로 받는다.
```kotlin
val user = User(mapOf(
    "name" to "John Doe",
    "age"  to 25
))
```
위임된 속성은 이 맵으로부터 값을 가져온다. (속성의 이름을 String Key 로 사용하여)
```kotlin
println(user.name) // Prints "John Doe"
println(user.age)  // Prints 25
```
이것은 여러분이 읽기전용인 `Map` 대신 변경가능한 `MutableMap`을 사용할 때 `var` 속성에도 똑같이 적용된다.
```kotlin
class MutableUser(val map: MutableMap<String, Any?>) {
    var name: String by map
    var age: Int     by map
}
```

### 지역 위임 속성 (Kotlin 1.1 부터 지원)
여러분은 지역 변수 또한 위임 속성으로 정의할 수 있다. 예를 들면, 지역 변수를 지연 초기화 되도록 하는 것과 같은 것이다.
```kotlin
fun example(computeFoo: () -> Foo) {
    val memoizedFoo by lazy(computeFoo)

    if (someCondition && memoizedFoo.isValid()) {
        memoizedFoo.doSomething()
    }
}
```
`memoizedFoo` 변수는 처음 접근시에만 계산된다. 만약 `someCondition` 이 실패하면 해당 변수는 전혀 계산되지 않는다.

### 속성 위임 시 요구사항
아래는 오브젝트 위임 시 요구사항의 요약이다.

**읽기 전용** 속성(val)의 위임은 `getValue` 라는 이름의 함수를 제공하고, 해당 함수는 아래와 같은 파라미터를 가져야 한다.  
- `thisRef` - 타입이 소유자와 같거나 슈퍼타입이어야 한다.(확장 속성의 경우 타입이 확장 될 수 있다.)
- `property` - `KProperty<*>` 타입이거나 그 상위 타입이어야 한다.

이 함수는 반드시 위임 대상 속성과 같은 타입 혹은 그 하위 타입을 반환해야 한다.

**변경 가능** 속성(var)의 위임은 추가적으로 `setValue` 라는 이름의 함수를 제공하고, 해당 함수는 아래와 같은 파라미터를 가져야 한다.
- `thisRef` - 타입이 소유자와 같거나 슈퍼타입이어야 한다.(확장 속성의 경우 타입이 확장 될 수 있다.)
- `property` - `KProperty<*>` 타입이거나 그 상위 타입이어야 한다.
- new value - 위임 대상 속성과 같은 타입 혹은 그 상위 타입이어야 한다.

`getValue()` 와 `setValue()` 함수는 위임 클래스의 멤버 함수 혹은 확장 함수로 제공될 수 있다. 후자는 이런 기능을 제공하지 않는 오브젝트에 위임 속성이 필요할 때 편리하다. 두 함수 모두 `operator` 키워드로 표시되어야 한다.

위임 클래스는 필요한 `operator` 메서드가 정의된 `ReadOnlyProperty` 와 `ReadWriteProperty` 인터페이스 중 하나를 구현할 수 있다. 이 인터페이스들은 Kotlin 표준 라이브러리에 정의되어 있다.
```kotlin
interface ReadOnlyProperty<in R, out T> {
    operator fun getValue(thisRef: R, property: KProperty<*>): T
}

interface ReadWriteProperty<in R, T> {
    operator fun getValue(thisRef: R, property: KProperty<*>): T
    operator fun setValue(thisRef: R, property: KProperty<*>, value: T)
}
```

### Translation Rules
모든 위임 속성의 하부 구현에서 Kotlin 컴파일러는 보조적인 속성을 생성하고 그것의 위임 속성이 된다. 예를 들면, `prop` 속성을 위해서는 숨은 속성인 `prop$delegate` 가 생성되고, 접근자 코드는 단지 이 숨은 속성의 위임일 뿐이다.
```kotlin
class C {
    var prop: Type by MyDelegate()
}

// this code is generated by the compiler instead:
class C {
    private val prop$delegate = MyDelegate()
    var prop: Type
        get() = prop$delegate.getValue(this, this::prop)
        set(value: Type) = prop$delegate.setValue(this, this::prop, value)
}
```
Kotlin 컴파일러는 `prop` 에 관한 모든 필요한 정보를 제공한다. 첫번째 아규먼트인 `this` 는 속성이 정의된 클래스인 클래스 `C`를 나타내고 `this::prop` 은 `prop` 자신의 `KProperty` 타입 리플렉션 오브젝트이다.

`this::prop` 문법은 코드상의 **bound callable reference** 를 직접 지칭하며, Kotlin 1.1 부터 지원된다.

### 위임 제공
`provideDelegate` 오퍼레이터를 정의함으로써 여러분은 속성 구현이 위임된 오브젝트의 생성 로직을 확장할 수 있다. 만약 `by` 우측에서 사용되는 오브젝트가 `provideDelegate` 를 멤버 혹은 확장으로 정의하고 있다면, 그 함수는 속성 위임 객체를 생성할 때 호출 될 것이다.

`provideDelegate` 의 응용 가능한 케이스 중 아나는 속성이 생성될 때 getter, setter 뿐만이 아니라 그 정합성을 체크하는 것이다.

예를들어, 만약 여러분이 바인딩 되기 전에 속성의 이름을 체크하고 싶다면, 여러분은 다음과 같은 방식으로 코딩할 수 있을 것이다.
```kotlin
class ResourceLoader<T>(id: ResourceID<T>) {
    operator fun provideDelegate(
            thisRef: MyUI,
            prop: KProperty<*>
    ): ReadOnlyProperty<MyUI, T> {
        checkProperty(thisRef, prop.name)
        // create delegate
    }

    private fun checkProperty(thisRef: MyUI, name: String) { ... }
}

fun <T> bindResource(id: ResourceID<T>): ResourceLoader<T> { ... }

class MyUI {
    val image by bindResource(ResourceID.image_id)
    val text by bindResource(ResourceID.text_id)
}
```
`provideDelegate`의 파라미터들은 `getValue` 에서와 같다.
- `thisRef` - 속성 소유자의 타입과 같거나 그것의 슈퍼타입 (확장 속성의 경우 확장된 타입)
- 'property' - `KProperty<*>` 타입이나 그것의 슈퍼타입

`provideDelegate` 메서드는 `MyUI` 인스턴스가 생성되는 동안 각각의 속성에 대해 호출이 되고 필요한 정합성 체크를 바로 수행한다.

속성과 그 위임의 바인딩 시점을 가로채는 능력 없이 이와 같은 기능을 만들고자 한다면, 여러분은 속성의 이름을 명시적으로 넘겨야 할 것이며 이건 그다지 편리하지 않다.
```kotlin
// Checking the property name without "provideDelegate" functionality
class MyUI {
    val image by bindResource(ResourceID.image_id, "image")
    val text by bindResource(ResourceID.text_id, "text")
}

fun <T> MyUI.bindResource(
        id: ResourceID<T>,
        propertyName: String
): ReadOnlyProperty<MyUI, T> {
   checkProperty(this, propertyName)
   // create delegate
}
```
생성된 코드에서, `providedDelegate` 메서드는 보조적인 `prop$delegate` 속성을 초기화하기 위해 호출되었다. 속성 정의인 `val prop: Type by MyDelegate()`와 위에서 생성된 코드를 비교해보면 (`provideDelegate` 메서드가 없는 경우)
```kotlin
class C {
    var prop: Type by MyDelegate()
}

// this code is generated by the compiler 
// when the 'provideDelegate' function is available:
class C {
    // calling "provideDelegate" to create the additional "delegate" property
    private val prop$delegate = MyDelegate().provideDelegate(this, this::prop)
    val prop: Type
        get() = prop$delegate.getValue(this, this::prop)
}
```
`provideDelegate` 메서드는 보조 속성의 생성에만 관여할 뿐이고 getter나 setter를 위한 코드에는 전혀 관여하고 있지 않음을 확인하자.