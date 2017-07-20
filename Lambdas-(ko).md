## 고차함수와 람다

### 고차함수
고차 함수란 함수를 파라미터로 받거나 반환하는 함수이다. 그러한 함수의 좋은 예로 `lock()` 을 들 수 있는데, 이는 lock 오브젝트와 함수를 전달 받아, lock 를 획득하고 함수를 수행하고 lock 을 해제한다.
```kotlin
fun <T> lock(lock: Lock, body: () -> T): T {
    lock.lock()
    try {
        return body()
    }
    finally {
        lock.unlock()
    }
}
```
위 코드에 대해 이야기해 보자: `body` 는 함수 타입 `() -> T`를 가지고 있다. 이러한 함수 타입은 파라미터가 없고 `T` 타입의 값을 반환하는 함수로 생각할 수 있다. 이 함수는 **try** 블록 안에서 호출되며, `lock` 에 의해 보호되고 그 결과는 `lock()` 함수에 의해 반환된다.

만약 우리가 `lock()`을 호출하길 원하면 우리는 다른 함수를 아규먼트로 하여 호출할 수 있다. (Function reference 참고)
```kotlin
fun toBeSynchronized() = sharedResource.operation()

val result = lock(lock, ::toBeSynchronized)
```
다른 방식으로, 더 편리한 방법은 람다 표현식을 넘기는 것이다.
```kotlin
val result = lock(lock, { sharedResource.operation() })
```

람다 표현식에 대해서는 아래에서 더 자세하게 다루겠지만, 이 세션을 이어나가기 위해서 간략하게 훑어보자.
- 람다 표현식은 항상 중괄호 { } 로 둘러 쌓여 있다.
- 파라미터가 있다면 `->` 표시 앞에 표시되며 타입은 생략될 수 있다.
- 함수 바디가 있다면 `->` 표시 뒤에 온다.

Kotlin 에서는 함수 파라미터로서 람다 표현식에 대한 관례가 있는데, 만약 함수의 마지막 파라미터가 함수타입이고, 해당 파라미터에 람다 표현식을 전달하려 한다면 함수 괄호 밖에 람다 표현식을 둘 수 있다.
```kotlin
lock (lock) {
    sharedResource.operation()
}
```

고차함수의 다른 예로는 `map()` 을 들 수 있다.
```kotlin
fun <T, R> List<T>.map(transform: (T) -> R): List<R> {
    val result = arrayListOf<R>()
    for (item in this)
        result.add(transform(item))
    return result
}
```
이 함수는 다음과 같이 호출 될 수 있다.
```kotlin
val doubled = ints.map { value -> value * 2 }
```

위 호출에서 함수 파라미터 영역의 괄호가 아얘 생략되었음을 확인하자. 만약 람다 표현식이 함수의 유일한 파라미터라면 함수 파라미터를 위한 괄호 역시 생략될 수 있다.

### it (단일 파라미터일 경우 암시적 이름)