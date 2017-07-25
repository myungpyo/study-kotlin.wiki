## Kotlin 에서 Java 코드 호출
Kotlin은 Java 와의 상호 운용을 염두에 두고 디자인 되었다. 기존이 작성된 자바코드는 Kotlin 으로부터 자연스럽게 호출 될 수 있다. 그리고 Kotlin 코드 또한 Java 코드에서 꽤 부드럽게 사용될 수 있다. 이 섹션에서는 Kotlin 에서 Java 코드를 호출하는 것에 대해서 다루어 보겠다.

상당히 많은 자바코드가 별다른 문제 없이 사용될 수 있다.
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
자바 관례를 따르는 Getter 와 Setter (`get`으로 시작하는 아규먼트가 없는 메서드들과 `set`으로 시작하는 단일 아규먼트 메서드) 들은 Kotlin 에서 속성으로 표현된다. `Boolean` 접근자 메서드들은 (getter 는 `is`로 시작하고 setter는 `set`으로 시작하는) 동일한 이름의 getter 메서드를 갖는 속성으로 표현된다.

예를 들면:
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
만약 자바 클래스 멤버가 Setter 메서드만을 가지고 있다면, 그것은 Kotlin 에서 속성으로 보이지 않을 것이다. 왜냐하면 Kotlin 은 현재 Set 만 할 수 있는 속성을 제공하진 않기 때문이다.

### void 를 반환하는 메서드
만약 자바 메서드가 void를 반환하면, Kotlin 에서 호출할 경우 `Unit` 을 반환할 것이다. 만약 언제든 누군가 그 반환값을 이용하면, 그 값자체는 사전에 알 수 있으므로(`Unit`) Kotlin compiler 에 의해서 호출지점에서 바로 할당 될 것이다.

### Kotlin 키워드에 해당하는 자바의 지시자들에 대한 이스케이프 처리
몇몇 Kotlin 키워드들은 Java 에서도 역시 유효한 지시자인 경우가 있다.(`in`, `object`, `is`, 등등) 만약 Java 라이브러리가 메서드에 Kotlin 키워드를 사용할 경우, 여러분은 backtic(`) 으로 이스케이프 처리하여 해당 메서드를 호출할 수 있다.
```kotlin
foo.`is`(bar)
```

### Null 안전성 및 플랫폼 타입
자바에서는 레퍼런스가 언제든 `null` 이 될 수 있다는 점은 Java object 가 Kotlin으로 전달될 때 Kotlin의 엄격한 null 안전 요구사항을 무너뜨린다. 자바로 정의된 타입들은 Kotlin에서 특별하게 취급되며 **platform types**라고 불린다. Null 체크는 그러한 타입에 대해서 관용적으로 적용되어 Java 에서와 동일한 안전성이 보장되도록 해준다. (아래에서 더 자세한 내용을 확인하자)

다음의 예제를 확인해보자.
```kotlin
val list = ArrayList<String>() // non-null (constructor result)
list.add("Item")
val size = list.size // non-null (primitive int)
val item = list[0] // platform type inferred (ordinary Java object)
```
우리가 플랫폼 타입의 변수로 메서드 호출을 수행하면, Kotlin은 컴파일타임에 null 가능성에 대한 오류를 제기하진 않겠지만, 이 코드 자체는 런타임에 실패할 것이다. 런타임에 NullPointerException 혹은 Kotlin이 null의 전파를 막기위해 생성한 assertion 의 발생으로 실패하게 된다.
```kotlin
item.substring(1) // allowed, may throw an exception if item == null
```
플랫폼 타입은 **non-denotable** 이다. 이는 해당 언어에서 명시적으로 그것을 작성할 수 없음을 의미한다. 플랫폼 값이 Kotlin 변수에 할당되면, 우리는 타입 추론에 의지하거나(변수는 추론된 플랫폼 타입을 갖게됨), 우리가 예상하는 타입으로 선택할 수 있다(Nullable 과 Non-null 타입이 허용됨).
```kotlin
val nullable: String? = item // allowed, always works
val notNull: String = item // allowed, may fail at runtime
```
만약 우리가 non-null 타입을 선택하면, 컴파일러는 할당 지점에서 assertion을 발생시킬 수 있다. 이것은 Kotlin의 non-null 변수가 null 값을 갖는 것을 방지해 준다. 우리가 플랫폼 값을 Kotlin의 non-null을 기대하는 함수 아규먼트로 전달할때 또한 Assertion 이 발생한다. 전반적으로 컴파일러는 프로그램을 통해 null 이 널리 전파되는 것을 최대한 막을 수 있도록 노력한다.(비록 가끔은 이런 노력이 null의 전파를 전체적으로 제거하는 것은 불가능 할지라도... 제네릭 같은 케이스에)

### 플랫폼 타입 표기법
위에 언급한 것처럼, 플랫폼 타입은 프로그램에서 명시적으로 나타낼 순 없다. 그러므로 언어 자체에 그를 위한 명시적인 문법은 없다. 그럼에도 불구하고, 컴파일러나 IDE 는 가끔 그에 대한 표시를 해줄 필요성이 있다. (에러메시지, 파라미터 정보 등등에서) 그래서 우리는 그것들을 위한 기호를 가지고 있다.
- `T!` 는 "`T` 혹은 `T?`" 를 의미한다.
- `(Mutable)Collection<T>!` 는 "변경 가능하거나 그렇지 않은, 혹은 null일 수 있거나 그렇지 않은 `T` 타입의 자바 컬렉션
- `Array<(out) T>!` "`T 타입(혹은 `T` 의 슈퍼타입)의 자바 배열이며 null일 수 있거나 그렇지 않음

### Nullability 어노테이션
nullability 어노테이션을 가진 자바 타입은 플랫폼 타입으로 표현되지 않고, 실제 Kotlin 의 nullable 혹은 non-null 타입으로 표현된다. 컴파일러는 다음에 나열한 다양한 nullability 어노테이션을 지원한다.
- JetBrains (`org.jetbrains.annotations` 패키지의 `@Nullable`, `@NotNull`)
- Android(`com.android.annotations` 와 `android.support.annotations`)
- JSR-305(`javax.annotation`)
- FindBugs(`edu.umd.cs.findbugs.annotations`)
- Eclipse(`org.eclipse.jdt.annotation`)
- Lombok(`lombok.Nonnull`)

([Kotlin compiler source code](https://github.com/JetBrains/kotlin/blob/master/core/descriptor.loader.java/src/org/jetbrains/kotlin/load/java/JvmAnnotationNames.kt) 에서 전체 목록 확인 가능)

### 매핑된 타입
Kotlin 은 몇몇 자바 타입들을 특별하게 다룬다. 해당 타입들은 자바로부터 그대로 로드되지 않고 그에 상응하는 Kotlin 타입으로 매핑된다. 매핑은 컴파일 타임에 이루어지며, 런타임 표기는 변경되지 않고 유지된다. 자바의 원시 타입들은 그에 상응하는 Kotlin 타입으로 매핑된다.(플랫폼 타입에 대해 상기하자)

|Java type|Kotlin type|
|:---------|:-----------|
|byte|kotlin.Byte|
|short|kotlin.Short|
|int|kotlin.Int|
|long|kotlin.Long|
|char|kotlin.Char|
|float|kotlin.Float|
|double|kotlin.Double|
|boolean|kotlin.Boolean|

몇몇 비-원시타입의 빌트-인 클래스들 또한 매핑되어 있다.

|Java type|Kotlin type|
|:----------|:----------|
|java.lang.Object|kotlin.Any!|
|java.lang.Cloneable|kotlin.Cloneable!|
|java.lang.Comparable|kotlin.Comparable!|
|java.lang.Enum|kotlin.Enum!|
|java.lang.Annotation|kotlin.Annotation!|
|java.lang.Deprecated|kotlin.Deprecated!|
|java.lang.CharSequence|kotlin.CharSequence!|
|java.lang.String|kotlin.String!|
|java.lang.Number|kotlin.Number!|
|java.lang.Throwable|kotlin.Throwable!|

자바의 박싱된 원시 타입은 nullable Kotlin 타입으로 매핑된다.

|Java type|Kotlin type|
|:----------|:----------|
|java.lang.Byte|kotlin.Byte?|
|java.lang.Short|kotlin.Short?|
|java.lang.Integer|kotlin.Int?|
|java.lang.Long|kotlin.Long?|
|java.lang.Character|kotlin.Char?|
|java.lang.Float|kotlin.Float?|
|java.lang.Double|kotlin.Double?|
|java.lang.Boolean|kotlin.Boolean?|

타입 파라미터로 사용 된 박싱된 원시 타입은 플랫폼 타입으로 패밍된다는 것을 기억하자. 예를 들면, `List<java.lang.Integer>` 는 Kotlin 에서 `List<Int!>` 가 된다.

컬렉션 타입은 Kotlin 에서 읽기 전용이나 변경 가능한 타입이 될 수 있다. 그러므로 자바의 컬렉션은 다음과 같이 매핑 된다.(아래 테이블에서 모든 Kotlin 타입은 `kotlin.collections` 패키지에 위치한다.

|Java type|Kotlin read-only type|Kotlin mutable type|Loaded platform type|
|:-----|:-----|:-----|:-----|
|Iterator<T>|Iterator<T>|MutableIterator<T>|(Mutable)Iterator<T>!|
|Iterable<T>|Iterable<T>|MutableIterable<T>|(Mutable)Iterable<T>!|
|Collection<T>|Collection<T>|MutableCollection<T>|(Mutable)Collection<T>!|
|Set<T>|Set<T>|MutableSet<T>|(Mutable)Set<T>!|
|List<T>|List<T>|MutableList<T>|(Mutable)List<T>!|
|ListIterator<T>|ListIterator<T>|MutableListIterator<T>|(Mutable)ListIterator<T>!|
|Map<K, V>|Map<K, V>|MutableMap<K, V>|(Mutable)Map<K, V>!|
|Map.Entry<K, V>|Map.Entry<K, V>|MutableMap.MutableEntry<K, V>|(Mutable)Map.(Mutable)Entry<K, V>!|

자바의 배열은 아래와 같이 매핑된다.

|Java type|Kotlin type|
|:-------|:-------|
|int[]|kotlin.IntArray!|
|String[]|kotlin.Array<(out) String>!|

### Kotlin 에서 자바 제네릭
Kotlin 에서 제네릭은 자바에서와 조금 다르다. 자바 타입을 Kotlin 으로 가져올때 우리는 몇몇 변환을 수행한다.
- 자바의 와일드 카드들은 타입 프로젝션으로 변환된다.
  - `Foo<? extends Bar>` 는 `Foo<out Bar!>!` 가 된다.
  - `Foo<? super Bar>` 는 `Foo<in Bar!>!` 가 된다.
- 자바의 Raw 타입은 스타 프로젝션으로 변환된다.
  - `List` 는 `List<*>!` 로 변환된다. (`List<out Any?>!`

자바에서와 같이 Kotlin 의 제네릭은 런타임에 그 정보가 남아있지 않다. 즉, 오브젝트들은 그 생성자로 전달된 실제 타입 아규먼트에 대한 정보를 전달할 수 없다. `ArrayList<Integer>()` 는 `ArrayList<Character>()` 와 구분이 되지 않는다. 이것은 제네릭이 고려되면 `is` 체크가 불가능해지게 만든다. Kotlin 은 star-projected 제네릭 타입에 대해서만 `is` 체크를 허용한다.
```kotlin
if (a is List<Int>) // Error: cannot check if it is really a List of Ints
// but
if (a is List<*>) // OK: no guarantees about the contents of the list
```

### 자바 배열
Kotlin 에서 배열은 자바에서와 같이 invariant 이다. 이것은 Kotlin 이 우리가 `Array<String>` 을 `Array<Any>` 에 할당할 수 없게 하여 런타임 오류를 방지함을 의미한다. 하위 클래스의 배열을 상위 클래스의 배열로 Kotlin 메서드로 전달하는 것도 금지되어 잇다. 하지만 자바 메서드로는 허용된다. (`Array<(out) String>!` 의 플랫폼 타입을 통해서)

배열은 자바에서 박싱/언박싱으로 성능 비용을 피하기 위해서 원시 데이터 타입으로 사용된다. Kotlin 에서는 구현 상세를 감추므로, 자바코드를 연동하기 위한 방안이 필요하다. 그래서 이런 각각의 원시 배열 타입들을 위한 특화된 클래스들이 있다(`IntArray`, `DoubleArray`, `CharArray`, 등등). 이 클래스들은 `Array` 클래스와 연관되어 있지 않으며, 최대 성능을 위해 자바 원시 배열로 컴파일 된다.

int 형 인덱스를 파라미터로 받는 자바 메서드가 있다고 상상해보자.
```java
public class JavaArrayExample {

    public void removeIndices(int[] indices) {
        // code here...
    }
}
```
원시 값의 배열을 전달하기 위해서 Kotlin에서는 아래와 같이 하면 된다.
```kotlin
val javaObj = JavaArrayExample()
val array = intArrayOf(0, 1, 2, 3)
javaObj.removeIndices(array)  // passes int[] to method
```
JVM 바이트 코드로 컴파일할 때, 컴파일러는 배열로의 접근을 최적화하여 오버헤드가 발생하지 않는다.
```kotlin
val array = arrayOf(1, 2, 3, 4)
array[x] = array[x] * 2 // no actual calls to get() and set() generated
for (x in array) { // no iterator created
    print(x)
}
```
심지어 우리가 인덱스 기반으로 탐색할 때에도, 어떠한 오버헤드도 발생하지 않는다.
```kotlin
for (i in array.indices) { // no iterator created
    array[i] += 2
}
```
마지막으로, in-checks 또한 오버헤드가 없다.
```kotlin
if (i in array.indices) { // same as (i >= 0 && i < array.size)
    print(array[i])
}
```

### 자바 가변인자 (Varargs)