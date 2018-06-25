## Returns and Jumps
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/ReturnsAndJumps.kt)

Kotlin은 세가지의 구조적인 점프 표현들을 가지고 있다.
- `return`. 기본적으로 가장 근접하여 감싸진 함수나 익명 함수에서 반환한다.
- `break`. 가장 근접하여 감싸진 루프를 종료한다.
- `continue`. 가장 근접하여 감싸진 루프의 다음 스텝을 진행한다.

이 모든 표현식들은 큰 표현식들의 일부로 사용될 수 있다.
```kotlin
val s = person.name ?: return
```
이러한 표현식들의 타입은 `Nothing` 타입이다.

### Break 와 Continue 레이블
Kotlin 상의 expression은 그 어느것이든 레이블을 붙일 수 있다. 레이블들은 `@`이 뒤따르는 형태로 정의된다. 예를들어: `abc@`, `fooBar@` 는 유효한 레이블이다 (grammar 확인). expression 에 레이블을 주기 위해서는 expression 앞에 붙이기만 하면 된다.
```kotlin
loop@ for (i in 1..100) {
    // ...
}
```
이제, 우리는 `break` 나 `continue` 대상을 레이블로 지칭할 수 있다:
```kotlin
loop@ for (i in 1..100) {
    for (j in 1..100) {
        if (...) break@loop
    }
}
```
레이블이 붙은 `break`는 해당 레이블이 붙은 루프 바로 다음 실행 지점으로 이동한다. `continue` 는 루프의 다음 항목을 수행한다.

### Return at Label
Kotlin의 함수형 상수, 로컬 함수들 그리고 오브젝트 표현에서 함수는 중첩될 수 있다. Qualified `returns` 는 바깥쪽 함수로부터 반환하도록 할 수 있다. 주요한 사용 예는 다음과 같이 람다 표현식으로부터 반환하는 것이다. 만약 우리가 아래와 같은 코드를 작성하면:
```kotlin
fun foo() {
    ints.forEach {
        if (it == 0) return  // nonlocal return from inside lambda directly to the caller of foo()
        print(it)
    }
}
```
`return` 표현식은 가장 근접한 함수로부터 반환된다. 위 예제 에서는 `foo`. (이러한 non-local return은 inline functions 으로 전달 된 람다 표현식에서만 지원됨을 알아두자). 만약 우리가 람다 표현식에서만 반환하려고 하는 상황이라면 우리는 표현식에 레이블링을 하고 `return` 문에 그 레이블을 할당해야 한다.
```kotlin
fun foo() {
    ints.forEach lit@ {
        if (it == 0) return@lit
        print(it)
    }
}
```
이제 이 구문은 람다 표현식에서만 반환된다. 종종 암시적인 레이블을 사용하는게 좀 더 편한데: 그러한 레이블은 람다가 전달 된 함수의 이름과 같다.
```kotlin
fun foo() {
    ints.forEach {
        if (it == 0) return@forEach
        print(it)
    }
}
```

대안으로 우리는 람다 표현식을 익명 함수로 대체할 수 있다. 익명 함수에서의 `return` 문은 익명 함수 자신에서만 반환될 것이다.
```kotlin
fun foo() {
    ints.forEach(fun(value: Int) {
        if (value == 0) return  // local return to the caller of the anonymous fun, i.e. the forEach loop
        print(value)
    })
}
```
위의 3가지 예제에서 로컬 반환의 사용은 일반적인 반목문에서 `continue` 의 사용과 같다. `break` 와 직접적으로 동일한 것은 없지만 다른 중첩된 람다와 그로부터 non-locally returning 을 통해 묘사될 수 있다.
```kotlin
fun foo() {
    run loop@{
        listOf(1, 2, 3, 4, 5).forEach {
            if (it == 3) return@loop // non-local return from the lambda passed to run
            print(it)
        }
    }
    print(" done with nested loop")
}
```

값을 반환할 때, the parser gives preference to the qualified return, i.e.
```kotlin
return@a 1
```
은 레이블 `@a` 가 있는 곳에 1을 반환하는 것을 의미하는 것이지, label 된 표현인 `(@a 1)`을 반환함을 의미하는 것이 아니다.
