## 함수
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/Functions.kt)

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
- `infix` 키워드로 표시된 경우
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
기본 값은 타입 뒤에 **=** 표시에 이어지는 값으로 정의된다.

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
블록 바디를 갖는 함수는 `Unit`을 반환하려는 의도가 아니라면(옵셔널한) (Single line expression function 과 달리) 명시적으로 반환타입을 지정해줘야 한다. Kotlin 은 블록 바디를 갖는 함수의 반환 타입을 추론하지 못한다. 왜냐하면 그러한 함수들은 바디에 복잡한 분기들이 있기 때문이며, 코드를 읽는 이에게도 반환타입이 명확해지지 않게 될 것이기 때문이다.(가끔은 컴파일러 조차도 명확한 반환 타입을 알 수 없을 것이다).

### 동적 아규먼트 개수 (Varargs)
어떤 함수의 어떤 파라미터(일반적으로 마지막 파라미터)는 `vararg` 로 표시될 수 있다.
```kotlin
fun <T> asList(vararg ts: T): List<T> {
    val result = ArrayList<T>()
    for (t in ts) // ts is an Array
        result.add(t)
    return result
}
```
동적 길이 아규먼트 함수에 아규먼트 전달:
```kotlin
val list = asList(1, 2, 3)
```
함수 안에서 `T` 타입 `vararg` 파라미터는 `T` 의 배열로 보인다. 위 예제에서 `ts` 값의 타입은 `Array<out T>` 이다.

오로지 한개의 파라미터만 `vararg`로 표시될 수 있을 것이다. 만약 `vararg` 파라미터가 마지막 파라미터가 아니라면, `vararg` 파라미터 이후의 파라미터들은 명명된 아규먼트 문법을 이용하여 전달하거나, 파라미터가 함수 타입이라면 괄호 밖의 람다로 전달 될 수 있다.

`vararg` 함수를 호출할 때 우리는 `asList(1, 2, 3)` 과 같이 하나 하나 값을 넘기거나, 이미 배열을 가지고 있고 그 항목들을 함수로 넘기고 있다면 우린 **spread** 연산자를 사용할 수 있다. (* 를 배열 앞에 붙여서)
```kotlin
val a = arrayOf(1, 2, 3)
val list = asList(-1, 0, *a, 4)
```

### 함수의 범위
Kotlin 에서 함수는 파일의 최상위 레벨에 정의될 수 있으며, 이는 Java나 C#, Scala 와 같은 언어와 달리 함수를 정의하기 위해 클래스가 필수는 아님을 의미한다. 최상위 레벨 함수 이외에 멤버 함수와 확장 함수로써 지역적으로 정의될 수 있다.

### 지역 함수
Kotlin은 지역 함수를 지원한다. (함수안에 정의되는 함수)
```kotlin
fun dfs(graph: Graph) {
    fun dfs(current: Vertex, visited: Set<Vertex>) {
        if (!visited.add(current)) return
        for (v in current.neighbors)
            dfs(v, visited)
    }

    dfs(graph.vertices[0], HashSet())
}
```
지역 함수는 지역 함수가 정의 된 외부 함수의 지역 변수(closure)에 접근할 수 있다. 그러므로 위와 같은 케이스에서 `visited` 는 지역 변수가 될 수 있다.
```kotlin
fun dfs(graph: Graph) {
    val visited = HashSet<Vertex>()
    fun dfs(current: Vertex) {
        if (!visited.add(current)) return
        for (v in current.neighbors)
            dfs(v)
    }

    dfs(graph.vertices[0])
}
```

### 멤버 함수
멤버 함수는 클래스나 오브젝트 안에 정의 된 함수이다.
```kotlin
class Sample() {
    fun foo() { print("Foo") }
}
```
멤버 함수는 . (dot) 표기법으로 호출된다.
```kotlin
Sample().foo() // creates instance of class Sample and calls foo
```
클래스와 멤버 오버라이딩에 대한 더 자세한 정보는 (Classes 와 Inheritance 챕터 참고)

### 제네릭 함수
함수들은 함수 이름 바로 앞에 < > 꺾쇠로 표기하여 제네릭 파라미터를 가질 수 있다.
```kotlin
fun <T> singletonList(item: T): List<T> {
    // ...
}
```
제네릭에 대한 더 자세한 정보는 Generics 챕터 참고.

### 인라인 함수, 확장 함수, 고차 함수
위 함수들은 모두 개별 챕터에서 자세히 다룸.

### 꼬리 재귀 함수
Kotlin 은 꼬리 재귀라 알려진 함수형 프로그래밍 스타일을 지원한다. 이것은 반목문으로 작성될 수 있는 어떤 알고리즘을 스택 오버플로우의 위험 없이 재귀함수로 작성할 수 있게 해 준다. 함수가 `tailrec` 로 표기되고 요구되는 형식을 만족하면, 컴파일러가 재귀를 최적화 해서 빠르고 효율적인 루프 기반 버전으로 변경한다.
```kotlin
tailrec fun findFixPoint(x: Double = 1.0): Double
        = if (x == Math.cos(x)) x else findFixPoint(Math.cos(x))
```
이 코드는 수학의 상수값인 코사인의 고정소수점을 계산한다. 이 코드는 1.0에서 시작해서 더 이상 값이 바뀌지 않을 때까지
Math.cos를 반복해서 호출한다. 결과는 0.7390851332151607이다. 이 코드는 전통적인 방식의 다음 코드와 같다.
```kotlin
private fun findFixPoint(): Double {
    var x = 1.0
    while (true) {
        val y = Math.cos(x)
        if (x == y) return y
        x = y
    }
}
```
tailrec 제한자가 가능하려면 함수는 반드시 마지막에 자신을 호출해야 한다. 재귀 호출 뒤에 다른 코드가 있다면 꼬리 재귀를 사
용할 수 없다. try/catch/finally 블록에서는 사용할 수 없다. 현재 재귀 호출은 JVM 기반에서만 지원한다.