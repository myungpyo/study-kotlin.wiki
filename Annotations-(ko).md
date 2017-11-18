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
