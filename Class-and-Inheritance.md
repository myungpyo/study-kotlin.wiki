## 클래스와 상속

### 클래스
Kotlin 에서 클래스는 `class` 키워드로 정의한다.
```kotlin
class Invoice {
}
```

클래스 정의는 클래스 명, 클래스 헤더(타입 파라미터, 주 생성자 등등 명시), 중괄호로 감싸진 클래스 바디 로 구성된다. 클래스 헤더와 클래스 바디는 필수는 아니다. 만약 클래스가 바디를 가지고 있지 않으면 중괄호는 생략될 수 있다.
```kotlin
class Empty
```
### 생성자
Kotlin 에서 클래스는 **주 생성자**와 하나 이상의 **보조 생성자**를 갖는다. 주 생성자는 클래스 헤더의 일부이며 클래스 명과 옵셔널한 타입 파라미터 들 다음에 위치한다.
```kotlin
class Person constructor(firstName: String) {
}
```

만약 주생성자가 어노테이션이나 가시성 지시자(visibility modifier) 를 갖고 있지 않으면 `constructor` 키워드는 생략할 수 있다.
```kotlin
class Person(firstName: String) {
}
```

주 생성자는 어떠한 코드도 가질 수 없다. 초기화 코드는 `init`이라고 미리 정의된 **initializer block** 에 위치할 수 있다.
```kotlin
class Customer(name: String) {
    init {
        logger.info("Customer initialized with value ${name}")
    }
}
```

