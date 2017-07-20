## 함수

### 함수 정의
Kotlin 에서 함수는 `fun` 키워드를 이용하여 정의된다.
```kotlin
fun double(x: Int): Int {
    return 2*x
}
```
### 함수의 사용
함수의 호출은 전통적인 방식을 따른다.
```kotlin
val result = double(2)
```
멤버 함수의 호출은 . (dot notation) 을 이용한다.
```kotlin
Sample().foo() // create instance of class Sample and call foo
```

### Infix notation
함수는 다음의 경우에 infix notation 을 이용하여 호출 될 수 있다.
- 멤버 함수이거나 확장 함수일 경우
- 파라미터를 1개만 갖는 경우
- `infox` 키워드로 표시된 경우
```kotlin
// Define extension to Int
infix fun Int.shl(x: Int): Int {
...
}

// call extension function using infix notation

1 shl 2

// is the same as

1.shl(2)
```

### 파라미터
함수 파라미터는 파스칼 표기법을 따른다. (이름: 타입). 파라미터들은 , (comma) 로 구분되어진다. 각각의 파라미터는 명시적으로 타입이 지정되어야 한다.
```kotlin
fun powerOf(number: Int, exponent: Int) {
...
}
```

### 아규먼트 기본 값
함수 파라미터들은 상응하는 아규먼트가 생략되었을 경우 사용 될 기본 값을 가질 수 있다. 이것은 다른 언어에 비해서 오버로드 되는 함수의 개수를 줄여준다.
```kotlin
fun read(b: Array<Byte>, off: Int = 0, len: Int = b.size) {
...
}
```
기본 값은 타입 되에 **=** 표시에 이어지는 값으로 정의된다.

오버라이드 된 메서드는 항상 기반 메서드와 동일한 기본 파라미터 값을 사용한다. 기본 값을 갖는 메서드를 오버라이드 할때, 기본 파라미터 값은 메서드 시그니처에서 생략되어야 한다.
```kotlin
open class A {
    open fun foo(i: Int = 10) { ... }
}

class B : A() {
    override fun foo(i: Int) { ... }  // no default value allowed
}
```

### 이름이 지정된 아규먼트
함수 파라미터들은 함수 호출 시 이름이 지정될 수 있다. 이것은 어떤 함수가 파라미터 개수가 많거나 기본 값을 가진 파라미터가 많은 경우 매우 유용하다.

다음과 같은 함수가 주어졌을 때
```kotlin
fun reformat(str: String,
             normalizeCase: Boolean = true,
             upperCaseFirstLetter: Boolean = true,
             divideByCamelHumps: Boolean = false,
             wordSeparator: Char = ' ') {
...
}
```
우리는 기본 값을 이용하여 다음과 같이 호출할 수 있다.
```kotlin
reformat(str)
```
하지만, 기본값을 이용하지 않을 경우 함수 호출은 아래와 유사할 것이다.
```kotlin
reformat(str, true, true, false, '_')
```
명명된 아규먼트를 이용하면 좀더 가독성 좋은 코드를 만들 수 있다.
```kotlin
reformat(str,
    normalizeCase = true,
    upperCaseFirstLetter = true,
    divideByCamelHumps = false,
    wordSeparator = '_'
)
```
그리고 만약 모든 아규먼트가 필요한 것이 아니라면
```kotlin
reformat(str, wordSeparator = '_')
```
Java 함수를 호출할 때는 명명된 아규먼트 문법을 사용할 수 없다는 것을 알아두자. 이것은 Java bytecode 는 항상 함수 파라미터 이름을 가지고 있지 않기 때문이다.

### Unit 반환 함수
만약 어떤 함수가 어떤 값도 반환하지 않는다면, 그 반환 타입은 `Unit` 이다. `Unit`은 오직 하나의 값 `Unit` 을 갖는 타입이다. 이 값은 명시적으로 반환될 필요는 없다.
```kotlin
fun printHello(name: String?): Unit {
    if (name != null)
        println("Hello ${name}")
    else
        println("Hi there!")
    // `return Unit` or `return` is optional
}
```
`Unit` 반환 타입 정의 역시 옵셔널이다. 이 코드는 다음과 동일하다.
```kotlin
fun printHello(name: String?) {
    ...
}
```

### 단일 표현식 함수
함수가 단일 표현식을 반환한다면, 함수 블록을 정의하는 브래킷 { } 은 생략 가능하고, 표현식은 **=** 심볼 뒤에 올 수 있다.
```kotlin
fun double(x: Int): Int = x * 2
```
컴파일러에 의해 반환 값의 타입이 추론될 수 있다면 반환 값 타입의 명시적인 정의는 옵셔널이다.
```kotlin
fun double(x: Int) = x * 2
```

### 명시적인 반환 타입
