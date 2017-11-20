## 타입 별칭

타입 별칭은 기존에 존재하는 타입에 대체 이름을 제공한다. 만약 타입 이름이 너무 길면 좀 더 짧은 또 다른 이름을 주고 그 이름을 대신 사용할 수 있다.

이것은 긴 제네릭 타입들을 줄이는데 유용하다. 예를들어, 컬렉션 타입을 줄이는 것에 사용될 수 있다.
```kotlin
typealias NodeSet = Set<Network.Node>

typealias FileTable<K> = MutableMap<K, MutableList<File>>
```
여러분은 함수타입을 위한 다른 이름의 별칭도 제공할 수 있다.
```kotlin
typealias MyHandler = (Int, String, Any) -> Unit

typealias Predicate<T> = (T) -> Boolean
```
여러분은 내부 혹은 중첩 클래스들을 위한 새로운 이름도 가질 수 있다.
```kotlin
class A {
    inner class Inner
}
class B {
    inner class Inner
}

typealias AInner = A.Inner
typealias BInner = B.Inner
```

타입 별칭은 새로운 타입을 만들어내지 않는다. 그것들은 상응하는 타입과 동일하다. 여러분이 `typealias Predicate<T>` 를 추가하고 `Predicate<Int>` 를 코드에서 사용할 때마다, Kotlin 컴파일러는 항상 그것을 `(Int) -> Boolean` 으로 확장한다. 그러므로 여러분은 언제든 일반적인 함수 타입이 요구되거나 그 반대의 경우에 여러분 타입의 변수를 전달 할 수 있다.
```kotlin
typealias Predicate<T> = (T) -> Boolean

fun foo(p: Predicate<Int>) = p(42)

fun main(args: Array<String>) {
    val f: (Int) -> Boolean = { it > 0 }
    println(foo(f)) // prints "true"

    val p: Predicate<Int> = { it > 0 }
    println(listOf(1, -2).filter(p)) // prints "[1]"
}
```