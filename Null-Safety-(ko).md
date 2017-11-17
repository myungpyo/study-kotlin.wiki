## Null 안정성
### Nullable 타입들과 Non-Null 타입들
Kotlin 의 타입 시스템은 코드에서 Null 참조의 위험을 제거하는데 목표를 둔다. ([The Billon Dollar Mistake](https://en.wikipedia.org/wiki/Tony_Hoare#Apologies_and_retractions) 로 알려짐)

Java 를 포함한 많은 프로그래밍 언어들에서 가장 일반적인 위험요소는 null 참조 멤버에 접근함으로써 null 참조 예외에 봉착하는 것이다. Java 에서 이는 `NullPointerException` 혹은 간단히 말해서 NPE 라고 불린다.

Kotlin 의 타입 시스템은 우리 코드에서 `NullPointerException` 을 제거하는데 목표를 둔다. NPE 를 발생시킬 수 있는 몇 안되는 유형은 아래와 같은 것이다.
- `throw NullPointerException()` 의 명시적인 호출
- 아래 설명 한 `!!` 연산자의 사용