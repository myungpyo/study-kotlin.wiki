## 패키지
소스파일은 패키지 정의로 시작될 수 있다.
```kotlin
package foo.bar

fun baz() {}

class Goo {}

// ...
```

모든 파일 내의 내용들(클래스들이나 함수들)은 정의된 패키지에 포함된다. 그러므로 위의 예제에서는 `baz()` 함수의 전체 이름은 `foo.bar.baz` 이고 `Goo` 클래스의 전체 이름은 `foo.bar.Goo` 이다.

만약 패키지가 정의되지 않으면, 해당 파일은 이름이 없는 `default` 패키지에 속하게 된다.

### Default Imports
Kotlin 파일에는 많은 수의 패키지들이 기본으로 임포트 된다.
- kotlin.*
- kotlin.annotation.*
- kotlin.collections.*
- kotlin.comparisons.* (since 1.1)
- kotlin.io.*
- kotlin.ranges.*
- kotlin.sequences.*
- kotlin.text.*

아래는 대상 플랫폼에 따라 임포트 됨:
- JVM
  - java.lang.*
  - kotlin.jvm.*
- JS
  - kotlin.js.*

### Imports
default imports 를 제외하고 각각의 파일은 그 자신의 import 선언을 포함한다. import 문법은 grammer 에 정의 되어 있다.

우리는 단순 이름으로 임포트 할 수도 있고
```kotlin
import foo.Bar // Bar is now accessible without qualification
```
특정 범위의 모든 접근 가능한 항목들을 가져올 수도 있다 (패키지, 클래스, 오브젝트 등):
```kotlin
import foo.* // everything in 'foo' becomes accessible
```
만약 이름 충돌이 발생할 경우에 우리는 `as` 키워드를 사용해서 충돌한 항목의 로컬 이름을 지정하여 모호함을 유발하는 충돌을 해결할 수 있다.
```kotlin
import foo.Bar // Bar is accessible
import bar.Bar as bBar // bBar stands for 'bar.Bar'
```

`import` 키워드는 클래스들을 가져오는 것으로만 제약되지 않으며 다른 정의들을 가져오기 위해 사용될 수도 있다.
- 최상위 레벨 함수 및 속성
- object declarations 안에 정의 된 함수 및 속성
- 열거형 상수 (enum constants)

Java 와 다르게 Kotlin 은 별도의 `import static` 문법을 가지고 있지 않다. 이런 정의 들은 모두 일반적인 import 키워드를 통해 임포트 된다.

### 최상위 레벨 정의의 가시성
만약 최상위 정의가 private 로 정의되어 있으면, 그것은 그것이 정의 된 파일에서 private 이다. (Visibility Modifiers 참고)