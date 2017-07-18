## 중첩 클래스
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/NestedClasses.kt)

클래스는 다른 클래스에 중첩될 수 있다.
```kotlin
class Outer {
    private val bar: Int = 1
    class Nested {
        fun foo() = 2
    }
}

val demo = Outer.Nested().foo() // == 2
```

### 내부 클래스
내부 클래스는 외부 클래스의 멤버에 접근하기 위해서 `inner` 로 표기될 수 있다. 내부 클래스는 외부 클래스 오브젝트에 대한 레퍼런스를 갖는다.
```kotlin
class Outer {
    private val bar: Int = 1
    inner class Inner {
        fun foo() = bar
    }
}

val demo = Outer().Inner().foo() // == 1
```
(내부 클래스에서 this의 모호성 해결을 위해 Qualified `this` expressions 챕터를 참고하자)

### 익명 내부 클래스
익명 내부 클래스 인스턴스들은 `object expression`을 통해 생성된다.
```kotlin
window.addMouseListener(object: MouseAdapter() {
    override fun mouseClicked(e: MouseEvent) {
        // ...
    }
                                                                                                            
    override fun mouseEntered(e: MouseEvent) {
        // ...
    }
})
```
만약 오브젝트가 Java Functional Interface (추상메서드를 하나만 갖는 인터페이스) 라면, 인터페이스 타입을 명시하고 그 뒤에 Lambda 표기법으로 표기할 수 있다.
```kotlin
val listener = ActionListener { println("clicked") }
```
