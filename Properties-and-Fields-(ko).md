## 속성과 필드
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/PropertiesAndFields.kt)

### 속성의 정의
Kotlin 의 클래스들은 속성을 가질 수 있다. 이러한 속성들은 `var` 키워드들 이용하여 가변으로 정의되거나, `val` 키워드를 사용하여 불변(읽기 전용)으로 정의 될 수 있다.
```kotlin
class Address {
    var name: String = ...
    var street: String = ...
    var city: String = ...
    var state: String? = ...
    var zip: String = ...
}
```

속성을 사용하기 위해서는, 마치 Java 의 필드처럼 단순히 그 이름으로 접근하면 된다.
```kotlin
fun copyAddress(address: Address): Address {
    val result = Address() // there's no 'new' keyword in Kotlin
    result.name = address.name // accessors are called
    result.street = address.street
    // ...
    return result
}
```
### Getter 와 Setter
속성을 정의하는 전체 문법은 아래와 같다.
```kotlin
var <propertyName>[: <PropertyType>] [= <property_initializer>]
    [<getter>]
    [<setter>]
```
Initializer 와 Getter, Setter 는 필수는 아니며, ProperType 또한 Initializer 혹은 아래 예제에 보인 것과 같이 Getter 의 반환 타입으로 추론될 수 있다면 생략할 수 있다.

예제:
```kotlin
var allByDefault: Int? // error: explicit initializer required, default getter and setter implied
var initialized = 1 // has type Int, default getter and setter
```
읽기 전용 속성의 정의는 두가지 측면에서 변경 가능한 속성과 다르다.
읽기 전용 속성은 `var` 대신에 `val` 로 시작하며 Setter 를 허용하지 않는다.
```kotlin
val simple: Int? // has type Int, default getter, must be initialized in constructor
val inferredType = 1 // has type Int and a default getter
```
우리는 일반적인 함수와 아주 유사한 사용자 정의 접근자를 속성 정의 속에 바로 정의할 수 있다.
아래는 사용자정의 Getter 의 예이다.
```kotlin
val isEmpty: Boolean
    get() = this.size == 0
```
사용자 정의 Setter 는 아래와 같다.
```kotlin
var stringRepresentation: String
    get() = this.toString()
    set(value) {
        setDataFromString(value) // parses the string and assigns values to other properties
    }
```
관례적으로 Setter 의 파라미터 이름은 `value` 이긴 하지만 선호하는 다른 이름이 있다면 사용할 수 있다.
Kotlin 1.1 부터 Getter 를 통해 속성의 타입이 추론될 수 있다면 생략할 수 있다.
```kotlin
val isEmpty get() = this.size == 0  // has type Boolean
```
만약 이런 접근자에 가시성(Visibility) 을 부여하거나 어노테이션를 붙이려하지만 기본 구현을 변경할 필요는 없는 경우, 여러분은 바디 없이 접근자 자체만 쓸 수 있다. 아래처럼.
```kotlin
var setterVisibility: String = "abc"
    private set // the setter is private and has the default implementation

var setterWithAnnotation: Any? = null
    @Inject set // annotate the setter with Inject
```

### Backing Fields
Kotlin 에서 클래스들은 필드를 갖지 않는다. 그러나 가끔은 사용자정의 접근자를 사용할 때 필드 지원이 필요하곤 하다. 이런 순간을 위해서 Kotlin 은 `field` 식별자를 이용하여 자동화된 필드 지원을 제공한다.
```kotlin
var counter = 0 // the initializer value is written directly to the backing field
    set(value) {
        if (value >= 0) field = value
    }
```
`field` 식별자는 속성의 접근자에서만 사용할 수 있다.

Backing field 는 속성이 접근자 중 하나의 기본 구현을 사용하거나 사용자 정의 접근자가 `field` 식별자를 통해 그것에 접근할 때 생성된다.

예를 들어, 다음의 경우에 Backing field 는 생성되지 않는다.
```kotlin
val isEmpty: Boolean
    get() = this.size == 0
```

### Backing Properties
만약 이러한 묵시적인 Backing field 정책을 원하지 않는다면, 여러분은 Backing property 를 갖는 것으로 대신할 수 있다.
```kotlin
private var _table: Map<String, Int>? = null
public val table: Map<String, Int>
    get() {
        if (_table == null) {
            _table = HashMap() // Type parameters are inferred
        }
        return _table ?: throw AssertionError("Set to null by another thread")
    }
```
전체적으로 이건 Java 에서 private 속성에 기본 Getter 를 통해 접근하는 것과 같고, 함수 호출은 일어나지 않으므로 Setter 는 최적화 된다.

### 컴파일 타임 상수
컴파일 시간에 알 수 있는 속성은 `const` 제어자를 붙임으로써 **컴파일 시간 상수** 로 정의할 수 있다. 그러한 속성들은 아래의 요구사항을 모두 충족해야 한다.
- 최상위 레벨이거나 `Object`의 멤버여야 한다.
- `String` 으로 초기화 되거나, primitive 타입이어야 한다.
- 사용자 정의 Getter 를 정의할 수 없다.

이런 속성들은 어노테이션에 사용될 수 있다.
```kotlin
const val SUBSYSTEM_DEPRECATED: String = "This subsystem is deprecated"

@Deprecated(SUBSYSTEM_DEPRECATED) fun foo() { ... }
```

### 지연 초기화 속성들과 변수들
일반적으로 Null 이 아닌 타입을 갖는 속성들은 생성자에서 초기화 되어야 한다. 하지만, 이런 제약은 꽤나 자주 불편함을 안겨준다. 예를 들어, 속성들은 의존성 주입을 통해 초기화 되거나, 유닛 테스트의 setup 메서드에서 초기화 될 수 있다. 이런 경우, 여러분은 생성자에게 Null 이 아닌 Initializer 를 제공할 수 없지만, 여전히 클래스 바디에서 속성에 접근할 때 null 체크를 피하고 싶을 수 있다.

이런 경우를 위해서 여러분은 속성에 `lateinit` 지시자를 붙일 수 있다.
```kotlin
public class MyTest {
    lateinit var subject: TestSubject

    @SetUp fun setup() {
        subject = TestSubject()
    }

    @Test fun test() {
        subject.method()  // dereference directly
    }
}
```
이 지시자(lateinit) 는 클래스 바디의 `var` 속성에만 사용할 수 있고 (주 생성자에선 안됨), 속성이 사용자 정의 Getter 또는 Setter 가 없을 경우에만 사용할 수 있다. Kotlin 1.2 부터 속성의 타입은 Null 이 아니어야 하며 primitive 타입이 아니어야 한다.

`lateinit` 속성이 초기화 되기 전에 접근하면 속성이 초기화 되기 전에 접근했음을 분명히 알리는 예외를 던진다.

### lateinit 변수가 초기화 되었는지 확인하기 (1.2 버전 부터)
`lateinit var` 가 초기화 되었는지 확인하기 위해서 속성의 `.isInitialized`를 통해 확인 가능하다.
```kotlin
if (foo::bar.isInitialized) {
    println(foo.bar)
}
```
이 체크는 구문 상 접근 가능한 속성에 대해서만 이용 가능하다. 예를들어 동일 타입에 정의되었거나, 외부 타입 중 하나거나, 동일 파일의 최상위 레벨인 경우이다.

### Overriding Property
(Overriding properties 참고)

### Delegated Property
가장 일반적인 속성은 단순히 Backing field 에서 읽거나 쓰는 것이다. 반면에, 사용자 정의 Getter 및 Setter 를 통해 속성에 접근시 속성이 다르게 행동하도록 변경할 수 있다. 이 둘 사이 어딘가 속성이 어떻게 동작하는가에 대한 일반적인 패턴이 있다. 예를 몇개 들자면: 지연 값, 주어진 키를 통해 맵에서 읽는 것, 데이터 베이스 접근, 접근 시 리스너들에게 알리기, 등등

이러한 일반적인 행동들은 **delegated properties** 를 사용하여 라이브러리로 구현될 수 있다.