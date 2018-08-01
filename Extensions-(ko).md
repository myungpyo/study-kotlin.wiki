## 익스텐션
[관련 작성 예제 보기](https://github.com/myungpyo/study-kotlin/blob/master/src/com/smp/kotlin/jvm/Extensions.kt)

Kotlin 은 C# 이나 Gosu 와 유사하게 클래스를 상속하거나 데코레이터 같은 디자인 패턴의 사용 없이 클래스를 확장할 수 있는 기능을 제공한다. 이것은 익스텐션이라 불리는 특별한 정의를 통해 이루어진다. Kotlin 은 익스텐션 함수와 익스텐션 속성을 지원한다.

### 익스텐션 함수
익스텐션 함수를 정의하기 위해서, 우리는 그 함수명 앞에 **리시버 타입** 을 붙여줄 필요가 있다. (리시버란 확장 될 클래스를 의미한다)
다음은 `MutableList<Int>` 에 `swap` 기능을 추가하는 예제이다.
```kotlin
fun MutableList<Int>.swap(index1: Int, index2: Int) {
    val tmp = this[index1] // 'this' corresponds to the list
    this[index1] = this[index2]
    this[index2] = tmp
}
```
확장 함수에서 `this` 키워드는 확장된 타입(리시버)을 의미한다. 이제 우리는 어떠한 `MutableList<Int>` 에서든 새로 정의한 `swap` 함수를 호출할 수 있다.
```kotlin
val l = mutableListOf(1, 2, 3)
l.swap(0, 2) // 'this' inside 'swap()' will hold the value of 'l'
```
물론 이 함수는 어떠한 `MutableList<T>` 에도 적용 가능한 것이기 때문에 제네릭으로 만들 수 있다.
```kotlin
fun <T> MutableList<T>.swap(index1: Int, index2: Int) {
    val tmp = this[index1] // 'this' corresponds to the list
    this[index1] = this[index2]
    this[index2] = tmp
}
```
우리는 리시버 타입으로 사용하기 위해서 제네릭 타입 파라미터를 함수명 전에 정의했다. (Generic functions 참고)

### 익스텐션은 정적으로 연결된다.
익스텐션은 그들이 확장하는 클래스를 사실상 변경하는 것은 아니다. 익스텐션을 정의함으로써 새로운 멤버를 클래스에 추가하는 것은 아니며 그저 이러한 타입의 변수에 점을 찍어 호출할 수 있는 새로운 함수를 만드는 것 뿐이다.

우리는 확장 함수는 타입에 정적으로 매핑되고 호출된다는 점을 강조하고 싶다. 그것들은 리시버 타입에 의해서 가상적이지 않다. 다시말해 호출된 확장 함수는 함수가 호출 된 표현식의 타입에 의해 결정된다는 것이지 런타임에 평가된 표현식의 결과 타입에 의해서가 아님을 의미한다. 말이 어렵지만 아래 예를 보면 이해가 쉬울 것이다.
```kotlin
open class C

class D: C()

fun C.foo() = "c"

fun D.foo() = "d"

fun printFoo(c: C) {
    println(c.foo())
}

printFoo(D())
```
위 예제는 결과로 "c" 를 출력 할 것이다. 왜냐하면 호출된 확장 함수는 파라미터 c에 정의 된 타입인 클래스 C 에만 의존적이기 때문이다.

만약 어떤 클래스가 멤버 함수를 가지고 있고, 어떤 확장 함수가 리시버 타입이 같고 시그니처도 같을 경우 멤버 함수가 항상 우선한다.
```kotlin
class C {
    fun foo() { println("member") }
}

fun C.foo() { println("extension") }
```
만약 우리가 C 클래스의 객체인 임의의 c 에 `c.foo()` 와 같이 호출하면 그것은 "extension" 이 아니라 "member" 를 출력할 것이다.

하지만, 익스텐션 함수가 멤버 함수를 오버로드 한다면 (다른 시그니처-파라미터가 다른) 이것은 확장 함수로써 정상 동작 한다.
```kotlin
class C {
    fun foo() { println("member") }
}

fun C.foo(i: Int) { println("extension") }
```
`C().foo(1)` 은 "extension" 을 출력한다.

### Nullable Reciever
익스텐션은 Nullable 리시버 타입에도 정의할 수 있다. 그러한 익스텐션은 오브젝트 변수가 Null 일지라도 호출될 수 있으며, 익스텐션 함수 바디에서 `this == null` 과 같이 값이 null 인지 확인 할 수 있다. 이것은 Kotlin 에서 null 체크 없이 toString() 을 호출할 수 있도록 하는 것이다. 체크는 확장 함수 안에서 이루어진다.
```kotlin
fun Any?.toString(): String {
    if (this == null) return "null"
    // after the null check, 'this' is autocast to a non-null type, so the toString() below
    // resolves to the member function of the Any class
    return toString()
}
```

### 익스텐션 속성
함수와 유사하게 Kotlin 은 익스텐션 속성을 지원한다.
```kotlin
val <T> List<T>.lastIndex: Int
    get() = size - 1
```
익스텐션은 실제적으로 클래스에 멤버를 추가하는 것이 아니기 때문에, 익스텐션 속성이 Backing field 를 가질 효율적인 방법이 없다. 이것이 바로 익스텐션 속성에 이니셜라이저가 허용되지 않는 이유이다. 익스텐션 속성의 동작은 오로지 명시적으로 Getter / Setter 를 정의함으로써 가능하다.

예 :
```kotlin
val Foo.bar = 1 // error: initializers are not allowed for extension properties
```

### Companion Object Extensions
만약 어떤 클래스가 companion object 정의를 가지면, 여러분은 그 companion object 에도 익스텐션 함수들과 익스텐션 속성들을 정의할 수 있다.
```kotlin
class MyClass {
    companion object { }  // will be called "Companion"
}

fun MyClass.Companion.foo() {
    // ...
}
```
companion 오브젝트의 일반적인 멤버와 같이, 확장된 멤버의 경우에도 클래스명으로 접근하여 호출할 수 있다.
```kotlin
MyClass.foo()
```

### 익스텐션의 범위(Scope)
대부분의 경우 우리는 익스텐션을 최상위 레벨로 정의한다. (패키지 바로 아래)
```kotlin
package foo.bar
 
fun Baz.goo() { ... } 
```
그러한 익스텐션을 익스텐션이 정의된 패키지 밖에서 사용하기 위해서는 호출하는 부분에서 해당 패키지의 임포트가 필요하다.
```kotlin
package com.example.usage

import foo.bar.goo // importing all extensions by name "goo"
                   // or
import foo.bar.*   // importing everything from "foo.bar"

fun usage(baz: Baz) {
    baz.goo()
}
```
(자세한 정보를 위해서는 Imports 확인)

### 익스텐션을 멤버로 정의하기
클래스 안에서 여러분은 다른 클래스의 익스텐션을 정의할 수 있다. 그러한 익스텐션 안에서는 암시적인 다중 리시버가 존재한다.(다중 리시버의 어느 오브젝트 멤버라도 qulaifier 지정 없이 사용 가능하다) 익스텐션이 정의된 클래스의 인스턴스는 **dispatch receiver** 라고 불리고, 익스텐션 메서드의 리시버 타입의 인스턴스는 **extension receiver** 라고 불린다.
```kotlin
class D {
    fun bar() { ... }
}

class C {
    fun baz() { ... }

    fun D.foo() {
        bar()   // calls D.bar
        baz()   // calls C.baz
    }

    fun caller(d: D) {
        d.foo()   // call the extension function
    }
}
```
**dispatch receiver** 와 **extension receiver** 사이에 이름 충돌이 발생 할 경우, **extension receiver** 가 우선권을 갖는다. **dispatch receiver*의 멤버를 지칭하기 위해서 여러분은 qualified this 문법을 사용할 수 있다.
```kotlin
class C {
    fun D.foo() {
        toString()         // calls D.toString()
        this@C.toString()  // calls C.toString()
    }
```

멤버로 정의 된 익스텐션은 `open`으로 정의 될 수 있으며, 그에 따라 서브 클래스에서 오버라이드 할 수 있다. 이것은 이러한 함수의 dispatch는(멤버 익스텐션 오버라이드) Dispatch receiver type 에 대해서는 가상이고 (동적 매핑), Extension receiver type 에 대해서는 정적이라는 것을 의미한다.
```kotlin
open class D {
}

class D1 : D() {
}

open class C {
    open fun D.foo() {
        println("D.foo in C")
    }

    open fun D1.foo() {
        println("D1.foo in C")
    }

    fun caller(d: D) {
        d.foo()   // call the extension function
    }
}

class C1 : C() {
    override fun D.foo() {
        println("D.foo in C1")
    }

    override fun D1.foo() {
        println("D1.foo in C1")
    }
}

C().caller(D())   // prints "D.foo in C"
C1().caller(D())  // prints "D.foo in C1" - dispatch receiver is resolved virtually
C().caller(D1())  // prints "D.foo in C" - extension receiver is resolved statically
```

### 가시성
확장함수(Extension)들은 다른 동일한 범위에 정의된 함수들과 같이 동일한 가시성을 갖는다.
예를들어,
- 파일의 최상위에 정의된 확장함수는 동일 파일의 다른 `private` 최상위 정의로 접근이 가능하다.
- 만약 확장함수가 원래 리시버 타입의 밖에 정의되면, 그러한 확장함수는 리시버의 `private` 멤버에 접근할 수 없다.


### Motivation
Java 에서 우리는 `FileUtils`, `StringUtils` 와 같은 "*Utils" 같은 형식의 이름을 갖는 클래스들에 익숙하다. `java.util.Collections` 도 이것과 유사한 케이스라고 볼 수 있다. 그리고 이러한 유틸리티성 클래스들을 사용할 떄 불편한 점은 아래와 같이 코딩하게 된다는 것이다.
```java
Collections.swap(list, Collections.binarySearch(list, Collections.max(otherList)), Collections.max(list))
```
이러한 클래스 이름들은 항상 함께 사용된다. 우리는 static imports 를 사용해 아래와 같이 코딩할 수 있다.
```java
swap(list, binarySearch(list, max(otherList)), max(list))
```
이건 조금 낫긴 하지만 우린 IDE 의 강력한 코드 완성 기능의 혜택을 거의 받을 수 없다. 만약 우리가 아래와 같이 코딩할 수 있다면 훨씬 나을 것이다.
```java
list.swap(list.binarySearch(otherList.max()), list.max())
```
하지만 이렇게 하기 위해서 `List` 클래스를 상속하여 모든 필요한 메서드들을 구현하고 싶진 않을 것이다. 이부분이 바로 익스텐션이 빛을 발하는 부분이다.