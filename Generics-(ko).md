## 제네릭
[관련 작성 예제 보기]()

Java 에서처럼 Kotlin 의 클래스들도 타입 파라미터를 가질 수 있다.
```kotlin
class Box<T>(t: T) {
    var value = t
}
```

일반적으로, 제네릭으로 정의된 클래스의 인스턴스를 생성하기 위해서는 타입 아규먼트를 제공해야 한다.
```kotlin
val box: Box<Int> = Box<Int>(1)
```
하지만 생성자 아규먼트 등의 수단으로 타입 파라미터가 추론될 수 있다면 타입 파라미터는 생략될 수 있다.
```kotlin
val box = Box(1) // 1 has type Int, so the compiler figures out that we are talking about Box<Int>
```

### 가변
Java 타입 시스템에서 가장 다루기 까다로운 부분은 와일드 카드 타입이다. Kotlin 은 그 어느것도 가지고 있지 않다. 대신에 Kotlin 은 두가지 다른 것들을 가지고 있다: declaration-site variance 와 type projections

먼저, Java가 왜 그러한 미스테리한 와일드카드를 필요로하는지 생각해보자. 그 문제점은 Effective Java 에서 설명되었다 (Item 28: API 확장성을 위해 바운드된 와일드카드를 사용하라). 우선, Java에서 제네릭 타입은 비공변이다. 즉, `List<String>` 은 `List<Object>` 의 하위 타입이 아니다. 왜 그럴까? 만약 List 가 비공변이 아니라면 그것은 Java 의 배열보다 더 나을 것이 없었을 것이다. 다음의 코드는 컴파일되긴 하지만 런타임 예외를 발생시킨다.
```java
// Java
List<String> strs = new ArrayList<String>();
List<Object> objs = strs; // !!! The cause of the upcoming problem sits here. Java prohibits this!
objs.add(1); // Here we put an Integer into a list of Strings
String s = strs.get(0); // !!! ClassCastException: Cannot cast Integer to String
```

그래서, Java 는 런타임의 안정성을 위해서 그런 것들을 금지했다. 하지만 여기엔 몇가지 좀더 생각해볼 문제가 있다. 예를들어, `Collection` 인터페이스의 addAll() 메서드를 생각해보자. 이 메서드의 시그니처는 무엇인가? 우린 아마도 아래처럼 쓸 수 있을 것이다.
```java
// Java
interface Collection<E> ... {
  void addAll(Collection<E> items);
}
``` 
하지만 그러고 나면, 우리는 아래와 같은 단순한 것도 할 수 없다.(완전히 안전함에도)
```java
// Java
void copyAll(Collection<Object> to, Collection<String> from) {
  to.addAll(from); // !!! Would not compile with the naive declaration of addAll:
                   //       Collection<String> is not a subtype of Collection<Object>
}
```
(Java 에서 우리는 이 문제점에 대해 어렵게 배웠다. Effective Java, Item 25 : Prefer lists to arrays)

위와 같은 문제의 해결을 위해 `addAll()` 메서드의 실제 시그니처가 아래와 같은 것이다.
```java
// Java
interface Collection<E> ... {
  void addAll(Collection<? extends E> items);
}
```
와일드 카드 타입 아규먼트인 `? extends E` 는 이 메서드가 E 타입의 서브타입인 어떤 오브젝트 컬렉션을 파라미터로 받을 수 있음을 나타낸다. 이것은 우리가 items 에서 안전하게 E 들을 읽을 수 있음을 의미하지만(이 컬렉션의 엘리먼트들은 E 의 서브클래스의 인스턴스들 이므로), E 의 어떤 하위 타입인지 모르기 때문에 items 에 쓸 수 없다는 것을 의미한다.  이러한 제약으로 인해 우리는 의도된 다음과 같은 동작을 얻는다: `Collection<String>` 은 `Collection<? extends Object>` 의 서브 타입이다. 용어를 섞어 말하자면, extends-bound(upper bound) 와일드카드는 타입을 공변하게 만든다.

이 수법이 어째서 동작하는가를 이해하는 것은 제법 단순하다. 만약 여러분이 어떤 컬렉션으로부터 항목들을 꺼낼 수만 있다면, `String` 컬렉션을 사용하면서 `Object` 로 읽는 것은 괜찮다. 역으로, 만약 여러분이 컬렉션아 항목을 넣기만 할 수 있다면, `Object` 컬렉션에 `String` 타입 항목을 넣는 것은 괜찮다. Java에서 우리는 `List<Object>` 의 슈퍼타입으로 `List<? suprt String> 을 갖는다.

후자는 `contravariance` 라고 불리며 여러분은 List<? super String> 의 경우 String 을 아규먼트로 받는 메서드만 호출할 수 있다.(`add(String)`, set(int, String)), 반면에 만약 여러분이 `List<T>` 에서 T를 반환하는 것을 호출하면, 여러분은 `String` 이 아닌 `Object` 를 얻을 것이다.

Joshua Blochs는 이 객체는 Producer에서만 읽을 수 있고 Consumer로만 쓸 수 있다고 했다. Joshua Blochs는 “유연함을 최대한
얻으려면 producer나 consumer를 표현하는 입력 파라미터에 와일드카드 타입을 사용하라“고 권하고 있으며, 다음과 같이 기억을 쉽
게 할 수 있는 약자를 제시했다.
PECS는 Producer-Extends, Consumer-Super를 의미한다

주의: producer 객체를 사용한다면, 예를 들어 List<? extends Foo> , 이 객체에 대해 add() 나 set() 을 호출하는 것을 허
용하지 않는다. 하지만 이것이 이 객체가 불변(immutable)인 것을 의미하는 것은 아니다. 예를 들어, 리스트의 모든 항목을 삭제하기
위해 clear() 를 호출하는 것은 가능하다. 왜냐면, clear() 는 어떤 파라미터도 갖지 않기 때문이다. 와일드카드(또는 다른 종류
의 가변variance)가 보장하는 것은 타입 안정성이다. 불변은 완전히 다른 얘기다.

### Declaration-site variance
우리가 제네릭 인터페이스 `Source<T>` 를 가지고 있고, 이 인터페이스는 `T` 를 파라미터로 하는 어떠한 메서드도 가지고 있지 않고, `T` 를 받환하는 메서드만 가지고 있다고 상상해보자.
```java
// Java
interface Source<T> {
  T nextT();
}
```
그러면, `Source<Object>` 타입 변수에 `Source<String>` 인스턴스를 할당하는 것은 완전히 안전하다. 여기엔 어떠한 Consumer 메서드 호출도 없다. 하지만 Java 는 이것을 알지 못하기 때문에 금지한다.
```java
// Java
void demo(Source<String> strs) {
  Source<Object> objects = strs; // !!! Not allowed in Java
  // ...
}
```
이점을 고치기위해, 우리는 `Source<? extends Object>` 타입의 오브젝트를 선언해야만 했다. 이것은 의미없어보기인 하는데, 그 이유는 우리는 결국 그 변수에 이전과 동일한 모든 메서드를 호출할 수 있기 때문이다. 결국 더 복잡한 타입임에도 추가되는 이득은 없는 것이다. 하지만 컴파일러는 이를 알지 못한다.

코틀린은 컴파일러에 이런 류의 내용을 설명하는 방법이 존재한다. 이를 선언-위치 가변(declaration-site variance)이라고 부른다.
소스 코드의 타입 파라미터 T 에 애노테이션을 붙여서 Source<T> 의 멤버가 리턴(생성)만 하고 소비(consume)하지 않는다고 할
수 있다. 이를 위해 out 제한자를 제공한다.
```kotlin
abstract class Source<out T> {
    abstract fun nextT(): T
}

fun demo(strs: Source<String>) {
    val objects: Source<Any> = strs // This is OK, since T is an out-parameter
    // ...
}
```
일반 규칙: 클래스 C 의 타입 파라미터 T 를 out으로 선언하면 타입 파라미터는 오직 C 멤버의 out-위치에만 올 수 있다. 하지만 리
턴에서 C<Base> 는 안전하게 C<Derived> 의 상위타입이 될 수 있다.
“전문 용어”로 클래스 C 는 파라미터 T 에 공변(covariant)한다 또는 T 는 공변(covariant) 타입 파라미터라고 말한다. C 를 T 의
consumer가 아닌 T`의 producer로 생각할 수 있다.
out 제한자는 가변(variance) 애노테이션이라 부르며, 타입 파라미터 선언 위치에 제공하기 때문에 선언-위치 가변(declarationsite
variance)에 대한 것이다. 이는 자바가 타입을 사용할 때 와일드카드로 타입을 공변(covariant)하게 만드는 사용-위치 가변(usesite
variance)인 것과 다르다.
out과 더불어 코틀린은 대체 가변(variance) 애노테이션인 in을 제공한다. in은 타입 파라미터를 반공변(contravariant)으로 만들어
준다. 이는 오직 consume만 될 수 있으며 produce 할 수 없다. 반공변(contravariant) 클래스의 좋은 예가 Comparable 이다.

```kotlin
abstract class Comparable<in T> {
    abstract fun compareTo(other: T): Int
}

fun demo(x: Comparable<Number>) {
    x.compareTo(1.0) // 1.0 has type Double, which is a subtype of Number
    // Thus, we can assign x to a variable of type Comparable<Double>
    val y: Comparable<Double> = x // OK!
}
```
단어 in과 out은 자명하므로(이미 꽤 오랜 시간 C#에서 성공적으로 사용하고 있다) 위에서 언급한 기억하기 위한 PECS가 실제로 필
요 없고 더 상위 목표를 위해 바뀔 수 있다고 생각한다.
실존주의 변환: Consumer in, Producer out! :-)

### Type projections
사용-위치 가변(Use-site variance): 타입 프로젝션

타입 파라미터 T를 out으로 선언하는 것은 매우 편리하고 사용 위치에서 하위타입 관련 문제가 없다. 좋다. 그런데 클래스가 실제로
T 만 리턴하도록 제한이 있을 때 그것으로 못하는 건 무얼까? Array가 좋은 예이다.
```kotlin
class Array<T>(val size: Int) {
    fun get(index: Int): T { /* ... */ }
    fun set(index: Int, value: T) { /* ... */ }
}
```
이 클래스는 T 에 대해 공변(covariant)도 반공변(contravariant)도 될 수 없다. 게다가 유연하지 못하게 강제한다. 다음 함수를 보자:
```kotlin
fun copy(from: Array<Any>, to: Array<Any>) {
    assert(from.size == to.size)
    for (i in from.indices)
        to[i] = from[i]
}
```
이 함수는 한 배열에서 다른 배열로 항목을 복사한다. 실제로 함수 실행을 시도해보자:
```kotlin
val ints: Array<Int> = arrayOf(1, 2, 3)
val any = Array<Any>(3) { "" } 
copy(ints, any) // Error: expects (Array<Any>, Array<Any>)
```
여기서 익숙한 문제가 발생한다. Array<T> 는 T 에 대해 무공변(invariant)하므로 Array<Int> 와 Array<Any> 는 서로 상대
방의 하위타입이 아니다. 왜 그럴까? copy는 나쁜 짓을 할지 모르기 때문이다. 예를 들어, String을 from 에 쓰려고 시도하는데 실제
로 from 에 Int 배열을 전달했다면 나중에 ClassCastException 이 발생할 수 있다.
여기서 원하는 것은 copy() 가 그런 나쁜 짓을 하지 않는 것을 보장하는 것이다. 이 메서드가 from 에 쓰지 못하게 하려면 다음과
같이 하면 된다
```kotlin
fun copy(from: Array<out Any>, to: Array<Any>) {
 // ...
}
```
여기서 사용한 것을 타입 프로젝션(type projection)이라고 한다. 이 코드에서 from 은 단순 배열이 아닌 제한된(projected) 배열
이다. 오직 타입 파라미터 T 를 리턴하는 메서드만 호출할 수 있다. 이 예의 경우 get() 만 호출할 수 있다. 이것이 코틀린의 사용-위
치 가변(use-site variance) 접근 방식이다. 자바의 Array<? extends Object> 에 해당하지만 더 간단하다.
in을 이용해서 타입을 프로젝션할 수 있다.
```kotlin
fun fill(dest: Array<in String>, value: String) {
    // ...
}
```
Array<in String> 은 자바의 Array<? super String> 에 해당하며 CharSequence 의 배열이나 Object 의 배열을
fill() 함수에 전달할 수 있다.

### Star-projection
때때로 타입 인자에 대해 알지 못하지만 안전한 방법으로 인자를 사용하고 싶을 때가 있다. 여기서 안전한 방법은 제네릭 타입에 그런
프로젝션을 정의해서, 제네릭 타입의 모든 컨크리트 인스턴스가 그 프로젝션의 하위 타입이 되도록 하는 것이다.
코틀린은 이를 위해 스타-프로젝션(star-projection)이라 불리는 구문을 제공한다.
- Foo<out T> 에 대해, T 가 uppber bound TUpper 를 갖는 공변(covariant) 타입 파라미터면 Foo<*> 은 Foo<out
TUpper> 와 같다. 이는 T 를 몰라도 안전하게 Foo<*> 에서 TUpper 값을 읽을 수 있다는 것을 의미한다.
- Foo<in T> 에 대해, T 가 반공변(contravariant) 타입 파라미터면 Foo<*> 는 Foo<in Nothing> 와 같다. 이는 T 를 모
를 때 안전하게 Foo<*> 에 쓸 수 없다는 것을 의미한다.
- Foo<T> 에 대해, T 가 uppber bound TUpper 를 갖는 무공변(invariant) 타입 파라미터면, Foo<*> 는 값을 읽을 때는
Foo<out TUpper> 와 동일하고 값을 쓸 때는 Foo<in Nothing> 와 동일하다.

지네릭 타입이 여러 타입 파라미터를 가질 경우 각각 독립적으로 프로젝션할 수 있다. 예를 들어 interface Function<in T,
out U> 타입을 정의하면 다음의 스타-프로젝션을 생각할 수 있다.

- Function<*, String> 은 Function<in Nothing, String> 을 의미한다.
- Function<Int, *> 은 Function<Int, out Any?> 를 의미한다.
- Function<*, *> 은 Function<in Nothing, out Any?> 을 의미한다.
주의: 스타-프로젝션은 자바의 raw 타입과 매우 유사하지만 안전하다.

### Generic functions
클래스 뿐만이 아니라 함수도 타입파라미터를 가질 수 있다. 타입파라미터는 함수이름 전에 온다.
```kotlin
fun <T> singletonList(item: T): List<T> {
    // ...
}

fun <T> T.basicToString() : String {  // extension function
    // ...
}
```
제네릭 함수를 호출하기 위해서는, 호출 시 함수명 뒤에 타입 아규먼트를 명시해야 한다.
```kotlin
val l = singletonList<Int>(1)
```

### 제네릭 제약
주어진 타입 파라미터를 대체할 수 있는 모든 가능한 타입은 지네릭 제약(constraints)에 따라 제한된다.
가장 일반적인 제약은 자바의 extends 키워드에 해당하는 upper bound이다.
```kotlin
fun <T : Comparable<T>> sort(list: List<T>) {
  // ...
}
```
콜론 뒤에 지정한 타입이 upper bound이다. Comparable<T> 의 하위타입만 T 를 대체할 수 있다. 다음 예를 보자.
```kotlin
sort(listOf(1, 2, 3)) // OK. Int는 Comparable<Int>의 하위타입이다.
sort(listOf(HashMap<Int, String>())) // 에러: HashMap<Int, String>은 Comparable<HashMap<Int, String>>의 하위타입이 아니다.
```
uppber bound를 지정하지 않을 경우 기본 upper bound는 Any? 이다. 타입 브래킷 안에 오직 한 개의 upper bound만 지정할 수 있다.
동일 타입 파라미터에 대해 한 개 이상의 upper bound가 필요하면 별도의 where-절을 사용해야 한다.
```kotlin
fun <T> cloneWhenGreater(list: List<T>, threshold: T): List<T> where T : Comparable, T : Cloneable {
    return list.filter { it > threshold }.map { it.clone() }
}
```


