## 익스텐션
[관련 작성 예제 보기]()

Kotlin 은 C# 이나 Gosu 와 유사하게 클래스를 상속하거나 데코레이터 같은 디자인 패턴의 사용 없이 클래스를 확장할 수 있는 기능을 제공한다. 이것은 익스텐션이라 불리는 특별한 정의를 통해 이루어진다. Kotlin 은 익스텐션 함수와 익스텐션 속성을 지원한다.

### 익스텐션 함수
익스텐션 함수를 정의하기 위해서, 우리는 그 함수명 앞에 **리시버 타입** 을 붙여줄 필요가 있다. (리시버란 확장 될 클래스를 의미한다)
다음은 `MutableList<Int>` 에 `swap` 기능을 추가하는 예제이다.
```kotlin
fun MutableList<Int>.swap(index1: Int, index2: Int) {
    val tmp = this[index1] // 'this' corresponds to the list
    this[index1] = this[index2]
    this[index2] = tmp
}
```
확장 함수에서 `this` 키워드는 확장된 타입(리시버)을 의미한다. 이제 우리는 어떠한 `MutableList<Int>` 에서든 새로 정의한 `swap` 함수를 호출할 수 있다.
```kotlin
val l = mutableListOf(1, 2, 3)
l.swap(0, 2) // 'this' inside 'swap()' will hold the value of 'l'
```
물론 이 함수는 어떠한 `MutableList<T>` 에도 적용 가능한 것이기 때문에 제네릭으로 만들 수 있다.
```kotlin
fun <T> MutableList<T>.swap(index1: Int, index2: Int) {
    val tmp = this[index1] // 'this' corresponds to the list
    this[index1] = this[index2]
    this[index2] = tmp
}
```
우리는 리시버 타입으로 사용하기 위해서 제네릭 타입 파라미터를 함수명 전에 정의했다. (Generic functions 참고)

### 익스텐션은 정적으로 연결된다.
익스텐션은 그들이 확장하는 클래스를 사실상 변경하는 것은 아니다. 익스텐션을 정의함으로써 새로운 멤버를 클래스에 추가하는 것은 아니며 그저 이러한 타입의 변수에 점을 찍어 호출할 수 있는 새로움 함수를 만드는 것 뿐이다.

우리는 확장 함수는 타입에 정적으로 매핑되고 호출된다는 점을 강조하고 싶다. 그것들은 리시버 타입에 의해서 가상적이지 않다. 다시말해 호출된 확장 함수는 함수가 호출 된 표현식의 타입에 의해 결정된다는 것이지 런타임에 평가된 표현식의 결과 타입에 의해서가 아님을 의미한다. 말이 어렵지만 아래 예를 보면 이해가 쉬울 것이다.
```kotlin
open class C

class D: C()

fun C.foo() = "c"

fun D.foo() = "d"

fun printFoo(c: C) {
    println(c.foo())
}

printFoo(D())
```
위 예제는 
