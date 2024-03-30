HobbyLoop는 [Kotlin Convention](https://kotlinlang.org/docs/coding-conventions.html#source-file-names)을 최대한 지향하려고 노력합니다.
<br>

# Source code organization
### Source file
- 파일명은 Upper Camel Case로 작성한다.
- 파일명으로 어떤 코드인지 서술되어야 합니다. ex) Util, Extensions ..
- 한 파일에 여러 Class와 Interface 존재는 연관성이 있는 경우에만 포함합니다.
<br>

### Class layout
클래스 내부는 다음과 같은 순서가 유지되도록 합니다.
1. 프로퍼티 선언 및 초기화 블록
2. 보조 생성자
3. 함수 
4. Companion Object
5. 중첩 클래스 (내부에서 사용하면 해당 코드 옆, 외부에서만 사용할 의도라면 최하단)
<br>

### Interface implementation layout
인터페이스 내 정의된 멤버와 메소드는 구현체에서도 순서 유지되도록 합니다.

<br>

### Overload layout
함수 오버로드 시 한곳에 작성해둡니다.

<br>

# Naming rules
### Package
- 모두 소문자를 유지하고 underscore(_)는 사용하지 않는다. 
- ex) org.example.project(o), org.example_project(x)
<br>

### Class & Object
- Upper Camel Case를 사용합니다.
```kotlin
open class DeclarationProcess { /*..*/ }

object EmptyDeclarationProcessor : DeclarationProcessor() { /*..*/ }
```
<br>

### Function & Local Variable
- 처음은 소문자, 이후 Camel Case를 사용하고 underscore(_)는 사용하지 않는다.
```kotlin
fun processDeclarations() { /*..*/ } // function
var declarationCount = 1 // local variable
```
<br>

### Property
> 상수, 변경할 수 없으면서 get() 메소드도 정의되어 있지 않은 객체
- 모두 대문자를 사용하고 underscore(_)도 사용가능하다.
```kotlin
const val MAX_COUNT = 8
val USER_NAME_FIELD = "UseName" // 한번 정의된 후 변경 불가, get() 메소드도 정의되어 있지 않음
```
<br>

> 변경 가능한 데이터
- 처음에 소문자를 사용하고 그 이후 Camel Case 사용
```kotlin
val mutableCollection: MutableSet<String> = HashSet()
```
<br>

> 단일 객체에 대한 참조 데이터
- object와 동일하게 Upper Camel Case
```kotlin
val PersonComparator : Comparator<Person> = /*..*/
```
<br>

### Backing properties
- private property : underscore 포함
- public property : underscore 미포함
```kotlin
class C{
    private val _elementList = mutableListOf<Element>()

    val elementList: List<Element>
         get() = _elementList
}
```
<br>
추가적으로 궁금할 경우 하이퍼링크된 상단 제목인 Kotlin Convention을 클릭하셔서 보시면 됩니다.