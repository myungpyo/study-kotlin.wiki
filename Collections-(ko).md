## Collections: List, Set, Map

다른 언어들과는 다르게, Kotlin은 변경 가능한 컬렉션과 변경 불가능한 컬렉션을 구분한다. (리스트, 셋, 맵 등에 대해서) 
컬렉션이 수정될 수 있을 때 정확하게 이를 컨트롤 하는 것은 버그를 줄이기 위해 유용하며 훌륭한 API 설계를 위해서도 중요하다.

이를 이해하기 위한 첫단계는 변경 가능한 컬렉션의 읽기 전용 뷰와 실제로 변경 불가능한 컬렉션의 차이를 이해하는 것이다. 두가지 모두 생성하기 쉽지만 타입 시스템은 그 차이를 표현하지 못한다. 그러므로 이에 대한 정보가 꼭 필요하다면 계속 추적하는 것은 여러분들의 몫이다.

Kotlin 의 `List<out T>` 타입은 `size`, `get` 등의 읽기 전용 연산을 제공하는 인터페이스이다. Java 에서와 같이, 이것은 `Collection<T>` 을 상속하며 추가적으로 `Iterable<T>` 를 상속한다. 리스트를 변경하는 메서드들은 `MutableList<T>` 인터페이스에 의해 추가된다. 이러한 패턴은 `Set<out T>/MutableSet<T>` 와 `Map<K, out V>/MutableMap<K,V>` 에서도 마찬가지다.

우리는 아래에서 리스트나 셋타입의 기본적인 사용례를 볼 수 있다.
```kotlin
val numbers: MutableList<Int> = mutableListOf(1, 2, 3)
val readOnlyView: List<Int> = numbers
println(numbers)        // prints "[1, 2, 3]"
numbers.add(4)
println(readOnlyView)   // prints "[1, 2, 3, 4]"
readOnlyView.clear()    // -> does not compile

val strings = hashSetOf("a", "b", "c", "c")
assert(strings.size == 3)
```
Kotlin 리스트나 셋을 생성하기 위한 전용 문법은 없다. 표준 라이브러리의 `listOf()`, `mutableListOf()`, `setOf()`, `mutableSetOf()` 같은 메서드를 사용하자. **성능이 큰 문제가 되지 않는 코드**에서는 관용적으로 쓰일 수 있는 메서드는 : `mapOf(a to b, c to d)` 이다.  

`readOnlyView` 변수는 동일한 리스트를 가리키며 원본리스트가 변경됨에 따라 변경된다. 만약 어떤 리스트에 단일한 레퍼런스들이 읽기 전용들이라면, 우리는 이 컬렉션이 완전히 변경 불가능한 컬렉션이라고 생각할 수 있다. 그러한 컬렉션을 생성하는 간단한 방법은 다음과 같다.
```kotlin
val items = listOf(1, 2, 3)
```

현재까지는 `listOf` 메서드는 array list 를 이용하여 구현되어 있긴 하지만, 차후에 더 메모리 효율적이고 완전히 변경 불가능하다고 인지되는 컬렉션 타입이 반환될 수 있다.  
읽기 전용 타입들은 공변임을 기억하다. 다시말해, 여러분은 `List<Rectangle>` 을 취해서 Rectangle 이 Shape 를 상속했다고 가정하면 `List<Shape>` 에 할당할 수 있다. 이것은 변경 가능한 컬렉션 타입에는 허용되지 않는다. 왜냐하면 이것은 런타임 오류를 유발할 수 있기 때문이다.  
때때로 여러분은 호출자에게 변경되지 않는 것이 보장 된 특정 시점의 컬렉션 스냅샷을 반환하고 싶을 수 있다.
```kotlin
class Controller {
    private val _items = mutableListOf<String>()
    val items: List<String> get() = _items.toList()
}
```
`toList()` 확장메서드는 단순히 리스트 항목들을 복제하므로 반환된 리스트는 변경되지 않음이 보장된다.

리스트와 셋에는 친숙해지면 유용할 다양한 확장 메서드들이 있다.
```kotlin
val items = listOf(1, 2, 3, 4)
items.first() == 1
items.last() == 4
items.filter { it % 2 == 0 }   // returns [2, 4]

val rwList = mutableListOf(1, 2, 3)
rwList.requireNoNulls()        // returns [1, 2, 3]
if (rwList.none { it > 6 }) println("No items above 6")  // prints "No items above 6"
val item = rwList.firstOrNull()
```
여러분이 예상하는 sort, zip, fold, reduce 등의 유틸리티들 또한 있다.

맵도 같은 패턴을 따른다. 맵도 손쉽게 인스턴스화할 수 있고 다음과 같이 접근할 수 있다.
```kotlin
val readWriteMap = hashMapOf("foo" to 1, "bar" to 2)
println(readWriteMap["foo"])  // prints "1"
val snapshot: Map<String, Int> = HashMap(readWriteMap)
```