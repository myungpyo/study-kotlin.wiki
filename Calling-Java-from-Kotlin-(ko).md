## 코틀린에서 자바 호출

Kotlin 은 Java 와의 상효 운용을 염두에 두고 디자인 되었다. 기존에 존재하는 Java 코드는 Kotlin 에서 자연스럼게 호출 될 수 있으며, Kotlin 코드도 Java에서 자연스럽게 호출 될 수 있다. 이 섹션에서 우리는 Kotlin 에서 Java 코드를 호출하는 것에 대한 내용을 자세히 다루겠다.

대부분의 Java 코드가 문제 없이 사용될 수 있다.
```kotlin
import java.util.*

fun demo(source: List<Int>) {
    val list = ArrayList<Int>()
    // 'for'-loops work for Java collections:
    for (item in source) {
        list.add(item)
    }
    // Operator conventions work as well:
    for (i in 0..source.size - 1) {
        list[i] = source[i] // get and set are called
    }
}
```

### Getter 와 Setter
Java 의 getter 오 setter 관례를 따르는 메서드들(아규먼트 없이 `get` 으로 시작하는 메서드들, 단일 아규먼트를 받고 `set` 으로 시작하는 메서드들) 은 Kotlin 에서 속성들로 나타난다. `Boolean` 접근자 메서드 (getter 이름이 `is` 로 시작되고 setter 는 `set` 으로 시작하는) 들은 동일한 이름을 getter 메서드로 갖는 속성으로 나타난다.

예를들어:
```kotlin
import java.util.Calendar

fun calendarDemo() {
    val calendar = Calendar.getInstance()
    if (calendar.firstDayOfWeek == Calendar.SUNDAY) {  // call getFirstDayOfWeek()
        calendar.firstDayOfWeek = Calendar.MONDAY      // call setFirstDayOfWeek()
    }
    if (!calendar.isLenient) {                         // call isLenient()
        calendar.isLenient = true                      // call setLenient()
    }
}
```
만약 Java 클래스가 setter 만 가지고 있다면 그것은 Kotlin 에서 속성으로 보이지 않는다는 것을 알아두자. 그 이유는 Kotlin 은 현재로써 set 만 지원하는 속성을 제공하지 않기 때문이다.

### void 를 반환하는 메서드들
만약 Java 메서드가 void 를 반환하면 그것은 Kotlin 에서 호출되면 `Unit` 을 반환할 것이다. 만약 언제든 누군가 그 반환 값을 사용하면, Kotlin 컴파일러에 의해 호출 지점에 할당 될 것이다. 이유는 그 값 자체는 미리 알려지기 때문이다.(`Unit` 으로)

### Kotlin 에서 키워드로 사용되는 Java 식별자 이스케이프
몇몇 Kotlin 키워드들은 Java 에서 유효한 식별자들이다. **in, object, is** 등등. 만약 Java 라이브러리가 메서드에 Kotlin 키워드를 사용하면, 여러분은 여전히 그 메서드를 backtick(`) 캐릭터로 이스케이프 하여 호출할 수 있다.
```kotlin
foo.`is`(bar)
```

### Null 안전성과 플랫폼 타입들
Java 에서는 어떤 레퍼런스든 **null** 일 수 있으며, 이것은 Java 로부터 온 오브젝트에는 Kotlin의 엄격한 Null 안전성 요구사항이 실용적이지 않게만든다. Java에서 정의된 타입들은 Kotlin 에서 특별하게 취급되며 Platform type 으로 호출된다. Null 체크는 그러한 타입에 좀 느슨해 짐으로써 그들의 안전성을 보장하는 것을 Java 에서와 같이 유지한다. (아래 참고)

다음 예제를 살펴보자.
```kotlin
val list = ArrayList<String>() // non-null (constructor result)
list.add("Item")
val size = list.size // non-null (primitive int)
val item = list[0] // platform type inferred (ordinary Java object)
```
우리가 플랫폼 타입 변수의 메서드를 호출하면, Kotlin 은 Null 가능성에 관한 문제를 컴파일 타임에 제기하지 않는다. 이 호출은 런타임에 실패할 수 있다. 왜냐하면 NullPointerException 이나 Kotlin 이 생성한 null 이 전파되는 것을 방지하기 위한 assertion 들 때문이다.
```kotlin
item.substring(1) // allowed, may throw an exception if item == null
```
플랫폼 타입은 명시할 수 없는데 이는 언어로 명시적으로 작성할 수 없음을 의미한다. 플랫폼 값이 Kotlin 변수에 할당되면 우리는 타입 추론에 기대거나(변수는 위 예에서 `item`이 가진 것 처럼 추론된 플랫폼 타입을 갖을 것이다.), 혹은 우리가 예상하는 타입을 선택할 수 있다. (nullable 과 non-null 타입 둘 다 허용된다.)
```kotlin
val nullable: String? = item // allowed, always works
val notNull: String = item // allowed, may fail at runtime
```
만약 우리가 non-null 타입을 선택하면, 컴파일러는 할당에 오류를 방출할 것이다. 이것은 Kotlin 의 non-null 변수가 null 을 갖는 것을 방지해 준다. 오류들은 우리가 non-null 값이 기대되는 Kotlin 함수들에 플랫폼 값들을 전달할 때 또한 발생한다. 전반적으로, 컴파일러는 프로그램 저 넘어로 null 이 전파되는 것을 방지하기 위해 최선을 다한다. (비록 때때로 이것을 전체적으로 방지하는 것이 불가능하긴 하지만. 제네릭 때문에.)

### 플랫폼 타입 표기법
위에서 언급한 것처럼, 플랫폼 타입들은 프로그램에서 명시적으로 언급될 수 없다. 그러므로 언어에 그것들을 위한 문법은 없다. 그럼에도 불구하고 컴파일러와 IDE 는 때때로 그것들을 표기할 필요가 있는데 (에러 메시지나 파라미터 정보 등) 그래서 우리는 그것들을 위한 표기 기호를 가지고 있다.
- `T!` 는 `T` 혹은 `T?` 를 의미한다.
- `(Mutable)Collection<T>!` 는 "`T` 형 Java 컬렉션이 변경 가능하거나 아니며, nullable 이거나 아니라는 의미이다.
- `Array<(out) T>!` 는 "`T` 형 혹은 `T` 의 서브타입 Java 배열이며 nullable 이거나 아닌 것을 의미한다.

### Nullability 어노테이션
nullability 어노테이션을 갖는 Java 타입들은 플랫폼 타입으로 나타나지 않고, 실제 nullable 혹은 non-null Kotlin 타입으로 나타난다. 컴파일러는 아래를 포함하여 다양한 유형의 nullability 어노테이션을 지원한다.
- JetBrains (`@Nullable` and `@NotNull` from the `org.jetbrains.annotations` package)
- Android (`com.android.annotations` and `android.support.annotations`)
- JSR-305 (`javax.annotation`, more details below)
- FindBugs (`edu.umd.cs.findbugs.annotations`)
- Eclipse (`org.eclipse.jdt.annotation`)
- Lombok (`lombok.NonNull`).

여러분은 Kotlin compiler 소스 코드에서 전체 리스트를 찾아 볼 수 있다.

### JSR-305
**JSR-305** 에 정의 된 **@Nonnull** 어노테이션은 Java 타입들의 nullability 를 나타내기 위해 지원된다.

만약 `@Nonnull(when == ...)` 값이 `When.ALWAYS` 이면 어노테이팅 된 타입은 non-null 로 다루어진다. `When.MAYBE` 와 `When.NEVER` 는 nullable 타입을 나타내고 `When.UNKNOWN` 은 타입을 플랫폼 타입으로 강제한다.

라이브러리는 JSR-305 어노테이션들로 컴파일될 수 있지만, `jsr305.jar` 같은 라이브러리를 사용하여 라이브러리 사용자의 컴파일타임 의존성으로써 annotation artifact 를 만들 필요는 없다. Kotlin 컴파일러는 클래스패스에 어노테이션이 없어도 JSR-305 어노테이션들을 읽을 수 있다.

Kotlin 1.1.50 부터 [custom nullability qualifiers (KEEP-79)](https://github.com/Kotlin/KEEP/blob/41091f1cc7045142181d8c89645059f4a15cc91a/proposals/jsr-305-custom-nullability-qualifiers.md) 역시 지원된다. (아래 참고)

### 타입 할당자 별칭 (Kotlin 1.1.50 부터)
만약 어노테이션 타입이 **@TypeQualifierNickname` 과 JSR-305 `@Nonnull` (혹은 그것의 다른 별칭인 `@CheckForNull` 같은) 두가지로 어노테이팅 되면 어노테이션 타입은 그 자체로 정확한 nullability 를 가져오기 위해 사용되며, nullability 어노테이션과 동일한 의미를 갖는다.
```java
@TypeQualifierNickname
@Nonnull(when = When.ALWAYS)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyNonnull {
}

@TypeQualifierNickname
@CheckForNull // a nickname to another type qualifier nickname
@Retention(RetentionPolicy.RUNTIME)
public @interface MyNullable {
}

interface A {
    @MyNullable String foo(@MyNonnull String x); // seen as `fun foo(x: String): String?`
    String bar(List<@MyNonnull String> x);       // seen as `fun bar(x: List<String>!): String!`
}
```

### 타입 할장자 기본 (Kotlin 1.1.50 부터)
**@TypeQualifierDefault` 는 적용될 때 어노테이팅 된 요소의 범위 안에서의 기본 nullability 를 정의하는 어노테이션에 사용된다.

그러한 어노테이션 타입은 그 자체적으로 `@Nonnull` (혹은 그 별칭)과 `@TypeQualifierDefault(...)` 두가지로 어노테이팅 되고 하나 이상의 `ElementType` 값들을 가져야 한다.
- `ElementType.METHOD` : 메서드의 반환 타입
- `ElementType.PARAMETER` : 값 파라미터
- `ElementType.FIELD` : 필드
- `ElementType.TYPE_USE` : (1.1.60 부터) 타입 아규먼트, 상위 타입 파라미터, 와일드카드 타입을 포함한 어떠한 타입 이라도.

타입 그자체적으로 nullability 어노테이션을 갖지 않으면 기본 nullability 가 사용되며 기본은 `ElementType` 과 일치하는 가장 안쪽의 기반 어노테이션을 따른다.
```java
@Nonnull
@TypeQualifierDefault({ElementType.METHOD, ElementType.PARAMETER})
public @interface NonNullApi {
}

@Nonnull(when = When.MAYBE)
@TypeQualifierDefault({ElementType.METHOD, ElementType.PARAMETER, ElementType.TYPE_USE})
public @interface NullableApi {
}

@NullableApi
interface A {
    String foo(String x); // fun foo(x: String?): String?
 
    @NotNullApi // overriding default from the interface
    String bar(String x, @Nullable String y); // fun bar(x: String, y: String?): String 
    
    // The List<String> type argument is seen as nullable because of `@NullableApi`
    // having the `TYPE_USE` element type: 
    String baz(List<String> x); // fun baz(List<String?>?): String?

    // The type of `x` parameter remains platform because there's explicit UNKNOWN-marked
    // nullability annotation:
    String qux(@Nonnull(when = When.UNKNOWN) String x); // fun baz(x: String!): String?
}
```

패키지 레벨의 기본 nullability 또한 지원된다.
```java
// FILE: test/package-info.java
@NonNullApi // declaring all types in package 'test' as non-nullable by default
package test;
```

### @UnderMigration 어노테이션 (Kotlin 1.1.60 부터)
`@UnderMigration` 어노테이션 (별도 아티펙트인 `kotlin-annotations-jvm` 에서 제공)은 라이브러리 유지보수를 수행하는 사람에게 nullability 타입 할당자들의 전환 상태를 명시할 수 있게 해준다.

`@UnderMigration(statue=...)` 의 상태값은 컴파일러가 Kotlin 에서 부적절하게 사용된 어노테이팅 된 타입을 어떻게 처리할지 명시한다. (`@MyNullable` 로 어노테이팅된 타입 값은 non-null)
- `MigrationStatus.STRICT` 는 어노테이션이 기본 nullability 어노테이션으로 동작하게 한다. 즉, 부적절한 사용에 대해서 에러를 전달한다.
- `MigrationStatus.WARN` 은 부적절한 사용은 컴파일 에러 대신 경고로 표시된다.
- `MigrationStatus.IGNORE` 는 컴파일러가 nullability 어노테이션을 완전히 무시하도록 만든다.

라이브러리 관리자는 `@UnderMigration` 상태를 **타입 할당자 별칭** 과 **타입 할당자 기본** 두곳에 모두 추가할 수 있다.
```kotlin
@Nonnull(when = When.ALWAYS)
@TypeQualifierDefault({ElementType.METHOD, ElementType.PARAMETER})
@UnderMigration(status = MigrationStatus.WARN)
public @interface NonNullApi {
}

// The types in the class are non-null, but only warnings are reported
// because `@NonNullApi` is annotated `@UnderMigration(status = MigrationStatus.WARN)`
@NonNullApi 
public class Test {}
```
nullability 어노테이션의 마이그레이션 상테는 타입 할당자 별칭에 의해 상속되지 않지만 기본 타입 할당자의 사용처에 적용된다.
만약 기본 타입 할당자가 타입 할당자 별칭을 사용하고 둘 다 `@UnderMigration` 이면, 기본 타입 할당자의 상태가 사용된다.

### 컴파일러 설정
JSR-305 체크는 `-Xjsr305` 컴파일 플래그와 아래 옵션 (혹은 그 조합)들을 추가함으로써 설정할 수 있다.
- `-Xjsr305={strict|warn|ignore}` 는 `@UnderMigration` 어노테이션이 없는 경우 동작을 지정하기 위해 사용된다. `@TypeQualifierDefault` 같은 사용자 정의 할당자들은 이미 잘 알려진 많은 라이브러리들 사이에 퍼져 있고 사용자들은 아마도 JSR-305 를 지원하는 Kotlin 버전으로 업데이트 시 별탈업이 마이그레이션이 이루어질 필요가 있을 것이다. Kotlin 1.1.60 부터 이 플래그는 `@UnderMigration` 어노테이션이 없을 경우에만 적용된다.
- `-Xjsr305=under-migration:{strict|warn|ignore}` (1.1.60 부터)는 `@UnderMigration` 동작을 오버라이드하기 위해 사용된다. 사용자는 라이브러리의 마이그레이션 상태에 다른 관점을 가지고 있을 수 있다. 그들은 공식적인 마이그레이션 상태가 `WARN` 라고 하더라도 에러를 원할 수 있다. 혹은 그 반대를 원할 수도 있다. 그들은 마이그레이션을 완료할 때까지 에러 리포팅을 잠시 미루고 싶을 수 있다.
- `-Xjsr305=@<fq.name>:{strict|warn|ignore}` (1.1.60 부터) 는 어노테이션의 클래스 전체 이름(fully qualified class name)인 `<fq.name>` 에 해당하는 단일 어노테이션의 동작 방식을 오버라이드 하기 위해 사용된다. 서로 다른 어노테이션을 위해 여러번 사용될 수 있다. 이것은 특정 라이브러리의 마이그레이션 상태를 관리하기 위해서 유용하다.

`strict`, `warn`, `ignore` 는 `MigrationStatus` 에서와 동일한 의미를 갖는다.

예를들어,  `-Xjsr305=ignore -Xjsr305=under-migration:ignore -Xjsr305=@org.library.MyNullable:warn` 를 컴파일러 아규먼트로 추가하면 컴파일러는 `@org.library.MyNullable` 로 어노테이팅 된 타입의 잘못된 사용에 대해서는 경고를 발생시키고, 나머지 모든 JSR-305 어노테이션들은 무시한다.

Kotlin 버전 1.1.50+/1.2 버전에서 기본 동작은 `-Xjsr305=warn` 과 같다. `strict` 값은 실험적인 단계인 것으로 생각하는게 좋다. (더 많은 체크들이 향후 추가될 수 있음)

### Mapped types
Kotlin 은 몇몇 Java 타입들을 특수하게 취급한다. 그러한 타입들은 Java 에서와 마찬가지로 그대로 로드되는 것이 아니라 그에 상응하는 Kotlin 타입으로 로드된다. 매핑은 캄파일 타임에 발생하는 부분이며, 런타임 표현은 그대로 남아 있는다. Java 의 원시 타입들은 그에 상응하는 Kotlin 타입들로 매핑된다. (플랫폼 타입들을 생각하자)

|Java type   |Kotlin type        |
|------------|-------------------|
|byte        |kotlin.Byte        |
|short       |kotlin.Short       |
|int         |kotlin.Int         |
|long        |kotlin.Long        |
|char        |kotlin.Char        |
|float       |kotlin.Float       |
|double      |kotlin.Double      |
|boolean     |kotlin.Boolean     |

몇몇 원시타입이 아닌 빌트인 클래스들도 매핑된다.

|Java type             |Kotlin type         |
|----------------------|--------------------|
|java.lang.Object      |kotlin.Any!         |
|java.lang.Cloneable   |kotlin.Cloneable!   |
|java.lang.Comparable  |kotlin.Comparable!  |
|java.lang.Enum        |kotlin.Enum!        |
|java.lang.Annotation  |kotlin.Annotation!  |
|java.lang.Deprecated  |kotlin.Deprecated!  |
|java.lang.CharSequence|kotlin.CharSequence!|
|java.lang.String      |kotlin.String!      |
|java.lang.Number      |kotlin.Number!      |
|java.lang.Throwable   |kotlin.Throwable!   |

Java 의 박싱된 원시타입은 Kotlin 의 nullable 타입으로 매핑된다.

|Java type             |Kotlin type         |
|----------------------|--------------------|
|java.lang.Byte        |kotlin.Byte?        |
|java.lang.Short       |kotlin.Short?       |
|java.lang.Integer     |kotlin.Int?         |
|java.lang.Long        |kotlin.Long?        |
|java.lang.Character   |kotlin.Char?        |
|java.lang.Float       |kotlin.Float?       |
|java.lang.Double      |kotlin.Double?      |
|java.lang.Boolean     |kotlin.Boolean?     |

타입 파라미터로 사용된 박싱된 원시타입은 플랫폼 타입으로 매핑된다는 것을 기억하자. 예를들어 `List<java.lang.Integer>` 는 Kotlin 에서 `List<Int!>` 이 된다. 

컬렉션 타입들은 Kotlin 에서 읽기 전용이거나 변경 가능하다. 그러므로 Java 의 컬렉션들은 다음과 같이 매핑된다. (아래 테이블의 모든 Kotlin 타입들은 `kotlin.collections` 패키지에 존재한다.)

|Java type       |Kotlin read-only type  |Kotlin mutable type  |Loaded platform type |
|----------------|-----------------------|---------------------|---------------------|
|Iterator<T>     |Iterator<T>            |MutableIterator<T>   |(Mutable)Iterator<T>!|
|Iterable<T>     |Iterable<T>            |MutableIterable<T>   |(Mutable)Iterable<T>!|
|Collection<T>   |Collection<T>          |MutableCollection<T> |(Mutable)Collection<T>!|
|Set<T>	Set<T>   |MutableSet<T>          |(Mutable)Set<T>!     |
|List<T>         |List<T>                |MutableList<T>       |(Mutable)List<T>!|
|ListIterator<T> |ListIterator<T>        |MutableListIterator<T>|(Mutable)ListIterator<T>!|
|Map<K, V>       |Map<K, V>              |MutableMap<K, V>      |(Mutable)Map<K, V>!|
|Map.Entry<K, V> |Map.Entry<K, V>        |MutableMap.MutableEntry<K,V> |(Mutable)Map.(Mutable)Entry<K, V>!|

Java 의 배열은 아래와 같이 매핑된다.

|Java type  |Kotlin type                |
|-----------|---------------------------|
|int[]      |kotlin.IntArray!           |
|String[]   |kotlin.Array<(out) String>!|

### Kotlin 에서 자바 제네릭
Kotlin 의 제네릭은 Java 의 제네릭과 조금 다르다. (제네릭 파트 참고) Java 타입을 Kotlin 으로 가져올 떄 우리는 몇몇 변환을 수행한다.
- Java 의 와일드카드는 프로젝션으로 변환된다.
  -`Foo<? extends Bar>` 는 `Foo<out Bar!>!`
  -`Foo<? super Bar>` 는 `Foo<in Bar!>!`
- Java 의 Raw 타입들은 스타 프로젝션으로 변환된다.
  - `List` 는 `List<*>!` (List<out Any?>!).

Java 것과 같이 Kotlin 의 제네릭들은 런타임에 정보를 가지고 있지 않다. 오브젝트들은 실제 타입 아규먼트에 대한 정보를 생성자로 전달하지 않는다. 예를들어 `ArrayList<Integer>()` 는 `ArrayList<Character>()` 와 구분할 수 없다. 이러한 점은 제네릭이 관련되면 **is** 체크를 수행할 수 없게 만든다. Kotlin 은 오직 스타 프로젝션 된 제네릭 타입에만 **is** 체크를 허용한다.
```kotlin
if (a is List<Int>) // Error: cannot check if it is really a List of Ints
// but
if (a is List<*>) // OK: no guarantees about the contents of the list
```

### Java 배열
Kotlin 에서 배열은 Java와 달리 무공변이다. 이것은 Kotlin 은 우리가 `Array<String>` 을 `Array<Any>` 에 할당하게 해주지 않으며 이것은 실행시간의 오류를 방지해준다. 서브클래스의 배열을 Kotlin 메서드의 수퍼클래스의 배열에 전달하는 것 또한 금지되어 있다. 하지만 Java 메서드에서 이것은 허용된다. (`Array<(out) String>!` 플랫폼 타입을 통해)

배열은 Java 플랫폼에서 박싱/언박싱의 오버헤드를 피하기 위해서 원시 데이터 타입으로 사용된다. Kotlin 은 그 구현 상세를 숨기기때문에 Java 코드와 연동을 위해서는 추가 구현이 필요하다. 이러한 경우들을 다루기 위해서 모든 원시 타입 배열에 특화된 클래스들이 있다. (`IntArray`, `DoubleArray`, `CharArray`, 등등) 이들은 `Array` 클래스와 관련이 없으며 성능을 위해 Java 원시 배열로 컴파일 된다.

정수형 인덱스 배열을 받는 Java 메서드가 있다고 생각해보자.
```java
public class JavaArrayExample {

    public void removeIndices(int[] indices) {
        // code here...
    }
}
```
Kotlin 에서 원시 값의 배열을 전달하기 위해서 여러분은 다음과 같이 할 수 있다.
```kotlin
val javaObj = JavaArrayExample()
val array = intArrayOf(0, 1, 2, 3)
javaObj.removeIndices(array)  // passes int[] to method
```
JVM byte 코드로 컴파일 될 때, 컴파일러가 오버헤드가 발생하지 않도록 배열 접근을 최적화 한다.
```kotlin
val array = arrayOf(1, 2, 3, 4)
array[x] = array[x] * 2 // no actual calls to get() and set() generated
for (x in array) { // no iterator created
    print(x)
}
```
심지어 우리가 인덱스 기반으로 순회할 때에도, 어떠한 오버헤드도 발생시키지 않는다.
```kotlin
for (i in array.indices) { // no iterator created
    array[i] += 2
}
```
마지막으로 **in** 체크도 오버헤드를 발생시키지 않는다.
```kotlin
if (i in array.indices) { // same as (i >= 0 && i < array.size)
    print(array[i])
}
```

### Java Varargs
Java 클래스들은 때떄로 인덱스 아규먼트를 위해 고정되지 않은 길이의 아규먼트를 받을 때가 있다. (varargs)
```java
public class JavaArrayExample {

    public void removeIndicesVarArg(int... indices) {
        // code here...
    }
}
```

그 경우에 여러분은 `IntArray` 에 펼침 연산자(speread operator) `*` 를 사용할 수 있다.
```kotlin
val javaObj = JavaArrayExample()
val array = intArrayOf(0, 1, 2, 3)
javaObj.removeIndicesVarArg(*array)
```
현재로까지는 varargs로 정의 된 메서드에 **null** 을 전달할 방법은 없다.

### 연산자
Java 는 연산자 문법을 사용하기 위해 메서드에 표시할 방법이 없기 때문에, Kotlin 은 연산자 오버로딩이나 다른 규칙 (`invoke()` 등) 에 의해 알맞은 이름과 메서드 시그니처로 Java 메서드를 사용하는 것을 허용한다. infix 호출 문법을 이용하여 Java 메서드를 호출하는 것은 허용되지 않는다.

### Checked Exceptions
Kotlin 에서 모든 예외들은 unchecked 이며 이는 컴파일러가 여러분에게 어떤 예외든 잡도록 강제하지 않음을 의미한다. 그러므로 여러분이 checked 예외를 정의 한 Java 메서드를 호출하더라도 Kotlin 은 여러분에게 무엇도 강제하지 않는다.
```kotlin
fun render(list: List<*>, to: Appendable) {
    for (item in list) {
        to.append(item.toString()) // Java would require us to catch IOException here
    }
}
```

### 오브젝트 메서드
Java 타입이 Kotlin 에서 사용될 때, 타입 `java.lang.Object` 의 모든 참조는 `Any` 로 변환된다. `Any` 는 플랫폼 특화되지 않으며 `toString()`, `hashCode()` 그리고 `equals()` 만 멤버로 정의하고 있다. 그래서 `java.lang.Object` 의 다른 멤버들을 이용가능하도록 하기 위해 Kotlin 은 확장 함수를 이용한다.

### wait() / notify()
이펙티브 자바 ITEM 69 `wait()` 과 `notify()` 보다는 동시성 유틸리티 사용할 것을 추천. 그러므로 이 메서드들은 `Any` 타입 참조에서는 이용 가능하지 않다. 만약 여러분이 이것들의 사용이 꼭 필요하다면 여러분은 `java.lang.Object` 로 캐스팅 할 수 있다.
```kotlin
(foo as java.lang.Object).wait()
```

### getClass()
오브젝트의 Java 클래스를 얻기 위해서 **class reference** 의 `java` 확장 속성을 사용하자.
```kotlin
val fooClass = foo::class.java
```
위 코드는 Kotlin 1.1 부터 지원되는 bound 클래스 참조를 사용한다. 여러분은 `javaClass` 확장 속성을 사용할 수 있다.
```kotlin
val fooClass = foo.javaClass
```

### clone()
`clone()` 을 오버라이드 하기 위해서 여러분의 클래스는 `kotlin.Cloneable` 을 구현할 필요가 있다.
```kotlin

class Example : Cloneable {
    override fun clone(): Any { ... }
}
```
이펙티브 자바 Item 11 을 잊지 말자. : clone 을 오버라이드 하는 것은 신중하게 결정하자.

### finalize()
`finalize()` 를 오버라이드 하기 위해서 여러분이 해야할 일은 단지 **override** 키워드 없이 그것을 정의하는 것 뿐이다.
```kotlin
class C {
    protected fun finalize() {
        // finalization logic
    }
}
```
Java 의 규칙에 따라서, `finalize()` 는 **private** 이어서는 안된다.

### Java 클래스 상속
최대 하나의 Java 클래스 (및 여러분이 원하는 만큼의 Java 인터페이스)가 Kotlin 클래스의 수퍼 타입이 될 수 있다.

### 정적 멤버 접근
Java 클래스의 정적 멤버들은 이 클래스들을 위한 컴패니언 오브젝트를 갖는다. 우리는 그러한 컴패니언 오브젝트를 값으로 전달 할 수는 없지만 멤버에 명시적으로 접근할 수 있다.
```kotlin
if (Character.isLetter(a)) {
    // ...
}
```

### Java Reflection
Java 리플렉션은 Kotlin 에서 동작하며 그 역도 물론 동작한다. 위에서 언급했던 것처럼, 여러분은 `instance::class.java`, `ClassName::class.java` 혹은 `instance.javaClass` 를 이용하여 `java.lang.Class` 를 이용한 java 리플렉션을 사용할 수 있다.

Java Getter / Setter 메서드를 얻거나 Kotlin 속성의 backing field 를 얻는 것을 포함한 다른 지원들은 Java 필드 를 위해서는 `KProperty` Java 메서드를 위해서는 `KFunction` 을 이용하고 그 역일 경우에도 상호 이용 가능하다.

### SAM Conversions
Java 8 과 같이 Kotlin 은 SAM 변환을 지원한다. 이것은 Kotlin 함수 리터럴이 자동적으로 디폴트 메서드가 아닌 단일 메서드를 갖는 java 인터페이스 구현으로 변환될 수 있음을 의미한다. (Java 인터페이스 메서드의 파라미터 타입이 Kotlin 의 파라미터 타입과 일치하는 한)

여러분은 SAM 인터페이스의 인스턴스를 만들기 위해 이것을 사용할 수 있다.
```kotlin
val runnable = Runnable { println("This runs in a runnable") }
```
메서드 호출에서는
```kotlin
val executor = ThreadPoolExecutor()
// Java signature: void execute(Runnable command)
executor.execute { println("This runs in a thread pool") }
```
만약 java 클래스가 함수형 인터페이스를 다수 가지고 있다면, 여러분은 Lambda 는 특정 SAM 타입으로 변환해주는 adapter 함수를 사용하여 여러분이 필요한 하나의 인터페이스를 선택할 수 있다.
```kotlin
executor.execute(Runnable { println("This runs in a thread pool") })
```
SAM 변환은 인터페이스에만 동작함을 기억하자. 추상클래스는 제 아무리 단일 추상 메서드를 가지고 있다해도 동작하지 않는다.

또한, 이 기능은 java 상호 운용에서만 동작함을 기억하자. Kotlin 은 적절한 함수 타입을 가지고 있기 때문에 함수를 Kotlin 인터페이스 구현으로 자동 변환하는 것은 불필요하므로 지원되지 않는다.

### Kotlin 에서 JNI 이용
네이티브 (C, C++) 에서 구현된 함수를 정의하기 위해서 여러분은 그것을 `external` 지시자로 표시할 필요가 있다.
```kotlin
external fun foo(x: Int): Double
```
나머지 절차는 Java 에서와 정확히 동일하게 수행된다.