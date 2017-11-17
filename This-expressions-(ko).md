## This 표현
현재 receiver 를 나타내기 위해서 우리는 `this` 표현을 사용한다.
- 어떤 클래스의 멤버에서 `this` 는 해당 클래스의 현재 오브젝트를 가리킨다.
- 확장 함수나 receiver 를 갖는 함수식에서 `this`는 dot 왼쪽에 전달 된 receiver 파라미터를 나타낸다.

만약 `this` 가 qualifier 를 가지고 있지 않으면 그것은 가장 가까운 범위의 함수 블록을 가리킨다. 다른 범위의 `this` 를 사용하기 위해서 label qulifier 가 사용된다.

### Qualified this
외부 범위에서 `this` 에 접근하기 위해서 (클래스, 확장함수, 혹은 receiver 를 갖는 명명된(labeled) 함수식) 우리는 `this@label` 를 사용하며 `@label` 은 `this` 가 나타내는 범위의 label 이다.
```kotlin
class A { // implicit label @A
    inner class B { // implicit label @B
        fun Int.foo() { // implicit label @foo
            val a = this@A // A's this
            val b = this@B // B's this

            val c = this // foo()'s receiver, an Int
            val c1 = this@foo // foo()'s receiver, an Int

            val funLit = lambda@ fun String.() {
                val d = this // funLit's receiver
            }


            val funLit2 = { s: String ->
                // foo()'s receiver, since enclosing lambda expression
                // doesn't have any receiver
                val d1 = this
            }
        }
    }
}
```