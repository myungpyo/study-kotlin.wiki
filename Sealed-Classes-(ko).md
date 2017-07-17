## Sealed classes
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/SealedClasses.kt)

Sealed classes 는 클래스 상속구조의 제한을 나타내기 위한 클래스이다. 어떤 값이 제한된 범위의 타입만을 가질 수 있을 때 Sealed class 를 사용한다. 어떤 의미에서는 열거형 클래스의 확장판이라고 볼 수도 있다: 열거형 타입의 값의 세트는 그 타입에 의해 역시 제한되므로. 하지만 각 열거형 상수는 하나의 인스턴스로만 존재하는 반면, Sealed class 는 각각 상태를 갖는 다중 인스턴스의 생성이 가능하다.

Sealed class 를 정의하기 위해서 `sealed` 제한자를 클래스 이름 앞에 써야한다. Sealed class 는 서브클래스를 가질 수 있지만 모든 서브클래스는 Sealed class 가 정의 된 곳과 동일한 파일에 정의되어야 한다. (Kotlin 1.1 이전에는 더 엄격한 규칙이 적용 되었었는데, 클래스들은 Sealed class 정의 내부에 중첩되어 정의 되어야 했었다.)
```kotlin
sealed class Expr
data class Const(val number: Double) : Expr()
data class Sum(val e1: Expr, val e2: Expr) : Expr()
object NotANumber : Expr()
```
(위 예제에서 Kotlin 1.1 의 새로운 기능을 사용하였다. : 데이터 클래스가 Sealed class 를 포함한 다른 클래스를 상속할 수 있음)

간접적으로 Sealed class 를 상속하는 클래스들은 (한다리 건너 클래스들) 어느곳에든 위치할 수 있다. 즉, 같은 꼭 같은 파일에 정의되어야 할 필요는 없다.

Sealed class 를 사용해서 얻을 수 있는 장점 중 하나는 **when 표현**에서 사용할 때이다. when 표현에서 모든 발생 가능한 케이스들이 커버 되었는지 확인 가능하다면, 여러분은 else 절을 쓰지 않아도 된다.
```kotlin
fun eval(expr: Expr): Double = when(expr) {
    is Const -> expr.number
    is Sum -> eval(expr.e1) + eval(expr.e2)
    NotANumber -> Double.NaN
    // the `else` clause is not required because we've covered all the cases
}
```