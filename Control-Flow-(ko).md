## Control Flow
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/ControlFlow.kt)

### If 문
Kotlin 에서 if 는 표현식이다. 다시말해, 그것은 값을 반환한다. 그러므로 Kotlin 에는 삼항연산자(condition ? then : else) 가 없다. 왜냐하면 if 자체가 기본적으로 해당 역할을 수행하기 때문이다.

```kotlin
// Traditional usage 
var max = a 
if (a < b) max = b

// With else 
var max: Int
if (a > b) {
    max = a
} else {
    max = b
}
 
// As expression 
val max = if (a > b) a else b
```

`if` 분기는 블록 { } 으로 표현될 수 있고, 블록 안에서 마지막 표현식이 블록의 값이다.
```kotlin
val max = if (a > b) {
    print("Choose a")
    a
} else {
    print("Choose b")
    b
}
```

만약 여러분이 `if`를 statement 가 아니라 expression 으로 사용하면(예를 들어, 그 값을 반환하거나 어떤 변수에 할당하면), 그 expression 은 `else` 브랜치를 가져야 한다. (grammar for if 참고)

### When 문
`When` 은 C 와 같은 언어들의 switch 연산을 대체하며 그 단순한 형식은 아래와 같다.
```kotlin
when (x) {
    1 -> print("x == 1")
    2 -> print("x == 2")
    else -> { // Note the block
        print("x is neither 1 nor 2")
    }
}
```

`when` 은 그 파라미터를 가지고 있는 모든 브랜치에 순차적으로 조건이 맞을 때 까지 매칭한다. `when`은 expression 혹은 statement 모두로 이용될 수 있다. 만약 expression 으로 이용되면, 매칭된 브랜치의 값이 전체 expression 의 값이 된다. 만약 statement 로 사용되면, 각각의 브랜치의 값은 무시된다. (`if`와 같이 각각의 브랜치는 block {} 이 될 수 있고, 그 값은 block 의 가장 마지막 expression 이다.)

`else` 브랜치는 다른 모든 브랜치가 매칭되지 않을 경우 매칭 된다. 만약 `when`이 expression 으로 사용되면 컴파일러가 모든 가능한 브랜치가 정의된 것으로 판한하지 않는 이상 `else` 브랜치는 필수이다.

만약 많은 케이스들이 동일한 방식으로 처리되어야 한다면, 브랜치 조건들은 , (comma) 로 구분될 수 있다.
```kotlin
when (x) {
    0, 1 -> print("x == 0 or x == 1")
    else -> print("otherwise")
}
```

우리는 브랜치 조건으로 상수 뿐 아니라 임의의 표현식도 사용할 수 있다.
```kotlin
when (x) {
    parseInt(s) -> print("s encodes x")
    else -> print("s does not encode x")
}
```

또한 우리는 `range` 혹은 `collection` 에 특정 값이 포함되는지 아닌지도 브랜치로 표현할 수 있다.
```kotlin
when (x) {
    in 1..10 -> print("x is in the range")
    in validNumbers -> print("x is valid")
    !in 10..20 -> print("x is outside the range")
    else -> print("none of the above")
}
```

또다른 방식은 어떤 값이 특정 타입인지 아닌지를 판단하는 것이다. `smart casts` 로 인해 어떠한 추가적인 체크없이 타입의 메서드나 속성에 접근할 수 있음을 확인하자.
```kotlin
fun hasPrefix(x: Any) = when(x) {
    is String -> x.startsWith("prefix")
    else -> false
}
```

`when` 은 그리고 `if-else if` 체인의 대체재로 사용될 수 있다. 만약 파라미터가 제공되지 않으면 브랜치 조건들은 단순히 boolean 표현들이며 그 조건이 true 일 경우 해당 브랜치가 실행된다.
```kotlin
when {
    x.isOdd() -> print("x is odd")
    x.isEven() -> print("x is even")
    else -> print("x is funny")
}
```
(grammar for when 참고)

### For Loops
`for` 루프는 interator 를 제공하는 것이면 무엇이든 순회한다. 문법은 아래와 같다:
```kotlin
for (item in collection) print(item)
```
For 의 바디는 block { } 이 될 수 있다.
```kotlin
for (item: Int in ints) {
    // ...
}
```

위에 언급한 것처럼, `for`는 iterator 를 제공하는 것이면 무엇이든 순회할 수 있다.
- 멤버 혹은 확장 함수로 `iterator()`를 갖으며 그 반환 타입이
  - 멤버 혹은 확장 함수로 `next()` 와
  - 멤버 혹은 확장 함수로 Boolean 을 반환하는 `hasNext()` 를 갖는 것.
이 세가지 함수들은 `operator` 로 표기되어야 한다.

배열을 순회하는 `for` 루프는 `iterator` 오브젝트를 생성하지 않는 Index 기반의 반복문으로 컴파일 된다.
만약 여러분이 배열이나 리스트의 index 기반 순회를 하고 싶으면 아래와 같이 하면 된다:
```kotlin
for (i in array.indices) {
    print(array[i])
}
```
이러한 "iteration through a range"의 경우 부가적인 오브젝트 생성이 없는 최적화된 구현으로 컴파일 됨을 알아두자.

위와 같은 Index 순회 대신 `withIndex`를 통해 항목도 함께 순회할 수 있다.
```kotlin
for ((index, value) in array.withIndex()) {
    println("the element at $index is $value")
}
```
(grammar for for 참고)

### While Loops
`while` 과 `do...while` 은 일반적인 방식으로 동작한다.
```kotlin
while (x > 0) {
    x--
}

do {
    val y = retrieveData()
} while (y != null) // y is visible here!
```
(grammar for while 참고)

### 루프에서 Break 과 continue
Kotlin 은 루프에서 전통적인 break 과 continue 연산자를 지원한다.