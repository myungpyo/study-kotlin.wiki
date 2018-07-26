## 접근제한자
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/VisibilityModifiers.kt)

클래스, 오브젝트, 인터페이스, 생성자, 함수, 속성과 그들의 Setter는 접근제한자를 가질 수 있다. (Getter 는 항상 속성과 동일한 접근제한자를 갖는다)
Kotlin 에는 4가지 접근제한자가 있다. `private`, `protected`, `internal`, `public`. 특별히 명시되지 않으면 기본 접근 제한자는 `public` 이다.

아래는 접근 범위를 지정하는 이러한 4가지 타입에 대한 설명이다.

### 패키지
함수, 속성, 클래스, 오브젝트, 인터페이스는 패키지 바로 안에 최상위 레벨(top-level) 로 정의될 수 있다.
```kotlin
// file name: example.kt
package foo

fun baz() {}
class Bar {}
```
- 만약 아무런 접근제한자를 명시하지 않으면, `public` 이 기본으로 사용되며 이는 선언이 모든 곳에 보이게 됨을 의미한다.
- 만약 `private` 접근제한자를 명시하면, 그것은 그 정의를 포함한 파일 안에서만 접근 가능하다.
- 만약 `internal` 접근제한자를 명시하면, 그것은 동일 모듈 전체에서 접근 가능하다.
- 'protected' 는 최상위 정의로는 명시할 수 없다.

예제:
```kotlin
// file name: example.kt
package foo

private fun foo() {} // visible inside example.kt

public var bar: Int = 5 // property is visible everywhere
    private set         // setter is visible only in example.kt
    
internal val baz = 6    // visible inside the same module
```

### 클래스와 인터페이스
클래스에 정의된 멤버들에 대해서는
- `private` 은 클래스 내부에서만 접근 가능함을 의미 (클래스의 모든 멤버 포함)
- `protected` 는 `private`과 동일하며, 추가로 하위 클래스에서 접근 가능함을 의미
- `internal` 은 현재 모듈의 어느 클라이언트던 클래스 정의를 볼 수 있다면 internal 멤버를 볼 수 있다.
- `public` 은 어느 클라이언트던 클래스 정의를 볼 수 있다면 public 멤버를 볼 수 있다.

Java 사용자라면 Kotlin 에서는 내부 클래스를 갖는 클래스에서 내부 클래스의 private 멤버를 볼 수 없음을 기억하자.

만약 여러분이 `protected` 멤버를 오버라이드 하고 접근제한자를 명시적으로 지정하지 않으면, 오버라이딩 한 멤버는 동일하게 `protected` 접근제한자를 가질 것이다.

예제:
```kotlin
open class Outer {
    private val a = 1
    protected open val b = 2
    internal val c = 3
    val d = 4  // public by default
    
    protected class Nested {
        public val e: Int = 5
    }
}

class Subclass : Outer() {
    // a is not visible
    // b, c and d are visible
    // Nested and e are visible

    override val b = 5   // 'b' is protected
}

class Unrelated(o: Outer) {
    // o.a, o.b are not visible
    // o.c and o.d are visible (same module)
    // Outer.Nested is not visible, and Nested::e is not visible either 
}
```

### 생성자
클래스의 주생성자의 접근제한자를 명시하기 위해서 다음과 같은 문법을 사용한다 (이 경우 `constructor` 키워드를 생략할 수 없음을 잊지 말자).
```kotlin
class C private constructor(a: Int) { ... }
```
위 예에서 생성자는 `private` 이다. 기본적으로 모든 생성자는 `public` 이며 클래스 정의를 볼 수 있는 모든 곳에서 접근 가능하다. (`internal` 클래스의 생성자는 동일 모듈에서만 접근 가능하다.)

### 지역 정의 (Local declarations)
지역 변수, 지역 함수, 지역 클래스는 접근제한자를 가질 수 없다.

### 모듈
`internal` 접근제한자는 멤버가 동일 모듈에서만 접근 가능함을 의미한다. 여기서 모듈이란 함께 컴파일 되는 Kotlin 파일들의 집합이라고 보면 된다.
- IntelliJ IDEA 모듈
- 메이븐 프로젝트
- 그래들 소스 셋
- Ant 태스크의 호출로 컴파일되는 파일 집합
