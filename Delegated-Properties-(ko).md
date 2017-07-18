## 위임 속성

필요할 때 수동으로 기능을 구현할 수 있지만, 한번에 다 구현하고 라이브러리에 넣는 것이 매우 좋은 그런 종류의 프로퍼티가 존재한
다. 다음 프로퍼티가 이런 종류에 속한다.
- lazy 프로퍼티: 최초에 접근할 때 값을 계산
- observable 프로퍼티: 이 프로퍼티가 바뀔 때 리스너에 통지
- 별도 필드가 아닌 맵에 저장한 프로퍼티

이를 포함한 여러 경우를 처리하기 위해 코틀린은 _위임 프로퍼티(Delegated Properties)_를 지원한다.
```kotlin
class Example {
    var p: String by Delegate()
}
```
위임 프로퍼티 구문은 val/var <property name>: <Type> by <expression> 이다. by 뒤에 식이 _대리 객체
(delegate)_이며, 프로퍼티에 대한 get() 과 set() 을 대리 객체의 getValue() 와 setValue() 메서드로 위임한다. 프로퍼
티 대리 객체는 인터페이스를 아무렇게나 구현하면 안 되고, getValue() 함수를 (그리고 var의 경우 setValue() 함수를) 제
공해야 한다. 다음 예를 보자:
```kotlin
class Delegate {
    operator fun getValue(thisRef: Any?, property: KProperty<*>): String {
        return "$thisRef, thank you for delegating '${property.name}' to me!"
    }
 
    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: String) {
        println("$value has been assigned to '${property.name} in $thisRef.'")
    }
}
```
Delegate 인스턴스에 위임하는 프로퍼티 p 에서 값을 읽으면 Delegate 의 getValue() 함수를 실행한다. 이 메서드의 첫
번째 파라미터는 p 를 포함한 객체이고 두 번째 파라미터는 p 자체에 대한 설명을 포함한다(예를 들어, 프로퍼티의 이름을 구할 수
있다). 다음은 예이다.
```kotlin
val e = Example()
println(e.p)
```
이것은 다음을 출력한다.
```kotlin
Example@33a17727, thank you for delegating ‘p’ to me!
```

유사하게, 우리가 `p`에 할당하면 `setValue()` 함수가 호출된다. 처음 두 파라미터는 같고, 세번째 파라미터는 할당 될 값이다.
```kotlin
e.p = "NEW"
```
위 할당인 다음을 출력한다.
```kotlin
NEW has been assigned to ‘p’ in Example@33a17727.
```