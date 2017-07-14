## 속성과 필드

### 속성의 정의
Kotlin 의 클래스들은 속성을 가질 수 있다. 이러한 속성들은 `var` 키워드들 이용하여 변경 가능하게 정의 되거나, `val` 키워드를 사용하여 읽기 전용으로 정의 될 수 있다.
```kotlin
class Address {
    var name: String = ...
    var street: String = ...
    var city: String = ...
    var state: String? = ...
    var zip: String = ...
}
```

속성을 사용하기 위해서는, Java 의 필드가 그러하듯이 단순히 그 이름으로 접근하면 된다.
```kotlin
fun copyAddress(address: Address): Address {
    val result = Address() // there's no 'new' keyword in Kotlin
    result.name = address.name // accessors are called
    result.street = address.street
    // ...
    return result
}
```
### Getter 와 Setter
속성을 정의하는 전체 문법은 아래와 같다.
```kotlin
var <propertyName>[: <PropertyType>] [= <property_initializer>]
    [<getter>]
    [<setter>]
```