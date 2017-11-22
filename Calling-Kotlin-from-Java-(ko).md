## 자바에서 코틀린 호출
코틀린 코드는 Java 에서 쉽게 호출될 수 있다.

### 속성
Kotlin 는 다음의 Java 엘리먼트로 캄파일 된다.
- getter 메서드는 `get` 프리픽스가 붙은 이름으로
- setter 메서드는 `set` ㅍ리픽스가 붙은 이름으로, `var` 속성에 대해서만.
- private 필드는 속성명과 동일한 이름으로  (backing 필드를 갖는 속성에만)

예를들어, `var firstName: String` 은 다음의 Java 정의로 컴파일 된다.
```java
private String firstName;

public String getFirstName() {
    return firstName;
}

public void setFirstName(String firstName) {
    this.firstName = firstName;
}
```

만약 속성명이 `is` 로 시작하면 다른 이름 매핑 규칙이 사용된다. getter 이름은 속성명과 동일하게 되고, setter 이름은 `is` 를 `set` 으로 변환함으로써 얻어진다. 예를들어, `isOpen` 속성에 대해서는 getter 는 `isOpen()` 가 호출되고, setter 는 `setOpen()` 가 호출 될 것이다. 이 규칙은 `Boolean` 타입 뿐만이 아니라 어떠한 타입의 속성이라도 동일하게 적용된다.

### 패키지 레벨 함수
패키지 `org.foo.bar` 의 `example.kt` 파일에 정의된 모든 함수들과 속성들은 (확장 함수를 포함한) `org.foo.bar.ExampleKt` 라고 명명 된 Java 클래스의 정적 메서드로 컴파일 된다.
```kotlin
// example.kt
package demo

class Foo

fun bar() {
}
```
```java
// Java
new demo.Foo();
demo.ExampleKt.bar();
```
생성된 Java 클래스명은 `@JvmName` 어노테이션을 이용해 변경될 수 있다.
```kotlin
@file:JvmName("DemoUtils")

package demo

class Foo

fun bar() {
}
```
```java
// Java
new demo.Foo();
demo.DemoUtils.bar();
```
Java 클래스명이 동일하게 생성되는 여러 파일을 갖는 것은 (동일한 패키지이며 동일 이름 혹은 동일 @JvmName 어노테이션) 일반적으로 오류이다. 하지만, 컴파일러는 해당 이름으로 모든 파일에 정의 된 구현들을 접근하게 해주는 퍼사드를 만드는 능력을 가지고 있다. 그러한 퍼사드 생성을 활성화 하기 위해서는  @JvmMultifileClass 어노테이션을 모든 파일에 붙여주면 된다.
```kotlin
// oldutils.kt
@file:JvmName("Utils")
@file:JvmMultifileClass

package demo

fun foo() {
}
```
```kotlin
// newutils.kt
@file:JvmName("Utils")
@file:JvmMultifileClass

package demo

fun bar() {
}
```
```java
// Java
demo.Utils.foo();
demo.Utils.bar();
```
### 인스턴스 필드
만약 여러분이 Kotlin 속성을 Java 에 필드로 노출할 필요가 있다면, 여러분은 그것을 `JvmField` 로 어노테이팅 할 필요가 있다. 해당 필드는 연결 된 속성과 동일한 가시성을 가질 것이다. 여러분은 어떤 속성이 backing field 를 가지고 있고, private 이 아니며, `open`, `override` 혹은 `const` 지시자를 갖지 않을 때 `@JvmField` 로 어노테이팅 할 수 있다.
```kotlin
class C(id: String) {
    @JvmField val ID = id
}
```
```java
// Java
class JavaClient {
    public String getID(C c) {
        return c.ID;
    }
}
```
**지연 초기화** 속성들도 필드로 노출된다. 필드의 가시성은 `lateinit` 속성 setter 의 가시성과 같을 것이다.

### 정적 필드
이름있는 오브젝트에 정의 된 Kotlin 속성들이나 컴패니언 오브젝트는 이름있는 오브젝트 안에 혹은 컴패니언 오브젝트를 갖는 클래스 안에 정적 backing 필드를 가질 것이다.

보통 이 필드들은 private 이지만 다음의 방법들로 노출될 수 있다.
- `@JvmField` 어노테이션
- `lateinit` modifier
- `const` modifier

그런 속성을 `@JvmField` 로 어노테이팅 하는 것은 그 속성을 자신과 동일한 가시성의 정적 필드를 만들게 한다.
```kotlin
class Key(val value: Int) {
    companion object {
        @JvmField
        val COMPARATOR: Comparator<Key> = compareBy<Key> { it.value }
    }
}
```
```java
// Java
Key.COMPARATOR.compare(key1, key2);
// public static final field in Key class
```
오브젝트나 컴패니언 오브젝트에 정의 된 **지연 초기화** 속성은 속성 setter 와 동일한 가시성의 정적 backing 필드를 갖는다.
```kotlin
object Singleton {
    lateinit var provider: Provider
}
```
```java
// Java
Singleton.provider = new Provider();
// public static non-final field in Singleton class
```
`const` 로 어노테이팅 된 속성들(클래스 혹은 탑 레벨에)은 Java 에서 정적 필드로 변환된다.
```kotlin
// file example.kt

object Obj {
    const val CONST = 1
}

class C {
    companion object {
        const val VERSION = 9
    }
}

const val MAX = 239
```
```java
int c = Obj.CONST;
int d = ExampleKt.MAX;
int v = C.VERSION;
```

### 정적 메서드
위에서 언급한 것처럼, Kotlin 은 패키지 레벨 함수들을 정적 메서드로 나타낸다. Kotlin 은 만약 여러분이 이름있는 오브젝트나 컴패니언 오브젝트에 정의 된 함수들에 `@JvmStatic` 으로 어노테이팅 하면 그것들을 위한 정적 메서드를 생성할 수 있다. 만약 여러분이 이 어노테이션을 사용하면 컴파일러는 오브젝트가 정의 된 클래스의 정적 메서드와 오브젝트 자체의 인스턴스 메서드 둘다 생성한다. 예를들면,
```kotlin
class C {
    companion object {
        @JvmStatic fun foo() {}
        fun bar() {}
    }
}
```
이제, `foo()` 는 java 에서 정적이지만 `bar()` 는 아니다.
