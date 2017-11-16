## 인라인 함수
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/InlineFunctions.kt)

고차 함수의 사용은 어느정도 런타임 성능문제를 내재하고 있다. 각각의 함수는 오브젝트이며, 그것들은 함수 바디에서 접근하는 변수들을 위해 클로저를 캡쳐한다. 메모리 할당 (함수 오브젝트와 클래스 모두) 과 가상 호출은 런타임 오버헤드를 초래한다.

하지만 많은 경우 이러한 종류의 오버헤드는 람다 표현식을 인라인화 함으로써 해결되는 것으로 보인다. 아래 함수가 그에 대한 좋은 예이다. `lock()` 함수는 호출 지점에 쉽게 인라인화 될 수 있다. 다음의 경우를 보자.
```kotlin
lock(l) { foo() }
```
파라미터를 위한 함수 오브젝트 생성과 호출 대신에 컴파일러는 다음의 코드를 산출할 수 있다.
```kotlin
l.lock()
try {
    foo()
}
finally {
    l.unlock()
}
```
우리가 최초에 하려고 했던게 이것 아닌가?
컴파일러가 이렇게 동작하도록 만들기 위해서, 우리는 `lock()` 함수를 `inline` 지시자와 함께 정의할 필요가 있다.
```kotlin
inline fun lock<T>(lock: Lock, body: () -> T): T {
    // ...
}
```
이러한 `inline` 지시자는 함수 그 자체와 함수에 전달 된 람다에도 영향을 미친다. 이것들은 모두 호출 지점에 인라인화 된다.

인라인화는 생성되는 코드를 증가시킬 수 있지만 우리가 적절하게 사용하면(거대한 함수는 인라인화 하지 말자) 이것은 성능 면에서 득이 될 것이며, 특히 반복문 안의 "megamorphic" 호출 지점에서는 더욱 이득이 된다.

### 비-인라인
인라인 함수로 전달 된 람다 중 일부만 인라인화 하고 싶은 경우, 여러분은 특정 파라미터에 `noninline` 지시자를 붙일 수 있다.
```kotlin
inline fun foo(inlined: () -> Unit, noinline notInlined: () -> Unit) {
    // ...
}
```
인라인화 가능한 람다들은 인라인 함수 안에서만 호출되거나 인라인화 가능한 아규먼트로 전달 될 수 있다. 하지만 `noinline` 람다들은 우리가 원하는대로 조작할 수 있다. 필드에 저장한다던가, 다른 곳으로 전달한다던가 등등

인라인 함수에 인라인 가능한 함수 파라미터가 없고 reified 타입 파라미터가 없으면, 컴파일러는 그 인라인 함수가 이점이 없다는 경
고를 발생한다(인라인이 필요하다고 확신하면 이 경고를 무시해도 된다).

### 비-로컬 반환
코틀린에서는 이름을 가진 함수나 임의 함수에서 나가려면 한정하지 않은 일반 return 만 사용할 수 있다. 이는 람다에서 나가려면
라벨을 사용해야 한다는 것을 의미한다. 람다 안에서는 단순 return 은 허용하지 않는데 그 이유는 람다는 둘러싼 함수를 리턴할 수
없기 때문이다.

```kotlin
fun foo() {
    ordinaryFunction {
        return // ERROR: can not make `foo` return here
    }
}
```
만약 람다를 전달한 함수가 인라인되면 리턴도 같이 인라인된다. 그래서 다음을 허용한다.
```kotlin
fun foo() {
    inlineFunction {
        return // OK: the lambda is inlined
    }
}
```

이 리턴(람다에 위치하지만 둘러싼 함수를 나가는)을 비-로컬 리턴이라 부른다. 이런 종류의 리턴을 인라인 함수가 둘러싼 루프에서 사용하곤 한다.
```kotlin
fun hasZeros(ints: List<Int>): Boolean {
    ints.forEach {
        if (it == 0) return true // returns from hasZeros
    }
    return false
}
```
일부 인라인 함수는 파라미터로 전달받은 람다를 호출할 때 함수 몸체에서 직접 호출하지 않고 다른 실행 컨텍스트를 통해(예, 로컬 객
체나 중첩 함수) 호출해야 할 때가 있다. 이 경우 람다 안에서 비-로컬 흐름을 제어할 수 없다. 이를 지정하려면 람다 파라미터에
crossinline 제한자를 붙이면 된다.
```kotlin
inline fun f(crossinline body: () -> Unit) {
    val f = object: Runnable {
        override fun run() = body()
    }
    // ...
}
```
인라인된 람다에서 break와 continue는 아직 사용할 수 없는데, 앞으로 지원할 계획이다

### Reified 타입 파라미터
때때로 파라미터로 전달한 타입에 접근해야 할 때가 있다.
```kotlin
fun <T> TreeNode.findParentOfType(clazz: Class<T>): T? {
    var p = parent
    while (p != null && !clazz.isInstance(p)) {
        p = p.parent
    }
    @Suppress("UNCHECKED_CAST")
    return p as T?
}
```
여기서 우리는 트리를 탐색하면서 어떤 노드가 특정 타입을 가졌는지 리플렉션을 이용해 알아내고자 한다. 모두 괜찮긴한데, 호출 지점에서 그리 아름다워 보이진 않는다.
```kotlin
treeNode.findParentOfType(MyTreeNode::class.java)
```
사실 우리가 원하는 것은 이 함수에 타입을 전달하는 것이다. 아래처럼
```kotlin
treeNode.findParentOfType<MyTreeNode>()
```
이렇게 하기 위해서, 인라인 함수는  **reified type** 파라미터를 지원한다. 이를 이용하여 우린 아래와 같은 방식으로 코딩할 수 있다.
```kotlin
inline fun <reified T> TreeNode.findParentOfType(): T? {
    var p = parent
    while (p != null && p !is T) {
        p = p.parent
    }
    return p as T?
}
```
위 예제에서 타입 파라미터에 `reified` 지시자를 할당했고, 이제 함수 안에서 마치 일반 클래스 인 것처럼 접근 가능하다. 함수가 인라인화 되었기 때문에 리플렉션은 필요 없으며, `!is` 나 `as` 같은 일반적인 연산자들도 동작한다. 또한, 우리는 위에 언급한 것 처럼 호출 할 수있다.
`myTree.findParentOfType<MyTreeNodeType>()`

상당 부분에서 리플렉션이 필요 없게 되었다해도, 우리는 여전히 reified 타입 파라미터와 함께 리플렉션을 사용할 수 있다.
```kotlin
inline fun <reified T> membersOf() = T::class.members

fun main(s: Array<String>) {
    println(membersOf<StringBuilder>().joinToString("\n"))
}
```
inline 으로 표시되지 않은 일반적인 함수들은 reified 파리미터들을 가질 수 없다. 실행 시간 표현이 아닌 타입(비-reified 파라미터 혹은 `Nothing` 같은 가상 타입)들은 reified 타입 파라미터의 아규먼트로 사용될 수 없다.

더 깊은 수준의 내용은 스펙 문서를 참고하자.

### 인라인 속성 (Kotlin 1.1 부터 지원)
`inline` 지시자는 Backing field 를 갖지 않는 속성의 접근자에 사용될 수 있다. 각각의 속성 접근자에 따로 지정 가능하다.
```kotlin
val foo: Foo
    inline get() = Foo()

var bar: Bar
    get() = ...
    inline set(v) { ... }
```
물론, 속성의 접근자 전체에 적용되도록 속성 자체에 적용하는 것도 가능하다.
```kotlin
inline var bar: Bar
    get() = ...
    set(v) { ... }
```
호출 지점에서 접근자 함수들은 일반 함수에서와 동일하게 인라인화 된다.