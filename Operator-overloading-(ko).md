## 연산자 오버로딩
Kotlin 은 우리의 타입들에 미리 정의 된 연산자들의 구현을 제공할 수 있도록 허용해 준다. 이 연산자들은 지정 된 심볼 표현(`+` 나 `*` 같은)을 가지고 있고, 지정 된 precedence 가 있다. 연산자를 구현하기 위해서 우리는 타입에 따라 지정 된 이름의 멤버 함수나 확장 함수를 제공해야 한다. 좌측 항의 단일항 연산을 위한 것은 unary 연산들이다. 연산자들을 오버로드한 함수들은 `operator` 로 표시되어야 한다.

다음에서 우리는 서로 다른 연산자들의 연산자 오버로딩 규칙들에 대해 다룰 것이다.

### Unary operations
단항 전치 연산자들

| Expression | Translated to |
| ---------- | ------------- |
| +a         | a.unaryPlus() |
| -a         | a.unaryMinus()|
| !a         | a.not()       |

이 테이블은 컴파일러가 컴파일을 수행할 때 (예를 들어 `+a`) 다음의 단계를 수행함을 의미한다.
- `a` 의 타입을 판별하고 `T` 로 둔다.
- `operator` 로 정의 되고 receiver T 로 아무 파라미터도 받지 않는 `unaryPlus()` 함수를 찾는다. (멤버 함수 혹은 확장 함수 중에서)
- 만약 해당 함수를 찾지 못하거나 모호하면, 컴파일 에러를 발생시킨다.
- 만약 해당 함수가 존재하고 그 반환 타입이 `R` 이면, 이 표현식 `+a` 는 `R` 타입이다.

이런 연산들을 포함해서 모든 연산들은 기본 타입들에도 최적화 되어 있으며 부가적인 함수호출로 인한 오버헤드를 발생시키지 않는다.

예로써 다음 코드는 여러분이 어떻게 단항 minus 연산자를 오버로드 할 수 있는지 보여준다.
```kotlin
data class Point(val x: Int, val y: Int)

operator fun Point.unaryMinus() = Point(-x, -y)

val point = Point(10, 20)
println(-point)  // prints "(-10, -20)"
```

### 증가와 감소

| Expression | Translated to       |
| ---------- | ------------------- |
| a++        | a.inc() + see below |
| a--        | a.dec() + see below |

`inc()` 와 `dec()` 함수들은 반드시 `++` 혹은 `--` 연산이 사용 된 변수에 할당 될 값을 반환해야 한다. 이들은 `inc` 나 `dec` 가 호출된 오브젝트를 변경할 수 없다.

컴파일러는 후치 연산 형태 (`a++`) 의 판별을 위해 다음의 단계들을 따른다.
- `a`의 타입을 판변 후 `T` 로 둔다.
- receiver 타입 `T` 에 적합한 `operator` 제한자를 가지고 파라미터 없는 `inc()` 함수를 찾는다.
- 함수의 반환 타입이 `T` 의 서브 타입인지 확인.

이 표현식 계산에 의해 이루어지는 일은:
- `a`의 초기값을 임시 공간 `a0` 에 저장
- `a.inc()` 의 결과를 `a` 에 할당
- 표현식의 결과로 `a0`를 반환

`a--` 를 위한 단계도 완전히 이와 유사하다.

전치 연산 형태인 `++a` 와 `--a` 도 동일하게 동작하며, 이때 이루어지는 일은:
- `a.inc()` 를 `a`에 할당한다.
- 표현식의 결과인 `a`의 새값을 반환한다.

### Binary operations
산술 연산자들

| Expression | Translated to                   |
| ---------- | ------------------------------- |
| a + b      | a.plus(b)                       |
| a - b      | a.minus(b)                      |
| a * b      | a.times(b)                      |
| a / b      | a.div(b)                        |
| a % b      | a.rem(b), a.mod(b) (deprecated) |
| a..b       | a.rangeTo(b)                    |

이 테이블의 연산들에 대해서 컴파일러는 단순히 Expression 을 Translated to 컬럼의 표현식으로 바꾼다.

Kotlin 1.1 부터 `rem` 연산자가 지원되는 것을 알아두자. Kotlin 1.0 에서 사용되는 `mod` 연산자는 Kotlin 1.1 에서 Deprecated 되었다.

### 예제
아래는 예로 든 Counter 클래스는 주어진 값으로 시작하고 오버로드 된 `+` 연산자를 사용하여 증가될 수 있다.
```kotlin
data class Counter(val dayIndex: Int) {
    operator fun plus(increment: Int): Counter {
        return Counter(dayIndex + increment)
    }
}
```

### 'In' 연산자

| Expression | Translated to  |
| ---------- | -------------- |
| a in b     | b.contains(a)  |
| a !in b    | !b.contains(a) |

`in` 과 `!in` 에서 그 수행 절차는 동일하지만, 아규먼트의 순서는 역순이 된다.

### 인덱스 접근 연산자

| Expression           | Translated to           |
| -------------------- | ----------------------- |
| a[i]                 | a.get(i)                |
| a[i, j]              | a.get(i, j)             |
| a[i_1, ..., i_n]     | a.get(i_1, ..., i_n)    |
| a[i] = b             | a.set(i, b)             |
| a[i, j] = b          | a.set(i, j, b)          |
| a[i_1, ..., i_n] = b | a.set(i_1, ..., i_n, b) |

대괄호들은 적절한 개수의 아규먼트들과 `get` 과 `set` 호출로 변환된다.

### Invoke operator

| Expression          | Translated to           |
| ------------------- | ----------------------- |
| a()                 | a.invoke()              |
| a(i)                | a.invoke(i)             |
| a(i, j)             | a.invoke(i, j)          |
| a(i_1, ..., i_n)    | a.invoke(i_1, ..., i_n) |

괄호들은 적절한 개수의 아규먼트들과 `invoke` 의 호출로 변환된다.

### Argumented assignments

| Expression          | Translated to                               |
| ------------------- | ------------------------------------------- |
| a += b              | a.plusAssign(b)                             |
| a -= b              | a.minusAssign(b)                            |
| a *= b              | a.timesAssign(b)                            |
| a /= b              | a.divAssign(b)                              |
| a %= b              | a.remAssign(b), a.modAssign(b) (deprecated) |

할당 연산들은 (`a += b` 같은) 컴파일러는 다음과 같은 단계를 수행한다.
- 만약 우측 컬럼의 함수가 이용 가능하면
  - 만약 그에 상응하는 binary function (`plus()` 가 `plusAssign()` 의 BF 에 해당) 역시 이동 가능하면, 에러 발생 (모호성)
  - 반환 타입이 `Unit` 임을 확인하고 아닐 경우 에러 발생
  - `a.plusAssign(b)` 코드 생성
- 우측 컬럼의 함수가 이용 불가능하면, `a = a + b` 코드 생성 (이것은 타입 체크를 포함한다. `a + b` 의 타입은 반드시 `a` 의 서브타입이어야 함.

(Kotlin 에서 할당은 표현식이 아니다.)

### 동등 연산자와 비동등 연산자

| Expression          | Translated to                   |
| ------------------- | ------------------------------- |
| a == b              | a?.equals(b) ?: (b === null)    |
| a != b              | !(a?.equals(b) ?: (b === null)) |

`===` 과 `!==` (동일 레퍼런스 체크) 는 오버로드 할 수 없고, 단지 그 확인을 위해 사용된다.

`==` 연산은 특별하다. 이것은 `null` 을 고려한 복잡한 표현식으로 변환된다. `null == null` 은 항상 true 이며, null 이 아닌 `x`에 대해서 `x == null` 은 항상 false 이고 `x.equals()` 를 호출할 수 없다.

### 비교 연산자들

| Expression   | Translated to         |
| ------------ | --------------------- |
| a > b        | a.compareTo(b) > 0    |
| a < b        | a.compareTo(b) < 0    |
| a >= b       | a.compareTo(b) >= 0   |
| a <= b       | a.compareTo(b) <= 0   |

모든 비교문은 `Int` 를 반환하는 `compareTo` 로 변환된다.

### 속성 위임 연산자들
`provideDelegate`, `getValue` 그리고 `setValue` 연산자 함수들은 Delegated properties 를 참고하자.

### 명명된 함수의 Infix 호출
우리는 **infix function calls** 을 통해서 사용자 정의 infix 연산을 시험해 볼 수 있다.