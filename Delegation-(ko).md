### 위임
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/Delegation.kt)

### 클래스 위임
위임 패턴은 상속의 좋은 대안으로 증명되어 왔고, Kotlin 은 불필요한 코드 없이 네이티브에서 지원한다. 
아래 코드에서와 같이 `Derived` 클래스는 `Base` 인터페이스로부터 상속하고, 전달 된 오브젝트(Base type) 의 모든 public 메서드를 위임받을 수 있다.
```kotlin
interface Base {
    fun print()
}

class BaseImpl(val x: Int) : Base {
    override fun print() { print(x) }
}

class Derived(b: Base) : Base by b

fun main(args: Array<String>) {
    val b = BaseImpl(10)
    Derived(b).print() // prints 10
}
```

`Derived` 클래스의 슈퍼타입 목록에서 `by` 문은 b 가 Derived 오브젝트에 내부적으로 저장 될 것이고, 컴파일러가 Base 타입에서 필요한 모든 메서드를 Drived 클래스에 생성 후 실제 오브젝트인 b 로 전달할 것임을 의미한다.

override 가 여러분이 생각한대로 동작한다는 점에 집중해보자. 컴파일러는 위임 오브젝트에 있는 메서드 말고 여러분의 `override` 구현을 사용할 것이다. 만약 여러분이 `override fun print() { print("abc") }` 를 `Derived` 오브젝트에 더하면, 프로그램은 "10" 대신 "abc" 를 출력할 것이다.