## 고차함수와 람다
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/Lambdas.kt)

### 고차함수
고차 함수란 함수를 파라미터로 받거나 반환하는 함수이다. 그러한 함수의 좋은 예로 `lock()` 을 들 수 있는데, 이는 lock 오브젝트와 함수를 전달 받아, lock 를 획득하고 함수를 수행하고 lock 을 해제한다.
```kotlin
fun <T> lock(lock: Lock, body: () -> T): T {
    lock.lock()
    try {
        return body()
    }
    finally {
        lock.unlock()
    }
}
```
위 코드에 대해 이야기해 보자: `body` 는 함수 타입 `() -> T`를 가지고 있다. 이러한 함수 타입은 파라미터가 없고 `T` 타입의 값을 반환하는 함수로 생각할 수 있다. 이 함수는 **try** 블록 안에서 호출되며, `lock` 에 의해 보호되고 그 결과는 `lock()` 함수에 의해 반환된다.

만약 우리가 `lock()`을 호출하길 원하면 우리는 다른 함수를 아규먼트로 하여 호출할 수 있다. (Function reference 참고)
```kotlin
fun toBeSynchronized() = sharedResource.operation()

val result = lock(lock, ::toBeSynchronized)
```
다른 방식으로, 더 편리한 방법은 람다 표현식을 넘기는 것이다.
```kotlin
val result = lock(lock, { sharedResource.operation() })
```

람다 표현식에 대해서는 아래에서 더 자세하게 다루겠지만, 이 세션을 이어나가기 위해서 간략하게 훑어보자.
- 람다 표현식은 항상 중괄호 { } 로 둘러 쌓여 있다.
- 파라미터가 있다면 `->` 표시 앞에 표시되며 타입은 생략될 수 있다.
- 함수 바디가 있다면 `->` 표시 뒤에 온다.

Kotlin 에서는 함수 파라미터로서 람다 표현식에 대한 관례가 있는데, 만약 함수의 마지막 파라미터가 함수타입이고, 해당 파라미터에 람다 표현식을 전달하려 한다면 함수 괄호 밖에 람다 표현식을 둘 수 있다.
```kotlin
lock (lock) {
    sharedResource.operation()
}
```

고차함수의 다른 예로는 `map()` 을 들 수 있다.
```kotlin
fun <T, R> List<T>.map(transform: (T) -> R): List<R> {
    val result = arrayListOf<R>()
    for (item in this)
        result.add(transform(item))
    return result
}
```
이 함수는 다음과 같이 호출 될 수 있다.
```kotlin
val doubled = ints.map { value -> value * 2 }
```

위 호출에서 함수 파라미터 영역의 괄호가 아얘 생략되었음을 확인하자. 만약 람다 표현식이 함수의 유일한 파라미터라면 함수 파라미터를 위한 괄호 역시 생략될 수 있다.

### it (단일 파라미터일 경우 암시적 이름)
또 다른 유용한 규칙은 만약 함수가 하나의 파라미터만 갖는다면, 그 파라미터 정의는 생략될 수 있고(-> 가 뒤따르는), 그 이름은 `it`이 될 것이다.
```kotlin
ints.map { it * 2 }
```
이 규칙은 `LINQ-style` 코드의 작성을 허용한다.
```kotlin
strings.filter { it.length == 5 }.sortBy { it }.map { it.toUpperCase() }
```

### 사용하지 않을 변수는 _ (underscore) 표기 (Kotlin 1.1 부터 지원)
만약 람다 파라미터가 사용되지 않으면, 그 이름 대신 _ (underscore) 를 사용할 수 있다.
```kotlin
map.forEach { _, value -> println("$value!") }
```

### Destructuring in Lambdas (since 1.1)
람다에서 역구조화(destructuring) 는 **destructuring declarations** 의 한 부분으로 다루고 있다.

### Inline Functions
때때로 인라인 함수를 이용하여 고차함수의 성능을 향상하는 것이 이익일 경우가 있다. (inline function 챕터 참고)

### 람다 표현과 익명 함수
람다 표현 혹은 익명 함수는 "function literal" 이다. 즉 명시적으로 정의되진 않았지만, 표현식으로써 즉시 전달된 함수이다. 다음 예제를 보자.
```kotlin
max(strings, { a, b -> a.length < b.length })
```
함수 `max`는 고차 함수이다. 이 함수는 두번째 아규먼트 값으로 함수를 받는다. 이 두번째 아규먼트는 그 자체로 함수인 표현식이다.(function literal). 함수로써 이것은 다음과 같다.
```kotlin
fun compare(a: String, b: String): Boolean = a.length < b.length
```

### Function types
다른 함수를 파라미터로 받는 함수에서 우리는 해당 파라미터에 대해서 함수 타입을 명시해 줘야 한다. 예를들어, 위에서 언급한 `max` 함수는 다음과 같이 정의된다.
```kotlin
fun <T> max(collection: Collection<T>, less: (T, T) -> Boolean): T? {
    var max: T? = null
    for (it in collection)
        if (max == null || less(max, it))
            max = it
    return max
}
```
파라미터 `less` 는 `(T, T) -> Boolean` 타입이다. 즉, `T` 타입 파라미터 두개를 전달 받고 `Boolean` 타입을 반환하는 함수이다.(첫번째 값이 두번째 값보다 작으면 true)

함수 바디에서(line 4), `less` 는 함수로 사용된다. (`T`타입 아규먼트 두개를 전달함으로써 호출된다.)

함수 타입은 위와같이 쓰이거나 만약 여러분이 각 파라미터 명칭을 주고 싶다면 명명된 파라미터로 쓰일 수 있다.
```kotlin
val compare: (x: T, y: T) -> Int = ...
```

### 람다 표현식 문법
람다 표현식의 전체 문법 형식, 즉 함수 타입 수식은 다음과 같다.
```kotlin
val sum = { x: Int, y: Int -> x + y }
```
람다 표현식은 항상 { } 중괄호로 감싸져 있고, 파라미터 정의는 전체 문법 형식을 따르면 괄호안에 정의 되고 부가적으로 타입 어노테이션을 갖는다. 함수 바디는 `->` 이후에 나오게 된다. 만약 람다의 추론된 반환 타입이 `Unit` 이 아니면, 람다 바디 안에서 마지막(혹은 단일) 표현식이 반환 값으로 여겨진다.

만약 우리가 모든 옵셔널한 어노테이션을 제외하면, 남은것은 아래와 같은 모습이다.
```kotlin
val sum: (Int, Int) -> Int = { x, y -> x + y }
```
람다 표현식이 오직 하나의 파라미터만 갖는 것은 매우 일반적이다. 만약 Kotlin이 스스로 그 시그니처를 판별한다면, 그것은 우리가 그 하나의 파라미터 조차 정의할 필요가 없게 만들어준다. 그리고 암시적으로 그 이름을 `it`으로 정의해 줄 것이다.
```kotlin
ints.filter { it > 0 } // this literal is of type '(it: Int) -> Boolean'
```
우리는 `qualified return` 문법을 사용하여 람다에서 명시적으로 값을 반환할 수 있다. 아니면, 마지막 표현식이 묵시적으로 반환된다. 그러므로, 다음의 두 코드 조각은 동일하다.
```kotlin
ints.filter {
    val shouldFilter = it > 0 
    shouldFilter
}

ints.filter {
    val shouldFilter = it > 0 
    return@filter shouldFilter
}
```
만약 어떤 함수가 다른 함수를 파라미터로 취하면, 람다 표현식이 아규먼트 목록의 괄호 밖으로 전달 될 수 있다. **callSuffix** 문법을 보자.

### 익명 함수
위에서 설명한 람다 표현식 중 한가지 빠트린 부분은 함수 타입을 반환하는 것에 대한 기술법이다. 대부분의 경우, 반환 타입은 자동으로 추론되기 때문에 이런 타입의 명시가 불필요하긴 하지만, 여러분이 그 타입에 대해 명시적으로 기술해야 할 경우, 여러분은 대체 문법을 사용할 수 있다. (익명 함수)
```kotlin
fun(x: Int, y: Int): Int = x + y
```
익명 함수는 그 이름이 생략되어 있다는 점을 제외하고는 일반적인 함수 정의와 아주 유사하다. 익명 함수의 바디는 표현식이거나(위 예처럼) 함수 블록이 될 수 있다.
```kotlin
fun(x: Int, y: Int): Int {
    return x + y
}
```
파라미터와 반환 타입은 파라미터 타입이 컨텍스트를 통해 추론될 수 있으면 생략 가능하다는 점을 제외하고는 일반적인 함수와 동일한 방식으로 기술 된다.
```kotlin
ints.filter(fun(item) = item > 0)
```
익명 함수의 반환타입 추론은 일반적인 함수와 같이 동작한다. 익명함수의 반환 타입은 표현식 바디를 갖을 경우 표현식을 통해 자동으로 추론되고, 블록 바디 { }를 갖는 경우에는 명시적으로 기술되어야 하며, 아니라면 `Unit` 을 반환하는 것으로 고려된다.

### 클로저
람다 표현식이나 익명 함수 (지역 함수나 오브젝트 표현식을 포함한)는 그것의 클로저에 접근할 수 있다. 여기서 클로저란 현재 표현식의 외부에 정의 된 변수를 말한다. Java 와 달리, 클로저에 캡쳐된 변수는 변경 가능하다.
```kotlin
var sum = 0
ints.filter { it > 0 }.forEach {
    sum += it
}
print(sum)
```
### 함수식과 리시버
Kotlin 은 함수식을 특정 리시버 오브젝트와 함께 호출하는 기능을 가지고 있다. 함수식 바디 안에서 여러분은 추가적인 지시자 없이 리시버 오브젝트의 메서드들을 호출할 수 있다. 이것은 함수 바디에서 리시버 오브젝트의 멤버에 접근하게 해주는 확장함수와 비슷하다. 이러한 사용 패턴 중 가장 중요한 예로는 **Type-safe Groovy-style builders** 가 있다.

그러한 함수식의 타입은 리시버와 함께 쓰인 함수 타입이다.
```kotlin
sum : Int.(other: Int) -> Int
```
이 함수식은 마치 리시버 오브젝트의 메서드 인것처럼 호출될 수 있다.
```kotlin
1.sum(2)
```
익명 함수 문법은 함수식의 리시버 타입을 직접적으로 명시할수 있도록 해준다. 이것은 리시버와 함께 함수타입의 변수를 정의 해 놓고 추후에 사용하려 할 때 유용하다.
```kotlin
val sum = fun Int.(other: Int): Int = this + other
```

람다 표현식은 리시버 타입이 컨텍스트로부터 추론될 수 있을 때 함수식으로 사용될 수 있다.
```kotlin
class HTML {
    fun body() { ... }
}

fun html(init: HTML.() -> Unit): HTML {
    val html = HTML()  // create the receiver object
    html.init()        // pass the receiver object to the lambda
    return html
}


html {       // lambda with receiver begins here
    body()   // calling a method on the receiver object
}
```