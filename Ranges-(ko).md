## 범위
범위표현은 `rangeTo` 함수로 이루어지며 **in** 과 **!in** 을 보조하기 위한 `..` 연산자를 사용한다. 범위는 어떤 비교 가능한 타입(comparable type)에 대해서도 정의가 되긴 하지만 최적화 구현이 된 내장 원시 타입들에 대해서는 정의되지 않는다. 다음은 범위를 사용하는 몇몇 예제들이다.
```kotlin
if (i in 1..10) { // equivalent of 1 <= i && i <= 10
    println(i)
}
```
내장 범위 타입들 (`IntRange`, `LongRange`, `CharRange`) 은 부가기능이 있다: 그것들은 순회될 수 있으며 컴파일러는 부가적인 오버헤드 없이 Java 에서 인덱스 기반의 for-loop 과 비슷하게 동작한다.
```kotlin
for (i in 1..4) print(i) // prints "1234"

for (i in 4..1) print(i) // prints nothing
```
만약 여러분이 숫자들은 역순으로 순회하고 싶다면 어떻게 하겠는가? 그것은 간단한데, 여러분은 표준라이브러리에 정의 된 `downTo()` 함수를 사용하면 된다.
```kotlin
for (i in 4 downTo 1) print(i) // prints "4321"
```
하나 작거나 큰 값이 아니라 임의의 크기로 건너뛰며 수들을 순회할 수 있을까? 물론이다. `step()` 함수가 여러분을 도울것이다.
```kotlin
for (i in 1..4 step 2) print(i) // prints "13"

for (i in 4 downTo 1 step 2) print(i) // prints "42"
```
마지막 항목을 포함하지 않는 범위를 만들기 위해서 여러분은 `until` 함수를 사용할 수 있다.
```kotlin
for (i in 1 until 10) { // i in [1, 10), 10 is excluded
     println(i)
}
```

### 어떻게 동작하는가
범위는 라이브러리의 공통 인터페이스를 구현한다: `ClosedRange<T>`.

`ClosedRange<T>` 는 수학적으로 폐쇠 구간을 나타내며, 비교 가능한 타입들을 위해 정의된다. 이는 두가지 종말점을 갖는데: `start` 와 `endInclusive` 가 그것이다. 이는 해당 범위에 속하는 값이다. 주 연산은 `contains` 이며 보통 **in/!in** 의 형태이다.

내장 타입 순회는 (`IntProgression`, `LongProgression`, `CharProgression`) 는 수학적 순회를 나타낸다. 순회는 `first` 엘리먼트와 `last` 엘리먼트 그리고 0이 아닌 `step` 으로 정의된다. 첫번째 엘리먼트가 `first` 이며, 후속하는 엘리먼트들은 직전 엘리먼트에 `step`을 더한 값이다. 순회 구간이 비어있지 않는 이상 `last` 엘리먼트까지 순회된다.

순회는 `Iterable<N>` 의 서브타입이며 `N`은 각각 `Int`, `Long` 또는 `Char` 를 나타낸다. 그러므로 이것들은 for-loops 나 `map`, `filter` 등의 함수에서 사용될 수 있다. `Progression` 으로 순회하는 것은 Java/Javascript 에서의 인덱스 기반 순회와 같다.
```kotlin
for (int i = first; i != last; i += step) {
  // ...
}
```

내장 타입들에서 `..` 연산자는 `ClosedRange<T>` 와 `*Progression` 을 모두 구현하는 오브젝트를 생성한다. 예를들어, `IntRange` 는 `ClosedRange<Int>` 와 `IntProgression` 을 구현한다. 그러므로 `IntProgression` 에 정의된 모든 연산을 `IntRange` 또한 사용할 수 있다. `downTo()` 와 `step()` 함수의 결과는 항상 `*Progression` 이다.

Progression 들은 그들의 컴패니언 오브젝트에 정의 된 `fromClosedRange` 함수로 생성된다.
```kotlin
IntProgression.fromClosedRange(start, end, step)
```
progression의 `last` 항목은 양의 `step`에서는 `end` 값보다 크지 않은 최대값을, 음의 `step`에서는 `end` 값보다 작지 않은 값을 찾기위해 계산된다. (`last - first) % step == 0`).

### 유틸리티 함수들
rangeTo()  
내장 타입들의 `rangeTo()` 연산자들은 단순히 `*Range` 클래스들의 생성자를 호출한다.
```kotlin
class Int {
    //...
    operator fun rangeTo(other: Long): LongRange = LongRange(this, other)
    //...
    operator fun rangeTo(other: Int): IntRange = IntRange(this, other)
    //...
}
```
부동소수점 수들(`Double`, `Float`)은 그들의 `rangeTo` 연산자를 정의하지 않으며 제네릭 `Comparable` 타입을 위해 제공되는 것이 대신 사용된다.
```kotlin
public operator fun <T: Comparable<T>> T.rangeTo(that: T): ClosedRange<T>
```
이 함수에서 반환된 범위는 순회를 위해 이용될 수 없다.

downTo()  
`downTo()` 확장 함수는 임의의 내장타입의 Pair 를 위해 정의되며, 다음에 두가지 예를 보이고 있다.
```kotlin
fun Long.downTo(other: Int): LongProgression {
    return LongProgression.fromClosedRange(this, other.toLong(), -1L)
}

fun Byte.downTo(other: Int): IntProgression {
    return IntProgression.fromClosedRange(this.toInt(), other, -1)
}
```

reversed()  
`reversed()` 확장 함수들은 각각의 `*Progression` 클래스들에서 정의되며, 이들 모두는 역방향 Progression 을 반환한다.
``kotlin
fun IntProgression.reversed(): IntProgression {
    return IntProgression.fromClosedRange(last, first, -step)
}
```

step()  
`step()` 확장 함수들은 *Progression` 클래스들에서 정의되며, 이들 모두는 함수 파라미터로 변경된 `step` 값을 갖는 progression 들을 반환한다. step 값은 항상 양의 값이어야 하므로 이 함수는 그 순회 방향을 절대 바꾸지 않는다.
```kotlin
fun IntProgression.step(step: Int): IntProgression {
    if (step <= 0) throw IllegalArgumentException("Step must be positive, was: $step")
    return IntProgression.fromClosedRange(first, last, if (this.step > 0) step else -step)
}

fun CharProgression.step(step: Int): CharProgression {
    if (step <= 0) throw IllegalArgumentException("Step must be positive, was: $step")
    return CharProgression.fromClosedRange(first, last, if (this.step > 0) step else -step)
}
```

반환된 progression 은 `last` 값이 invariant `(last - first) % step == 0` 을 보존하기 위해 원본 progression 의 `last` 값과 달라질 수 있음을 알아두자.
```kotlin
(1..12 step 2).last == 11  // progression with values [1, 3, 5, 7, 9, 11]
(1..12 step 3).last == 10  // progression with values [1, 4, 7, 10]
(1..12 step 4).last == 9   // progression with values [1, 5, 9]
```