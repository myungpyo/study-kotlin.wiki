## 열거형 클래스
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/EnumClasses.kt)

열거형 클래스의 기본적인 사용례는 타입에 안전한 열거형의 구현이다.
```kotlin
enum class Direction {
    NORTH, SOUTH, WEST, EAST
}
```
각각의 열거형 상수는 오브젝트이다. 열거형 상수는 , (comma)로 구분된다.

## 초기화
각가의 열거형은 열거형 클래스의 객체이기 때문에, 초기화 될 수 있다.
```kotlin
enum class Color(val rgb: Int) {
        RED(0xFF0000),
        GREEN(0x00FF00),
        BLUE(0x0000FF)
}
```

### 익명 클래스
이넘 상수들은 그들 자체의 익명 클래스를 선언할수도 있다.
```kotlin
enum class ProtocolState {
    WAITING {
        override fun signal() = TALKING
    },

    TALKING {
        override fun signal() = WAITING
    };

    abstract fun signal(): ProtocolState
}
```
베이스 클래스를 오버라이드 하는 것 외에 상응하는 메서드를 가질 수 있다. 만약 열거형 클래스가 어떤 멤버를 정의하면, 이넘 상수 정의와 멤버 정의 사이에 마치 Java 와 같이 ; (semi-colon) 으로 구분해 줘야 한다.

### 열거형 상수 사용하기
Java 에서와 마찬가지로, Kotlin 에서 열거형 클래스는 정의된 전체 열거형 상수를 확인할 수 있는 메서드와 열거형 이름으로 특정 열거형 상수를 가져올 수 있는 메서드를 제공한다. 이런 메서드들의 시그니처는 다음과 같다. (열거형 클래스의 이름은 `EnumClass`라 가정한다.)
```kotlin
EnumClass.valueOf(value: String): EnumClass
EnumClass.values(): Array<EnumClass>
```
`valueOf()` 메서드는 요청한 이름이 클래스에 정의된 어떠한 상수와도 매칭되지 않으면 `IllegalArgumentException` 를 던진다.

Kotlin 1.1 부터 열거형 클래스의 상수에 제네릭한 방법으로 접근하는 것이 허용된다. `enumValues<T>`, `enumValueof<T>` 함수를 이용.
```kotlin
enum class RGB { RED, GREEN, BLUE }

inline fun <reified T : Enum<T>> printAllValues() {
    print(enumValues<T>().joinToString { it.name })
}

printAllValues<RGB>() // prints RED, GREEN, BLUE
```
모든 열거형 상수는 열거형 정의해에 그 이름과 위치를 획득할 수 있는 속성을 가지고 있다.
```kotlin
val name: String
val ordinal: Int
```
열거형 상수는 또한 `Comparable` 인터페이스를 구현하고 있으며, 비교는 열거형 상수에 그들이 정의 된 순서에 기반한다.