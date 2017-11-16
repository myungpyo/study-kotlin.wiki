## Destructuring Declarations
가끔 어떤 오브젝트를 다수의 변수화 하는 것이 더 편리한 경우가 있다. 예를 들면:
```kotlin
val (name, age) = person
```

이 문법은 **destructuring declaration** 이라고 불린다. destructuring declaration 은 한번에 다수의 변수를 생성한다. 우리는 위에서 두개의 새로운 변수 `name` 과 `age`를 정의 했고, 그것들을 각각 독립적으로 사용했다.
```kotlin
println(name)
println(age)
```

destructuring declaration 은 다음과 같은 코드로 컴파일 된다.
```kotlin
val name = person.component1()
val age = person.component2()
```
`component1()` 과 `component2()` 함수들은 Kotlin 에서 널리 사용되는 기본 규약의 한 예이다. (for loop 에서 `+` 와 `*` 같은 연산자를 참고하자.) 
destructuring declaration 의 우측에는 그에 상응하는 component 함수가 호출 가능하다면 무엇이든 올 수 있다. 그리고 물론, `component3()`, `component4()` 및 그 이상의 추가 함수를 정의 가능하다.

`componentN()` 함수들은 `operator` 로 표시되어야 destructuring declaration 으로써 사용 가능함을 기억하자.

Destructuring declaration 은 for-loops 에서도 사용 가능하며, 여러분이 아래와 같이 사용하면,
```kotlin
for ((a, b) in collection) { ... }
```
변수 `a` 와 `b` 는 collection 의 각 항목에서 정의 된 `component1()` 과 `component2()` 로부터 반환 된 값을 갖게된다.

### 예제 : 함수에서 두개의 값 반환하기
우리가 어떤 함수에서 두개의 값을 반환해야 한다고 해보자. 예를들면, 결과 객체와 특정 상태 값 정도 일 것이다. Kotlin 에서 이렇게 하는 간결한 방법은 `data class` 를 정의하고 그 인스턴스를 반환하는 것이다.
```kotlin
data class Result(val result: Int, val status: Status)
fun function(...): Result {
    // computations
    
    return Result(result, status)
}

// Now, to use this function:
val (result, status) = function(...)
```
데이터 클래스는 `componentN()` 함수들을 자동으로 정의해주기 때문에 destructuring declarations 가 동작한다.  
NOTE : 우리는 표준 클래스인 `Pair` 를 사용하여 `function()` 이 `Pair<Int, Status>` 를 반환하게 할 수 있지만, 대게는 반환 데이터의 각 속성이 적절하게 네이밍 되어 있는 편이 더 낫다.

### 예제 : Destructuring Declarations 과 맵
아마도 맵을 순회하는 최상의 방법은 다음과 같을 것이다.
```kotlin
for ((key, value) in map) {
   // do something with the key and the value
}
```
이것이 동작하게 하기 위해서 우리는,
- `iterator()` 함수를 제공함으로써 값의 나열로 나타낼 수 있어야 한다.
- `component1()`, `component2()` 함수를 제공함으로써 각 항목을 pair 로 나타낼 수 있어야 한다.
그리고 사실, 표준 라이브러리가 그러한 확장을 제공한다.
```kotlin
operator fun <K, V> Map<K, V>.iterator(): Iterator<Map.Entry<K, V>> = entrySet().iterator()
operator fun <K, V> Map.Entry<K, V>.component1() = getKey()
operator fun <K, V> Map.Entry<K, V>.component2() = getValue()
```
그러므로 여러분은 맵을 포함한 데이터 클래스의 컬렉션 등을 for-loops 에서 destructuring declarations 으로 자유롭게 사용할 수 있다.

### 사용하지 않는 변수를 위한 Underscore (Kotlin 1.1 부터)
만약 여러분이 destructuring declarations 의 변수가 필요하지 않다면, 여러분은 그 이름 대신에 underscore 로 표시할 수 있다.
```kotlin
val (_, status) = getResult()
```
`componentN()` 오퍼레이터 함수는 이렇게 표시된 항목에 대해서는 호출되지 않을 것이다.

### Destructuring in Lambdas (Kotlin 1.1 부터)
여러분은 Lambda 파라미터에도 destructuring declarations 를 사용할 수 있다. 만약 어떤 Lambda 가 `Pair` 타입 혹은 `Map.Entry` 같은 적절한 `componentN()` 함수를 갖는 타입을 파라미터로 갖는다면, 여러분은 그것들은 괄호 안에 나타냄으로써 구조화된 하나의 오브젝트를 대신해 여러 변수로 나타낼 수 있다.
```kotlin
map.mapValues { entry -> "${entry.value}!" }
map.mapValues { (key, value) -> "$value!" }
```
두개의 파라미터를 단순히 정의하는 것과 Pair 를 destructuring 하는 것에는 차이가 있음을 알아두자:
```kotlin
{ a -> ... } // one parameter
{ a, b -> ... } // two parameters
{ (a, b) -> ... } // a destructured pair
{ (a, b), c -> ... } // a destructured pair and another parameter
```
만약 destructured 된 파라미터의 컴포넌트가 사용되지 않을 경우, 어렵게 그 이름을 생객해낼 필요 없이 언더바로 바꿀 수 있다.
```kotlin
map.mapValues { (_, value) -> "$value!" }
```
여러분은 전체 destructured 된 파라미터 타입을 명시하거나 특정 파라미터를 위해 별개로 명시할 수도 있다.
```kotlin
map.mapValues { (_, value): Map.Entry<Int, String> -> "$value!" }

map.mapValues { (_, value: String) -> "$value!" }
```