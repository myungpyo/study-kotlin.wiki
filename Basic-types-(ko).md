## 기본 타입
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/BasicTypes.kt)

Kotlin 에서는 모든 것이 오브젝트라고 볼 수 있는데, 이는 우리가 어떠한 변수의 함수들을 호출하거나 속성에 접근할 수 있다는 점에서 그렇다. 특정 타입은 특수한 내부 표현을 가질 수 있다. 예를 들어 Numbers, Characters 그리고 Booleans 들은 실행시간에 원시 값(primitive values) 으로 표현될 수 있다. 하지만 사용자에게 있어 그것들은 일반적인 오브젝트로 보인다. 이번 섹션에서 우리는 Nmbers, Characters, Booleans, Arrays, Strings 같은 Kotlin 에서 사용되는 기본 타입에 대해 다룰 것이다.

### Numbers
Kotlin 에서 수는 Java 와 유사하게 대루어지지만 다른 점들도 있다. 예를 들어, 작은 타입에서 큰 타입으로의 자동 변환이 일어나지 않으며, 몇몇 상황에서 상수도 조금씩 그 동작이 다르다. Kotlin 은 수를 나타내기위해 다음과 같은 내장 타입을 제공한다.

|Type   |Bit width|
| :----: | :-----: |
|Double|64|
|Float|32|
|Long|64|
|Int|32|
|Short|16|
|Byte|8|

Kotlin 에서 Character 는 Numbers 가 아님을 기억하자.

#### 문자 상수
정수 값들을 위해 다음과 같은 문자 상수들이 있다.
- 십진수 : `123`
 - Long 값은 `L`이 끝에 붙는다. : `123L`
- 16진수 : `0x0F`
- 2진수 : `0b00001011`
**8진수는 지원되지 않는다.**
Kotlin 은 또한 부동소수를 위한 관례적인 표현을 지원한다.
- Double 이 기본 : `123.5`, `123.5e10`
- Float 은 `f` 혹은 `F` 가 끝에 붙음. : `123.5f`


#### 문자 상수에서 Underscore ( _ )
상수를 보다 읽기 쉽게 만들기 위해 _ (underscore) 를 사용할 수 있다.
```kotlin
val oneMillion = 1_000_000
val creditCardNumber = 1234_5678_9012_3456L
val socialSecurityNumber = 999_99_9999L
val hexBytes = 0xFF_EC_DE_5E
val bytes = 0b11010010_01101001_10010100_10010010
```

#### 표현식
Java 플랫폼에서 수 타입은 nullable 한 수의 참조 혹은 제네릭과 연관되어 있지 않은 이상, 물리적으로 JVM primitive type (ex> int, long) 으로 저장된다. 앞선 경우에는 boxing(ex> Int, Long) 되어 저장된다.

Boxing 된 수는 Identity 를 유지 하지 않음에 주의하자.
```kotlin
val a: Int = 10000
print(a === a) // Prints 'true'
val boxedA: Int? = a
val anotherBoxedA: Int? = a
print(boxedA === anotherBoxedA) // !!!Prints 'false'!!!
```

위와 같이 Identity 는 보전되지 않지만 Equality 는 보전된다.
```kotlin
val a: Int = 10000
print(a == a) // Prints 'true'
val boxedA: Int? = a
val anotherBoxedA: Int? = a
print(boxedA == anotherBoxedA) // Prints 'true'
```

#### 명시적 변환
서로 다른 표현으로인해 범위가 작은 타입들은 상대적으로 큰 타입의 서브타입이 아니다. 만약 그랬다면 우리는 다음과 같은 경우 문제가 발생했을 것이다.
```kotlin
// Hypothetical code, does not actually compile:
val a: Int? = 1 // A boxed Int (java.lang.Integer)
val b: Long? = a // implicit conversion yields a boxed Long (java.lang.Long)
print(a == b) // Surprise! This prints "false" as Long's equals() check for other part to be Long as well
```

결국 모든 곳에서 Equality 를 경고 없이 잃게 될 것이고, Identity 는 말할 필요도 없다.

결과적으로, 작은 범위의 타입은 더 큰 범위의 타입으로의 암시적 변환이 일어나지 않는다. 이는 우리가 `Byte` 타입을 `Int` 타입의 변수에 명시적 변환 없이는 할당할 수 없다는 것을 의미한다.

```kotlin
val b: Byte = 1 // OK, literals are checked statically
val i: Int = b // ERROR
```
우리는 어떤 수의 범위를 넓히기 위해 명시적으로 변환할 수 있다.

```kotlin
val i: Int = b.toInt() // OK: explicitly widened
```

모든 수 타입은 다음과 같은 변환을 지원한다:

|method|return type|
| :-----: | :-----: |
|toByte()|Byte|
|toShort()|Short|
|toInt()|Int|
|toLong()|Long|
|toFloat()|Float|
|toDouble()|Double|
|toChar()|Char|

암시적 변환이 제공되지 않는다는 점은 크게 문제가 되지 않는데, 타입이 컨텍스트를 기반으로 추론되고 수치 연산은 적절한 변환들을 오버로드하여 제공하기 때문이다. 예를 들면

```kotlin
val l = 1L + 3 // Long + Int => Long
```

#### Operations

Kotlin 는 수 타입에 대해서 적절한 클래스의 멤버로 정의 된 표준 연산자 세트를 제공한다 (컴파일러는 호출을 그에 상응하는 명령으로 최적화 한다). Operator overloading 참고.

```kotlin
val x = (1 shl 2) and 0x000FF000
```

비트 연산자들에 대해서 특별한 문자들이 제공되진 않으며 infix 형태로 제공되는 함수들이 호출 될 수 있다.
예를 들어,

|Operator|Meaning|
|:---:|:---|
|shl(bits)|signed shift left (Java's <<)|
|shr(bits)|signed shift right (Java's >>)|
|ushr(bits)|unsigned shift right (Java's >>>)|
|and(bits)|bitwise and|
|or(bits)|bitwise or|
|xor(bits)|bitwise xor|
|inv()|bitwise inversion|

#### 부동 소수점 수 비교
이번 섹션에서 다루는 부동 소수점 수 연산들은 다음과 같다.
- Equality 확인 : `a == b` 그리고 `a != b`
- 비교 연산자들 : `a < b`, `a > b`, `a <= b`, `a >= b`
- 범위 생성 및 확인 : `a..b`, `x in a..b`, `x !in a..b`

피연산자 `a` 와 `b`가 정적으로 `Float` 이나 `Double` 혹은 그에 상응하는 nullable 한 타입으로 판명되면 (타입이 정의 되거나, 추론되거나, 스마트 캐스트의 결과로), 그 수나 이루는 범위에 대한 연산은 부동소수점 연산을 위한 IEEE 754 표준을 따른다.

하지만 제너릭 사용을 지원하고 정렬을 제공하기 위해서, 피연산자가 정적으로 부동 소수로 정의되지 않을 경우(`Any`, `Comparable<...>` 연산은 표준에 부합하지 않는 `Float`과 `Double` 의 `equals` 와 `compareTo` 구현을 따른다. 이는 곧 다음과 같다.
- `NoN` 은 그 자체와 같은 것으로 간주.
- `NaN` 은 `POSITIVE_INFINITY` 를 포함한 그 어떤 것보다 크다.
- `-0.0` 은 `0.0` 보다 작은 것으로 간주.

#### 문자들
Characters are represented by the type Char. They can not be treated directly as numbers
문자들은 `Char` 타입으로 표현되며 C, Java 에서는 수치 표현으로 직접적으로 사용할 수 있지만 Kotlin 에서 `Char` 는 수치로써 직접적으로 사용될 수 없다.

```kotlin
fun check(c: Char) {
    if (c == 1) { // ERROR: incompatible types
        // ...
    }
}
```

문자 상수는 홑따옴표로 표기한다: '1'. 제어 문자는 \(backslash) 를 이용하여 이스케이프 한며 다음과 같은 이스케이프 스퀀스가 지원된다: \t, \b, \n, \r, \', \", \\, \$. 그 이외의 문자를 인코드 하기 위해서는 유니코드 이스케이프 시퀀스 문법을 사용해야 한다. '\uFF00'.

우리는 명시적으로 문자를 정수로 변환 할 수는 있다:

```kotlin
fun decimalDigitValue(c: Char): Int {
    if (c !in '0'..'9')
        throw IllegalArgumentException("Out of range")
    return c.toInt() - '0'.toInt() // Explicit conversions to numbers
}
```
수 타입과 같이, 문자들은 Nullable 참조가 필요한 경우 Boxing 된다. 물론 Boxing 연산에 의해 Identity 는 보존되지 않는다.

#### Booleans

`Boolean` 은 boolean 타입을 나타내며 두개의 값을 갖는다: true 와 false.
Boolean 값들도 Nullable 참조가 필요할 경우에는 Boxing 된다.

boolean 의 빌트인 연산자들은 아래를 포함한다.

|Operator|Meaning|
| --- | --- |
|\|\||lazy disjunction|
|&&|lazy conjunction|
|!|negation|

#### Arrays

Kotlin 에서 배열들은 `Array` 클래스로 표현되며 연산자 오버로딩을 통해 []로 변환되는 `get` 과 `set` 함수를 가지고 있다. 또한, `size` 속성을 포함한 몇몇 유용한 함수들을 가지고 있다.

```kotlin
class Array<T> private constructor() {
    val size: Int
    operator fun get(index: Int): T
    operator fun set(index: Int, value: T): Unit

    operator fun iterator(): Iterator<T>
    // ...
}
```
배열을 생성하기 위해, 우리는 `arrayOf()` 라이브러리 함수를 사용하고 항목 값들을 넘길 수 있다. 결국 `arrayOf(1, 2, 3)` 은 배열 [1, 2, 3]을 만든다. 다른 방식으로는, `arrayOfNulls()` 라이브러리 함수를 사용하여 명시된 사이즈의 null 항목들로 초기화 된 배열을 만들 수 있다.

또 다른 방식으로는 배열 크기와 배열의 각 Index 에 따른 초기값을 반환하는 함수를 파라미터로 받는 팩토리 함수를 사용하여 배열을 생성할 수도 있다.

```kotlin
// Creates an Array<String> with values ["0", "1", "4", "9", "16"]
val asc = Array(5, { i -> (i * i).toString() })
```
위에서 말한 것 처럼, [] 연산은 멤버 함수인 `get()` 과 `set()` 을 호출하는 것과 같다.

Note : Java 와 달리 Kotlin 에서 배열은 Invariant 이다. 다시 말해 Kotlin 은 우리가 `Array<String>` 을 `Array<Any>` 에 할당하는 것을 허용하지 않는다. 이런 변환은 사실 런타임 오류의 가능성이 있다. (하지만 여러분은 `Array<out Any>` 를 사용할 수는 있다. (Type Projections 참조)

Kotlin 은 Boxing 의 오버헤드 없이 primitive 타입 배열을 표현하기에 특화된 클래스들을 가지고 있다: `ByteArray`, `ShortArray`, `IntArray` 등등. 이 클래스들은 `Array` 와 상속 관계가 없지만 `Array` 와 같은 세트의 메서드와 속성을 가지고 있다. 이들 각각은 또한 상응하는 팩토리 함수를 가지고 있다:

```kotlin
val x: IntArray = intArrayOf(1, 2, 3)
x[0] = x[1] + x[2]
```

#### Strings

문자열들은 `String` 으로 표현되며 불변이다. 문자열들의 요소들은 문자(`Char`) 이며 Index 연산을 통해 접근할 수 있다: s[i]. 문자열은 for-loop 을 통해 순회할 수 있다.

```kotlin
for (c in str) {
    println(c)
}
```

여러분은 `+` 연산자를 통해 문자열들을 연결할 수 있다. 이것은 또한 표현식의 첫번째 요소가 문자열인 경우에 한해서 다른 타입의 값들을 문자열과 연결하는데도 동작한다.

```kotlin
val s = "abc" + 1
println(s + "def")
```
대부분의 경우 string templates 나 raw strings 가 문자열 연결 보다는 선호된다는 것을 기억하자.


#### 문자 상수

Kotlin 은 두가지 타입의 문자열 상수를 갖는다: 이스케이프 문자들을 가지고 있을 수도 있는 escaped strings 와 개행문자와 임의의 텍스트를 가진 raw strings 이다. excaped string 은 Java 의 String 과 매우 유사하다.

```kotlin
val s = "Hello, world!\n"
```

이스케이프는 관례적으로 사용되는 방식과 같이 \(backslash) 를 사용한다. 지원되는 이스케이프 시퀀스들의 목록은 위에서 언급했었다.

raw string 은 삼중 따옴표(""")로 구분되며 이스케이프 문자를 제외한 어떠한 문자든 포함될 수 있다.(개행 포함):

```kotlin
val text = """
    for (c in "foo")
        print(c)
"""
```
You can remove leading whitespace with trimMargin() function:
여러분은 `trimMargin()` 함수를 이용하여 전후 공백을 제거할 수 있다.
```kotlin
val text = """
    |Tell me and I forget.
    |Teach me and I remember.
    |Involve me and I learn.
    |(Benjamin Franklin)
    """.trimMargin()
```
기본적으로 | 가 Margin prefix 로 사용되지만 `trimMargin(">")` 과 같이 파라미터로 전달하여 다른 문자를 사용할 수 있다.

#### String Templates

문자열들은 템플릿 표현들을 가질 수 있는데 이것은 평가될 수 있고 그 결과가 문자열과 연결될 수 있는 코드 조각을 의미한다. 템플릿 표현은 $(dollar) 표기로 시작하며 단순히 어떤 변수를 지칭하거나:

```kotlin
val i = 10
val s = "i = $i" // evaluates to "i = 10"
```
또는 중괄호를 이용하여 임의의 표현식을 나타낼 수 있다:

```kotlin
val s = "abc"
val str = "$s.length is ${s.length}" // evaluates to "abc.length is 3"
```

템플릿들은 raw strings 및 escaped strings 모두에서 지원된다. 만약 여러분이 $ 문자를 raw string 에서 나타내고자 한다면 (backslash 이스케이프가 지원되지 않음), 아래와 같은 문법을 사용해야 한다.

```kotlin
val price = """
${'$'}9.99
"""
```
