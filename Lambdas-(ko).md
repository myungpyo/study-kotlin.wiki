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