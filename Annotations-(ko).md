## 어노테이션
### 어노테이션 정의
어노테이션은 코드에 메타데이터를 추가하는 수단이다. 어노테이션을 정의하기 위해서 **annotation** 지시자를 클래스명 앞에 두자.
```kotlin
annotation class Fancy
```
어노테이션의 부가적인 속성들은 메타 어노테이션을 어노테이션 클래스에 어노테이션 형식으로 추가함으로써 할 수 있다.
- @Target 은 이 어노테이션이 적용될 수 잇는 대상 엘리먼트의 종류를 명시한다. (클래스, 함수, 속성, 표현식 등)
- @Retention 은 어노테이션이 컴파일된 클래스 파일에 쓰여질지 그리고 실행시간에 리플렉션을 통해 보여질지 등을 설정한다. (기본적으로 둘다 적용된다.)
- @Repeatable 은 하나으 엘리먼트에 이 어노테이션이 다중으로 적용될 수 있는지 여부를 나타낸다.
- @MustBeDocumented 는 어노테이션이 퍼블릭 API 의 한 부분이며 생성된 API 문서의 클래스나 메서드 설명에 포함되어 있어야 함을 나타낸다.
```kotlin
@Target(AnnotationTarget.CLASS, AnnotationTarget.FUNCTION,
        AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.EXPRESSION)
@Retention(AnnotationRetention.SOURCE)
@MustBeDocumented
annotation class Fancy
```
사용예
```kotlin
@Fancy class Foo {
    @Fancy fun baz(@Fancy foo: Int): Int {
        return (@Fancy 1)
    }
}
```
만약 여러분이 클래스의 주 생성자를 어노테이트 해야 한다면, 여러분은 생성자 정의에 **constructor** 키워드를 붙여야하며, 어노테이션은 그 전에 추가되어야 한다.
```kotlin
class Foo @Inject constructor(dependency: MyDependency) {
    // ...
}
```

여러분은 속성 접근자들에도 어노테이션은 붙일 수 있다.
```kotlin
class Foo {
    var x: MyDependency? = null
        @Inject set
}
```

### 생성자
어노테이션은 파라미터가 있는 생성자를 가질 수 있다.
```kotlin
annotation class Special(val why: String)

@Special("example") class Foo {}
```
허용되는 파라미터 타입들은
- Java 원시(primitive) 타입 (Int, Long 등)
- strings;
- classes (`Foo::class`)
- enums;
- other annotations;
- 위에 나열한 타입들의 배열
어노테이션 파라미터들은 nullable 타입일 수 없다. 이유는 JVM 이 어노테이션 속성 값으로 `null` 을 지원하지 않기 때문이다.

망약 어떤 어노테이션이 다른 어노테이션의 파라미터로 사용된다면, 그 이름은 @ 문자를 앞에 붙이지 않는다.
```kotlin
annotation class ReplaceWith(val expression: String)

annotation class Deprecated(
        val message: String,
        val replaceWith: ReplaceWith = ReplaceWith(""))

@Deprecated("This function is deprecated, use === instead", ReplaceWith("this === other"))
```
만약 여러분이 어노테이션의 아규먼트로 클래스 명을 명시해야 한다면, Kotlin 클래스 ([KClass](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-class/index.html)) 를 사용해라. Kotlin 컴파일러가 자동으로 그것을 Java 클래스로 변환할 것이다. 그래서 Java 코드도 어노테이션과 아규먼트를 정상적으로 볼 수 있다.
```kotlin
import kotlin.reflect.KClass

annotation class Ann(val arg1: KClass<*>, val arg2: KClass<out Any?>)

@Ann(String::class, Int::class) class MyClass
```

### Lambdas
어노테이션은 Lambda 에서도 사용될 수 있다. 이때는 Lambda 가 생성하는 body 안의 `invoke()` 메서드에 적용될 것이다.
이것은 동시성 제어를 위해 어노테이션을 사용하는 **Quasar** 같은 프레임워크에 유용하다.
```kotlin
annotation class Suspendable

val f = @Suspendable { Fiber.sleep(10) }
```

### 어노테이션 Use-site Targets
여러분이 속성이나 주 생성자 파라미터를 어노테이팅 할 때, Kotlin element 에 상응하는 다양한 Java element 들이 생성된며, 그러므로 생성 된 Java bytecode 에 어노테이션은 다양한 곳에 위치할 수 있다. 어노테이션이 어떤 방식으로 생성될 지 정확하게 기술하기 위해서는 다음 문법을 따르자.
```kotlin
class Example(@field:Ann val foo,    // annotate Java field
              @get:Ann val bar,      // annotate Java getter
              @param:Ann val quux)   // annotate Java constructor parameter
``` 
전체 파일을 어노테이트 하기 위해서도 동일한 문법이 사용된다. 이렇게 하기위해서는, 파일의 최상단에 패키지 기술문이나, 디폴트 패키지일 경우 모든 Import 문들 전에 `file` 타겟으로 어노테이션을 쓰면된다.
```kotlin
@file:JvmName("Foo")

package org.jetbrains.demo
```
만약 여러분이 동일 타겟으로 다중 어노테이션을 갖는다면, 여러분은 타겟 후에 대괄호를 추가하고 대괄호 안에 필요한 모든 어노테이션을 기술함으로써 타겟을 반복하는 것을 피할 수 있다.
```kotlin
class Example {
     @set:[Inject VisibleForTesting]
     var collaborator: Collaborator
}
```
지원되는 use-site 타겟 전체 리스트는 아래와 같다.
- `file`;
- 'property` (이 타겟의 어노테이션은 java 에서 보이지 않는다.)
- `field`
- `get` (속성 getter)
- `set` (속성 setter)
- `receiver` (확장 함수나 속성의 리시버 파라미터)
- `param` (생성자 파라미터)
- `setparam` (속성 setter 파라미터)
- `delegate` (위임 속성을 위해 위임 인스턴스를 저장한 필드)

확장 함수의 리시버 파라미터를 어노테이트 하기 위해서 다음 문법을 사용하자.
```kotlin
fun @receiver:Fancy String.myExtension() { }
```
만약 여러분이 use-site 타겟을 명시하지 않으면 타겟은 사용된 어노테이션의 `@Target`어노테이션에 따라 적용된다. 만약 적합한 타겟이 다수 있으면, 다음 리스트 순서에서 처음 적합한 것으로 결정된다.
- `param`;
- `property`;
- `field`.

### Java 어노테이션
Java 어노테이션은 Kotlin 과 100% 호환된다.
```kotlin
import org.junit.Test
import org.junit.Assert.*
import org.junit.Rule
import org.junit.rules.*

class Tests {
    // apply @Rule annotation to property getter
    @get:Rule val tempFolder = TemporaryFolder()

    @Test fun simple() {
        val f = tempFolder.newFile()
        assertEquals(42, getTheAnswer())
    }
}
``` 
Java 에서 작성된 어노테이션은 파라미터 순서가 명시되지 않기 때문에 여러분은 아규컨트를 전달하는 일반적인 함수 호출 문법을 사용할 수 없다. 대신, 여러분은 명명된 아규먼트 문법을 사용해야 한다.
```java
// Java
public @interface Ann {
    int intValue();
    String stringValue();
}
```
```kotlin
// Kotlin
@Ann(intValue = 1, stringValue = "abc") class C
```
Java 에서와 같이, 특별 케이스는 `value` 파라미터이다. 그 값은 명시적인 이름 없이 명명될 수 있다.
```java
// Java
public @interface AnnWithValue {
    String value();
}
```
```kotlin
// Kotlin
@AnnWithValue("abc") class C
```
만약 Java 의 `value` 아규먼트가 배열 타입을 가지면, 그것은 Kotlin 에서 `vararg` 파라미터가 된다.
```java
// Java
public @interface AnnWithArrayValue {
    String[] value();
}
```
```kotlin
// Kotlin
@AnnWithArrayValue("abc", "foo", "bar") class C
```

만약 다른 아규먼트가 배열 타입을 가지면, 여러분은 `arrayOf` 를 명시적으로 사용해야 한다.
```java
// Java
public @interface AnnWithArrayMethod {
    String[] names();
}
```
```kotlin
// Kotlin
@AnnWithArrayMethod(names = arrayOf("abc", "foo", "bar")) class C
```
어노테이션 인스턴스의 값들은 kotlin 코드에서 속성으로 노출된다.
```java
// Java
public @interface Ann {
    int value();
}
```
```kotlin
// Kotlin
fun foo(ann: Ann) {
    val i = ann.value
}
```