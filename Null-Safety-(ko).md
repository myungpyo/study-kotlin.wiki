## Null 안정성
### Nullable 타입들과 Non-Null 타입들
Kotlin 의 타입 시스템은 코드에서 Null 참조의 위험을 제거하는데 목표를 둔다. ([The Billon Dollar Mistake](https://en.wikipedia.org/wiki/Tony_Hoare#Apologies_and_retractions) 로 알려짐)

Java 를 포함한 많은 프로그래밍 언어들에서 가장 일반적인 위험요소는 null 참조 멤버에 접근함으로써 null 참조 예외에 봉착하는 것이다. Java 에서 이는 `NullPointerException` 혹은 간단히 말해서 NPE 라고 불린다.

Kotlin 의 타입 시스템은 우리 코드에서 `NullPointerException` 을 제거하는데 목표를 둔다. NPE 를 발생시킬 수 있는 몇 안되는 유형은 아래와 같은 것이다.
- `throw NullPointerException()` 의 명시적인 호출
- 아래 설명 한 `!!` 연산자의 사용
- NPE 를 발생시킬 수 있는 외부 자바 코드 사용
- 초기화와 관련된 부정확한 상태의 데이터 (생성자에서 이용 가능한 초기화 되지 않은 this 가 다른 곳에서 사용됨)

Kotlin 에서 타입 시스템은 **null** (nullable 참조) 을 가질 수 있는 참조와 그렇지 못한 참조 (non-null 참조)를 구분한다. 예를들어, 일반적인 `String` 타입 변수는 **null** 참조를 가질 수 없다.
```kotlin
var a: String = "abc"
a = null // compilation error
```

null 을 허용하기 위해서 우리는 변수를 nullable string 으로 정의할 수 있고, `String?` 이라고 표기한다.
```kotlin
var b: String? = "abc"
b = null // ok
```

자, 만약 여러분이 `a` 의 메서드를 호출하거나 속성에 접근하면, 이것은 NPE 를 발생시키지 않음을 보장하므로 여러분은 안전하게 다음과 같이 할 수 있다.
```kotlin
val l = a.length
```

하지만 만약 여러분이 `b` 의 메서드나 속성에 접근하면, 이는 안전하지 않을 수 있으며 컴파일러는 오류를 발생시킨다.
```kotlin
val l = b.length // error: variable 'b' can be null
```
하지만 우린 여전히 그 속성에 접근할 필요가 있긴 하다. 그래서 이를 위한 몇가지 방법들이 있다.

### 조건에서 **null** 확인
먼저, 여러분은 명시적으로 `b` 가 **null** 인지 확인할 수 있고, 발생할 수 있는 두가지 조건을 모두 핸들링 할 수 있다.
```kotlin
val l = if (b != null) b.length else -1
```
컴파일러는 여러분이 수행한 확인 결과를 트랙킹하고 있으며 if 문 안에서 `length` 호출을 허용한다. 더 복잡한 조건 또한 지원된다.
```kotlin
if (b != null && b.length > 0) {
    print("String of length ${b.length}")
} else {
    print("Empty string")
}
```

이것은 `b`가 변경 불가능할 경우에만 동작함을 기억하자. (확인과 사용처 사이에서 변경되지 않는 지역변수나 backing field 를 갖고 오버라이드 가능하지 않은 **val** 멤버) 이는 다른경우에 `b` 가 확인 코드 이후에 **null** 로 변할 수 있기 때문이다.

### 안전한 호출
여러분이 선택할 수 있는 두번째 방법은 `?.` 라고 쓰는 안전 연산자 이다.
```kotlin
b?.length
```
이것은 `b` 가 null 이 아니면 `b.length` 를 반환하고, 아니면 **null** 을 반환한다. 이 표현의 타입은 `Int?` 이다.

안전한 호출은 연결 호출(chains) 에서 유용하다. 예를 들어 직원 Bob 이 부서에 배정되었을 수도 있고 아닐 수도 있고, 부서장으로 다른 직원을 가지고 있을 수도 있고 없을 수도 있다면, Bob 의 부서장 이름 등을 가져오기 위해서 우리는 다음과 같이 작성할 수 있다.
```kotlin
bob?.department?.head?.name
```
이러한 연결 호출(chain) 은 null 인 속성이 하나라도 있으면 **null** 을 반환한다.

null 이 아닌 값에만 특정 연산을 수행하기 위해서 여러분은 안전 연산자를 `let` 과 함께 사용할 수 있다.
```kotlin
val listWithNulls: List<String?> = listOf("A", null)
for (item in listWithNulls) {
     item?.let { println(it) } // prints A and ignores null
}
```

### Elvis 연산자
우리가 nullable 참조 `r` 를 가질 때, 우리는 "`r`이 null이 아니면 사용하고, 아니면 다른 non-null 값 `x` 를 사용해라" 라고 할 수 있다.
```kotlin
val l: Int = if (b != null) b.length else -1
```
완전한 if 표현식을 우리는 `?:` 로 표현된 Elvis 연산자를 이용하여 표현할 수 있다.
```kotlin
val l = b?.length ?: -1
```
만약 `?:` 의 좌측 표현식이 null 이 아니면, elvis 연산자는 그 값을 반환하고, 아니면 연산자 우측 표현식을 반환한다. 우측 표현식은 좌측 표현식이 null 일 경우에만 평가됨을 기억하자.

Kotlin 에서 **throw** 와 **return** 은 표현식이기 때문에 이 둘 모두는 elvis operator 우측에서 사용될 수 있음을 기억자. 이것은 아주 유용한데, 예를들면 함수 아규먼트를 체크할 때이다.
``kotln
fun foo(node: Node): String? {
    val parent = node.getParent() ?: return null
    val name = node.getName() ?: throw IllegalArgumentException("name expected")
    // ...
}
``

### !! 연산자
NPE 팬으로써 세번째 옵션이 있다. 우리는 `b!!` 라고 쓸 수 있고 이는 `b` 의 non-null 값을 반환 하거나(우리 예제에서는 `String`), `b` 가 null 이라면 NPE 를 던질 것이다.
```kotlin
val l = b!!.length
```
그러므로, 만약 여러분이 NPE 를 원한다면 사용할 수 있지만 명시적으로 요청해야 하며, 난데없이 발생하진 않을 것이다.

### 안전한 형변환
일반적인 형변환은 오브젝트가 대상 타입이 아니면 `ClassCastException` 을 발생시킬 수 있다. 대안으로 형변환 시도가 실패하면 null 을 반환하는 안전한 형변환을 사용할 수 있다.
```kotlin
val aInt: Int? = a as? Int
```

### Nullable 타입 컬렉션
만약 여러분이 nullable 타입인 항목들을 갖는 컬렉션을 가지고 있고 non-null 항목들만 필터링하고 싶다면, `filterNotNull` 을 사용할 수 있다.
```kotlin
val nullableList: List<Int?> = listOf(1, 2, null, 4)
val intList: List<Int> = nullableList.filterNotNull()
```