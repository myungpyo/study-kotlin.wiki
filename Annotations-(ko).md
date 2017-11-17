## 어노테이션
### 어노테이션 정의
어노테이션은 코드에 메타데이터를 추가하는 수단이다. 어노테이션을 정의하기 위해서 **annotation** 지시자를 클래스명 앞에 두자.
```kotlin
annotation class Fancy
```
어노테이션의 부가적인 속성들은 메타 어노테이션을 어노테이션 클래스에 어노테이션 형식으로 추가함으로써 할 수 있다.
- @Target 은 이 어노테이션이 적용될 수 잇는 대상 엘리먼트의 종류를 명시한다. (클래스, 함수, 속성, 표현식 등)
- @Retention 은 어노테이션이 컴파일된 클래스 파일에 쓰여질지 그리고 실행시간에 리플렉션을 통해 보여질지 등을 설정한다. (기본적으로 둘다 적용된다.)
- @Repeatable 은 하나으 엘리먼트에 이 어노테이션이 다중으로 적용될 수 있는지 여부를 나타낸다.
- @MustBeDocumented 는 어노테이션이 퍼블릭 API 의 한 부분이며 생성된 API 문서의 클래스나 메서드 설명에 포함되어 있어야 함을 나타낸다.
```kotlin
@Target(AnnotationTarget.CLASS, AnnotationTarget.FUNCTION,
        AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.EXPRESSION)
@Retention(AnnotationRetention.SOURCE)
@MustBeDocumented
annotation class Fancy
```