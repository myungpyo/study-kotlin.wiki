## Data class
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/DataClasses.kt)

우리는 주된 목적이 데이터를 보관하는 용도인 클래스들은 자주 생성하곤 한다. 이런 타입의 클래스에서 데이터를 다루기 위한 표준적인 기능들은 기계적으로 추론될 수 있다. Kotlin 에서는 이런 클래스를 **data class** 라고 부르며 `data` 라고 표기한다.
```kotlin
data class User(val name: String, val age: Int)
```

컴파일러는 주 생성자에 정의된 모든 속성들에대해서 아래와 같은 멤버들을 자동적으로 생성한다.
- `equals()` / `hashCode()` 쌍
- `toString()` 을 `"User(name=John, age=42)" 와 같은 형식으로 정의
- 정의된 순서에 따른 `componentN()` 함수 정의 (관련 챕터 참고)
- `copy()` 함수 (아래 설명 참고)

만약 클래스 바디에 이것들 중 하나라도 명시적으로 정의하거나 상위 클래스로부터 오버라이드 한 것이 있다면, 해당 멤버에 대해서는 자동 생성하지 않는다.

자동 생성 코드의 일관적이고 명확한 동작을 위해서 데이터 클래스는 다음의 요구사항을 만족해야 한다.
- 주 생성자는 적어도 하나의 파라미터를 가져야 한다.
- 주 생성자의 모든 파라미터는 `val` 혹은 `var` 로 정의 되어야 한다.
- 데이터 클래스는 다음과 같은 타입이 될 수 없다. = abstract, open, sealed, inner
- Kotlin 1.1 이전에는 인터페이스 구현만 추가할 수 있었으나, 이후에는 다른 클래스의 상속도 가능하다.

JVM 환경에서 만약 생성된 클래스가 기본 생성자(파라미터 없는)가 필요한 경우 모든 속성의 기본 값이 명시되어야 한다.
```kotlin
data class User(val name: String = "", val age: Int = 0)
```

### 복사
종종 우리는 어떤 오브젝트의 특정 속성만 변경하기 위해 오브젝트를 복사할 필요가 있다. 이러한 목적을 위해 `copy()` 함수가 생성된다. 위에서 예로 든 `User` 클래스의 경우 복사 함수의 구현은 아래와 같다.
```kotlin
fun copy(name: String = this.name, age: Int = this.age) = User(name, age) 
``` 
이러한 복사 함수로 인해 우리는 아래와 같이 코딩할 수 있다.
```kotlin
val jack = User(name = "Jack", age = 1)
val olderJack = jack.copy(age = 2)
```

### 데이터 클래스와 속성 추출
데이터 클래스의 component function 들은 속성 추출에 사용된다.
```kotlin
val jane = User("Jane", 35) 
val (name, age) = jane
println("$name, $age years of age") // prints "Jane, 35 years of age"
```

### 표준 데이터 클래스
표준 라이브러리는 `Pair` 와 `Tuple` 을 제공하긴 하지만 대부분의 경우에 직접 이름 붙인 데이터 클래스가 디자인 관점에서 더 나은 선택이 될 수 있다. 왜냐하면 그렇게 하는 것이 속성들에 의미있는 이름을 붙여줌으로써 코드의 가독성을 더 높여주기 때문이다.