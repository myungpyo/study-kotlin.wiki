## 자바에서 코틀린 호출
코틀린 코드는 Java 에서 쉽게 호출될 수 있다.

### 속성
Kotlin 는 다음의 Java 엘리먼트로 캄파일 된다.
- getter 메서드는 `get` 프리픽스가 붙은 이름으로
- setter 메서드는 `set` ㅍ리픽스가 붙은 이름으로, `var` 속성에 대해서만.
- private 필드는 속성명과 동일한 이름으로  (backing 필드를 갖는 속성에만)

예를들어, `var firstName: String` 은 다음의 Java 정의로 컴파일 된다.
```java
private String firstName;

public String getFirstName() {
    return firstName;
}

public void setFirstName(String firstName) {
    this.firstName = firstName;
}
```

만약 속성명이 `is` 로 시작하면 다른 이름 매핑 규칙이 사용된다. getter 이름은 속성명과 동일하게 되고, setter 이름은 `is` 를 `set` 으로 변환함으로써 얻어진다. 예를들어, `isOpen` 속성에 대해서는 getter 는 `isOpen()` 가 호출되고, setter 는 `setOpen()` 가 호출 될 것이다. 이 규칙은 `Boolean` 타입 뿐만이 아니라 어떠한 타입의 속성이라도 동일하게 적용된다.

### 패키지 레벨 함수
패키지 `org.foo.bar` 의 `example.kt` 파일에 정의된 모든 함수들과 속성들은 (확장 함수를 포함한) `org.foo.bar.ExampleKt` 라고 명명 된 Java 클래스의 정적 메서드로 컴파일 된다.
```kotlin
// example.kt
package demo

class Foo

fun bar() {
}
```
```java
// Java
new demo.Foo();
demo.ExampleKt.bar();
```
생성된 Java 클래스명은 `@JvmName` 어노테이션을 이용해 변경될 수 있다.
```kotlin
@file:JvmName("DemoUtils")

package demo

class Foo

fun bar() {
}
```
```java
// Java
new demo.Foo();
demo.DemoUtils.bar();
```
Java 클래스명이 동일하게 생성되는 여러 파일을 갖는 것은 (동일한 패키지이며 동일 이름 혹은 동일 @JvmName 어노테이션) 일반적으로 오류이다. 하지만, 컴파일러는 해당 이름으로 모든 파일에 정의 된 구현들을 접근하게 해주는 퍼사드를 만드는 능력을 가지고 있다. 그러한 퍼사드 생성을 활성화 하기 위해서는  @JvmMultifileClass 어노테이션을 모든 파일에 붙여주면 된다.
```kotlin
// oldutils.kt
@file:JvmName("Utils")
@file:JvmMultifileClass

package demo

fun foo() {
}
```
```kotlin
// newutils.kt
@file:JvmName("Utils")
@file:JvmMultifileClass

package demo

fun bar() {
}
```
```java
// Java
demo.Utils.foo();
demo.Utils.bar();
```
### 인스턴스 필드
만약 여러분이 Kotlin 속성을 Java 에 필드로 노출할 필요가 있다면, 여러분은 그것을 `JvmField` 로 어노테이팅 할 필요가 있다. 해당 필드는 연결 된 속성과 동일한 가시성을 가질 것이다. 여러분은 어떤 속성이 backing field 를 가지고 있고, private 이 아니며, `open`, `override` 혹은 `const` 지시자를 갖지 않을 때 `@JvmField` 로 어노테이팅 할 수 있다.
```kotlin
class C(id: String) {
    @JvmField val ID = id
}
```
```java
// Java
class JavaClient {
    public String getID(C c) {
        return c.ID;
    }
}
```
**지연 초기화** 속성들도 필드로 노출된다. 필드의 가시성은 `lateinit` 속성 setter 의 가시성과 같을 것이다.

### 정적 필드
이름있는 오브젝트에 정의 된 Kotlin 속성들이나 컴패니언 오브젝트는 이름있는 오브젝트 안에 혹은 컴패니언 오브젝트를 갖는 클래스 안에 정적 backing 필드를 가질 것이다.

보통 이 필드들은 private 이지만 다음의 방법들로 노출될 수 있다.
- `@JvmField` 어노테이션
- `lateinit` modifier
- `const` modifier

그런 속성을 `@JvmField` 로 어노테이팅 하는 것은 그 속성을 자신과 동일한 가시성의 정적 필드를 만들게 한다.
```kotlin
class Key(val value: Int) {
    companion object {
        @JvmField
        val COMPARATOR: Comparator<Key> = compareBy<Key> { it.value }
    }
}
```
```java
// Java
Key.COMPARATOR.compare(key1, key2);
// public static final field in Key class
```
오브젝트나 컴패니언 오브젝트에 정의 된 **지연 초기화** 속성은 속성 setter 와 동일한 가시성의 정적 backing 필드를 갖는다.
```kotlin
object Singleton {
    lateinit var provider: Provider
}
```
```java
// Java
Singleton.provider = new Provider();
// public static non-final field in Singleton class
```
`const` 로 어노테이팅 된 속성들(클래스 혹은 탑 레벨에)은 Java 에서 정적 필드로 변환된다.
```kotlin
// file example.kt

object Obj {
    const val CONST = 1
}

class C {
    companion object {
        const val VERSION = 9
    }
}

const val MAX = 239
```
```java
int c = Obj.CONST;
int d = ExampleKt.MAX;
int v = C.VERSION;
```

### 정적 메서드
위에서 언급한 것처럼, Kotlin 은 패키지 레벨 함수들을 정적 메서드로 나타낸다. Kotlin 은 만약 여러분이 이름있는 오브젝트나 컴패니언 오브젝트에 정의 된 함수들에 `@JvmStatic` 으로 어노테이팅 하면 그것들을 위한 정적 메서드를 생성할 수 있다. 만약 여러분이 이 어노테이션을 사용하면 컴파일러는 오브젝트가 정의 된 클래스의 정적 메서드와 오브젝트 자체의 인스턴스 메서드 둘다 생성한다. 예를들면,
```kotlin
class C {
    companion object {
        @JvmStatic fun foo() {}
        fun bar() {}
    }
}
```
이제, `foo()` 는 java 에서 정적이지만 `bar()` 는 아니다.
```java
C.foo(); // works fine
C.bar(); // error: not a static method
C.Companion.foo(); // instance method remains
C.Companion.bar(); // the only way it works
```
`@JvmStatic` 어노테이션은 또한 어떤 오브젝트의 속성이나, 컴패니언 오브젝트 중에서 정의 된 getter 와 setter 메서드를 해당 오브젝트에서 정적 멤버로 만드는 컴패니언 오브젝트나, 컴패니언 오브젝트를 포함하는 클래스에 적용될 수 있다.

### 가시성
Kotlin 가시성은 다음과 같은 방식으로 Java 와 매핑된다.
- `private` 멤버는 `private` 멤버로 컴파일 됨.
- `private` 탑 레벨 정의는 패키지 로컬 정의로 컴파일 됨.
- `protected` 는 `protected` 로 남음. (java 는 동일 패키지 내에 있는 외부 클래스가 어떤 클래스의 protected 멤버에 접근하는 것을 허용하지만 Kotlin 은 그렇지 않기 때문에 java 클래스들이 코드에 더 넓은 범위의 접근을 갖게 됨을 기억하자)
- `internal` 정의는 Java 에서 `public` 이 된다. `internal` 클래스 멤버들은 그것들이 우연히 Java 에서 사용되는 것을 힘들게 만들고, Kotlin 규칙에 따라 서로 보지 못하는 동일한 시그니처를 갖는 멤버들의 오버로딩을 허용하기 위해 name mangling(변수명이나 함수명이 변경되는 것)을 거치게 된다.
- `public` 은 `public` 으로 남는다.

### KClass
때때로 여러분은 타입 `KClass` 를 파라미터로 하여 Kotlin 메서드를 호출할 필요가 있다. `Class` 에서 `KClass` 로의 자동 변환은 없으며, 여러분은 `Class<T>.kotlin` 확장 속성같은 것을 호출함으로써 직접 수행해야 한다.
```kotlin
kotlin.jvm.JvmClassMappingKt.getKotlinClass(MainView.class)
```

### @JvmName 의 시그니처 충돌 해결
때떄로 우리는 byte code 상에 다른 JVM 이름이 필요하여 Kotlin 에서 이름 있는 함수를 갖는다. 가장 많이 발생하는 케이스들은 타입 삭제 때문에 발생한다.
```kotlin
fun List<String>.filterValid(): List<String>
fun List<Int>.filterValid(): List<Int>
```
이 두 타입들은 함께 정의 될 수 없는데, 그 이유는 JVM 시그니처가 동일하기 때문이다: `filterValid(Ljava/util/List;)Ljava/util/List;`. 만약 우리가 Kotlin 에서 그것들이 같은 이름을 갖는 것을 정말 원한다면, 우리는 그것들 중 하나 혹은 둘다에 `@JvmName` 으로 어노테이팅하고 아규먼트로 다른 이름을 주자.
```kotlin
fun List<String>.filterValid(): List<String>

@JvmName("filterValidInt")
fun List<Int>.filterValid(): List<Int>
``` 
Kotlin 에서 그것들은 같은 이름 `filterValid` 로 접근 가능할 것이다. 하지만 java 에서는 `filterValid` 와 `filterValidInt` 가 될 것이다.

같은 속임수가 우리가 어떤 속성 `x` 와 함께 함수  `getX()` 가 필요할 경우 사용될 수 있다.
```kotlin
val x: Int
    @JvmName("getX_prop")
    get() = 15

fun getX() = 10
```

### 오버로드 생성
일반적으로 여러분이 기본 파라미터 값들로 Kotlin 함수를 만들면, 그것은 Java 에서는 모든 파라미터를 취하는 전체 시그니처로만 보일 것이다. 만약 여러분이 java 호출자에게 여러가지 오버로드된 버전으로 노출하고 싶다면 `@JvmOverloads` 어노테이션을 사용할 수 있다.

이 어노테이션은 생성자나 정적 메서드 등에서도 동작한다. 하지만 인터페이스에 정의 된 메서드나 추상 메서드에서는 사용될 수 없다.
```kotlin
class Foo @JvmOverloads constructor(x: Int, y: Double = 0.0) {
    @JvmOverloads fun f(a: String, b: Int = 0, c: String = "abc") {
        ...
    }
}
```
모든 파라미터가 기본값을 갖는 경우 이것은 한가지 추가적인 오버로드를 생성하는데 이것은 this 파라미터와 그 우측에 삭제된 모든 파라미터를 갖는 것이다. 이 예제에서, 다음과 같은 메서드들이 생성된다.
```java
// Constructors:
Foo(int x, double y)
Foo(int x)

// Methods
void f(String a, int b, String c) { }
void f(String a, int b) { }
void f(String a) { }
```
**Secondary Constructor** 에서 설명한 것처럼, 만약 어떤 클래스가 모든 생성자 파라미터가 기본 값을 가지고 있으면, 아무런 아규먼트를 갖지 않는 기본 생성자가 생성된다. 이것은 `@JvmOverloads` 가 없더라도 동작한다.

### Checked 예외
위에서 언급한 것 처럼, Kotlin 은 Checked 예외를 가지고 있지 않다. 그러므로 Kotlin 함수의 Java 시그니처는 발생 가능한 예외를 정의하지 않는다. 그러므로 우리가 Kotlin 에서 다음과 같은 함수를 갖는다면,
```kotlin
// example.kt
package demo

fun foo() {
    throw IOException()
}
```
그리고 우리가 Java 에서 위 함수를 호출하고 예외를 잡기를 원하면
```java
// Java
try {
  demo.Example.foo();
}
catch (IOException e) { // error: foo() does not declare IOException in the throws list
  // ...
}
```
우리는 Java 컴파일러로부터 에러 메시지를 받을 것이다. 왜냐하면 `foo()` 가 `IOException` 을 정의하지 않았기 때문이다. 이 문제를 해결하기 위해서 Kotlin 에서 @Throws 어노테이션을 사용하자.
```kotlin
@Throws(IOException::class)
fun foo() {
    throw IOException()
}
```

### Null 안전성
Java 에서 Kotlin 함수를 호출할 때 non-null 파라미터에 **null** 을 넘기더라도 누구도 우리를 막지 않는다. 이것이 Kotlin 이 모든 non-null 이 예상되는 모든 퍼블릭 함수들에 대해서 런타임 체크를 생성하는 이유이다. 이런 방식으로 우리는 java 코드에서 즉각적으로 `NullPointerException` 을 받을 수 있다.

### Variant generics
Kotlin 클래스가 **declaration-site variance** 를 이용할 때, 그들의 사용이 Java 코드에서 어떻게 보일지를 결정짓는 두가지 옵션이 있다. 우리가 다음과 같은 클래스가 있고, 그 클래스는 **declaration-site variance** 를 사용하는 두개의 함수가 있다고 해보자.
```kotlin
class Box<out T>(val value: T)

interface Base
class Derived : Base

fun boxDerived(value: Derived): Box<Derived> = Box(value)
fun unboxBase(box: Box<Base>): Base = box.value
```
이 함수들을 Java 로 전환하는 순진한 방법은 다음과 같을 것이다.
```java
Box<Derived> boxDerived(Derived value) { ... }
Base unboxBase(Box<Base> box) { ... }
```
문제는 Kotlin 에서 우리는 `unboxBase(boxDerived("s"))` 라고 쓸 수 있지만, java 에서는 불가능하다는 것이다. 그 이유는 java 에서 클래스 `Box` 는 그 파라미터 `T` 에 대해서 invariant 이기 때문이다. 그러므로 `Box<Derived>` 는 `Box<Base>` 의 서브 타입이 아니다. 이를 Java 에서도 이용 가능하도록 하기 위해서 우리는 `unboxBase` 를 다음과 같이 정의해야 한다.
```java
Base unboxBase(Box<? extends Base> box) { ... } 
```
여기서 우린 declaration-site variance 를 use-site variance 를 통해 에뮬레이션 하기 위해서 Java 의 와일드 카드 타입 (`? extends Base)을 사용했다. 이렇게 한 이유는 그것이 Java 가 할수 있는 전부이기 때문이다.

Kotlin API 들을 Java 에서 동작하도록 만들기 위해서 우리는 covariant 하게 정의 된 `Box`가 파라미터로 나타날 때 `Box<Super>`를 `Box<? extends Super>`로 생성했다. 그리고 그것이 반환 값을 때는, 우리는 와일드 카드를 생성하지 않는다. 왜냐하면 그렇지 않으면 Java clients 그것들을 다루기 위해 부가적인 동작이 필요할 것이기 때문이다. (그리고 그것은 일반적인 Java 코딩 스타일에 반한다.) 그러므로, 우리 예제의 함수들은 다음과 같이 전환된다.
```java
// return type - no wildcards
Box<Derived> boxDerived(Derived value) { ... }
 
// parameter - wildcards 
Base unboxBase(Box<? extends Base> box) { ... }
```
NOTE : 아규먼트 타입이 final 이면 보통 와일드카드를 생성할 부분이 없기 때문에 어떤 위치에 있던 `Box<String>` 은 항상 `Box<String>` 이 된다.

만약 우리가 기본적으로는 생성되지 않는 와일드 카드가 필요하면, 우리는 `@JvmWildcard` 어노테이션을 사용할 수 있다.
```kotlin
fun boxDerived(value: Derived): Box<@JvmWildcard Derived> = Box(value)
// is translated to 
// Box<? extends Derived> boxDerived(Derived value) { ... }
```
반면에, 만약 우리가 와일드 카드가 생성되는 곳에서 와일드 카드가 필요 없을 경우에는, `@JvmSupressWildcards` 를 사용할 수 있다.
```kotlin
fun unboxBase(box: Box<@JvmSuppressWildcards Base>): Base = box.value
// is translated to 
// Base unboxBase(Box<Base> box) { ... }
```
NOTE : `@JvmSupressWildcards` 는 각각의 타입 아규먼트에 사용할 수 있을 뿐 아니라 함수나 클래스같이 그 내부의 다른 요소에도 영향을 미칠 수 있는 전체 정의에도 사용할 수 있다.

### Nothing 타입의 변환
**Nothing** 타입은 특수하다. 왜냐하면 이것은 Java 에는 존재하지 않기 때문이다. 사실, 모든 Java 참조 타입은(`java.lang.Void`를 포함하여) `null` 을 값으로써 취한다. 그리고 `Nothing` 은 그조차도 취하지 않는다. 그러므로, 이 타입은 Java 세상에서는 정확하게 표현될 수 없다. 이것이 Kotlin 이 아규먼트 타입 `Nothing` 이 사용되는 곳에서 raw 타입을 생성하는 이유이다.
```kotlin
fun emptyList(): List<Nothing> = listOf()
// is translated to
// List emptyList() { ... }
```