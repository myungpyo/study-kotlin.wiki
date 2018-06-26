## 인터페이스
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/Interfaces.kt)

Kotlin 에서 인터페이스는 Java8 에서와 아주 유사하다. 인터페이스는 추상 메서드를 정의하는 것에 더하여 메서드 구현도 포함할 수 있다. 이러한 인터페이스가 추상 클래스와 대비되는 점은 인터페이스는 상태(필드)를 저장하지 않는다는 점 이다. 인터페이스는 속성을 가질 수 있지만 추상 속성으로 선언되거나 접근자 구현을 제공해야 한다.

인터페이스는 `interface` 키워드를 이용하여 정의된다.
```kotlin
interface MyInterface {
    fun bar()
    fun foo() {
      // optional body
    }
}
```

### 인터페이스의 구현
클래스나 오브젝트는 하나 이상의 인터페이스들을 구현할 수 있다.
```kotlin
class Child : MyInterface {
    override fun bar() {
        // body
    }
}
```

### 인터페이스의 속성
여러분은 인터페이스에 속성을 정의할 수 있는데, 이러한 속성은 추상이거나 접근자 구현을 제공해야 한다. 인터페이스에 정의 된 속성들은 Backing fields 를 가질 수 없기 때문에 이곳에 정의 된 접근자들은 그것들에(Backing fields) 접근할 수 없다.
```kotlin
interface MyInterface {
    val prop: Int // abstract

    val propertyWithImplementation: String
        get() = "foo"

    fun foo() {
        print(prop)
    }
}

class Child : MyInterface {
    override val prop: Int = 29
}
```

### 인터페이스 상속
인터페이스는 다른 인터페이스들로부터 파생될 수 있기 때문에 그 멤버들의 구현을 제공하거나 새로운 함수들이나 속성들을 정의할 수 있다. 자연적으로, 그러한 인터페이스들을 구현하는 클래스들은 누락된 구현만을 정의하는 것이 요구되어진다.
```kotlin
interface Named {
    val name: String
}

interface Person : Named {
    val firstName: String
    val lastName: String
    
    override val name: String get() = "$firstName $lastName"
}

data class Employee(
    // implementing 'name' is not required
    override val firstName: String,
    override val lastName: String,
    val position: Position
) : Person
```

### 오버라이드 충돌 해결
우리가 많은 수의 슈퍼 타입을 정의해서 사용할 경우 동일한 메서드에 대해서 여러 구현을 갖게 될 경우가 있다. 예를 들면
```kotlin
interface A {
    fun foo() { print("A") }
    fun bar()
}

interface B {
    fun foo() { print("B") }
    fun bar() { print("bar") }
}

class C : A {
    override fun bar() { print("bar") }
}

class D : A, B {
    override fun foo() {
        super<A>.foo()
        super<B>.foo()
    }

    override fun bar() {
        super<B>.bar()
    }
}
```
인터페이스 A 와 B는 모두 `foo()` 와 `bar()` 함수를 정의하고 있다. 두 인터페이스 모두 `foo()` 를 구현하고 있지만 `bar()`는 B 인터페이스만 구현하고 있다. (A 인터페이스에서 `bar()` 는 abstract 키워드가 붙지 않았는데, 인터페이스에서는 함수가 바디를 갖고 있지 않으면 abstract 가 디폴트 이기 때문이다.) 이제, 우리가 만약 A를 구현하는 C 클래스를 만들면 우린 `bar()` 메서드를 오버라이드 해야만 하고 구현부를 제공해야 한다.

하지만, 만약 우리가 A 와 B 를 구현하는 D 클래스를 만들면 우리가 다양한 인터페이스에서 상속한 모든 메서드를 구현해야 하며 D 가 그것들을 어떻게 구현하는지 정확히 명시할 필요가 있다. 이 규칙은 우리가 단일 구현체를 상속한 메서드(`bar()`) 나 다중 구현체를 상속한 메서드(`foo()`) 모두에 적용된다.
