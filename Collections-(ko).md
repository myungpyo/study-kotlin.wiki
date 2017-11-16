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
Kotlin 


