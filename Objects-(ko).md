## Object Expressions and Declarations

때때로 우린 어떤 클래스에서 조금 변형된 오브젝트가 필요한데 명시적으로 새로운 서브클래스를 생성하고 싶진 않을 때가 있다. Java 에서는 이런 케이스를 익명 내부 클래스로 다룬다. Kotlin 이런류의 컨셉을 **object expressions** 와 **object declarations** 로 일반화 하였다.

### Object expressions
어떤 타입 (혹은 타입들) 로부터 상속된 익명 클래스의 오브젝트를 만들기 위해 다음과 같이 작성한다.
```kotlin
window.addMouseListener(object : MouseAdapter() {
    override fun mouseClicked(e: MouseEvent) {
        // ...
    }

    override fun mouseEntered(e: MouseEvent) {
        // ...
    }
})
```
만약 상위 클래스가 생성자를 가지고 있으면 적절한 생성자 파라미터가 전달되어야 한다. 다양한 슈퍼 타입이 사용된다면 : (colon) 뒤에 , (comma) 로 구분하여 명시되어야 한다.
```kotlin
open class A(x: Int) {
    public open val y: Int = x
}

interface B {...}

val ab: A = object : A(1), B {
    override val y = 15
}
```
언제든 슈퍼 타입까진 필요 없고 그저 오브젝트가 필요한 경우에는 다음과 같이 쓸 수 있다.
```kotlin
fun foo() {
    val adHoc = object {
        var x: Int = 0
        var y: Int = 0
    }
    print(adHoc.x + adHoc.y)
}
```
