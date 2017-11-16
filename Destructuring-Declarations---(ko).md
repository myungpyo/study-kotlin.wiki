### Destructuring Declarations
가끔 어떤 오브젝트를 다수의 변수화 하는 것이 더 편리한 경우가 있다. 예를 들면:
```kotlin
val (name, age) = person
```

이 문법은 **destructuring declaration** 이라고 불린다. destructuring declaration 은 한번에 다수의 변수를 생성한다. 우리는 위에서 두개의 새로운 변수 `name` 과 `age`를 정의 했고, 그것들을 각각 독립적으로 사용했다.
```kotlin
println(name)
println(age)
```

destructuring declaration 은 다음과 같은 코드로 컴파일 된다.
```kotlin
val name = person.component1()
val age = person.component2()
```

