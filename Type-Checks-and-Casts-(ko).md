## 타입 체크와 변환
### is 와 !is 연산자  
우리는 어떤 오브젝트가 주어진 타입과 일치하는지 실행시간에 확인할 수 있으며, 이것은 `is` 연산자 혹은 그 부정형인 `!is` 를 통해 가능하다.
```kotlin
if (obj is String) {
    print(obj.length)
}

if (obj !is String) { // same as !(obj is String)
    print("Not a String")
}
else {
    print(obj.length)
}
```

### Smart Casts
많은 경우에, Kotlin 에서는 명시적인 타입 캐스팅 연산을 필요로 하지 않는다. 이유는 컴파일러가 `is` 체크와 변경 불가능한 값에 대한 명시적인 캐스팅, 그리고 필요 시 자동으로 안전하게 캐스팅을 삽입하는 기능을 제공해주기 때문이다.
```kotlin
fun demo(x: Any) {
    if (x is String) {
        print(x.length) // x is automatically cast to String
    }
}
```
컴파일러는 부정형 타입 체크후 반환문이 있을 경우 이후 사용에서 캐스팅이 안전할 것이라는 것을 알만큼 똑똑하다.
```kotlin
if (x !is String) return
   print(x.length) // x is automatically cast to String
```
혹은 `&&` 와 `||` 의 오른편에서도 인식한다.
```kotlin
// x is automatically cast to string on the right-hand side of `||`
if (x !is String || x.length == 0) return

// x is automatically cast to string on the right-hand side of `&&`
if (x is String && x.length > 0) {
    print(x.length) // x is automatically cast to String
}
```
이런 스마트 캐스팅은 `when 표현식`과 `while 반목문` 에서도 동작한다.
```kotlin
when (x) {
    is Int -> print(x + 1)
    is String -> print(x.length + 1)
    is IntArray -> print(x.sum())
}
```
컴파일러가 타입 체크후 변수를 사용하는 곳 사이에 변수가 변하지 않을 것이라는 것을 보장하지 못할 경우에는 스마트 캐스팅이 동작하지 않는다. 더 자세하게는, 스마트 캐스트는 다음과 같은 규칙에 의해서 적용된다.
-***val*** 지역 변수 : 항상
-***val*** 속성 : 만약 속성이 private 혹은 internal 이거나, 또는 타입 체크가 속성이 정의된 모듈가 같은 모듈에서 이루어진 경우. 스마트 캐스트는 open 인 속성이나 custom getter 를 갖는 속성에서는 동작하지 않는다.
-***var*** 지역 변수 : 만약 변수가 타입 체크와 사용처 사이에서 변경되지 않고, 변수가 어떤 람다에 캡쳐되어 조작되지 않는 경우.
-***var*** 속성 : 동작 않함 (왜냐하면 해당 변수는 다른 코드에 의해 언제든 변경될 수 있으므로)

### "Unsafe" 캐스트 연산
보통 캐스트 연산은 캐스트가 가능하지 않을 경우 예외를 던진다. 그러므로 우린 이것을 unsafe 라고 부른다. unsafe 캐스트는 Kotlin 에서 infix 연산자인 `as` 로 수행된다. (operator precedence 참고)
```kotlin
val x: String = y as String
```
`null` 은 `String` 이 nullable 타입이 아니기 때문에 `String` 으로 캐스트 될 수 없음을 기억하자. 만약 `y` 가 null 이면 위 코드는 예외를 던진다. 
Java 에서의 캐스팅과 의미를 맞추려면 캐스트 우측에서 nullable 타입을 사용해야 한다.
```kotlin
val x: String? = y as String?
```

### "Safe" (nullable) 캐스트 연산
예외가 던져지는 것을 피하려면, 실패 시 `null` 을 반환하는 `as?` 캐스트 연산자를 사용할 수 있다.
```kotlin
val x: String? = y as? String
```

`as?` 의 우측 타입이 non-null 타입 `String` 임에도 불구하고 캐스트의 결과가 nullable 임을 확인하자.