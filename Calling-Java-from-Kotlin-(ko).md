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