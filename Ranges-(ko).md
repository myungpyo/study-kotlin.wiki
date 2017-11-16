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
