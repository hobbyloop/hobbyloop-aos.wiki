HobbyLoop는 첫 출시 전까지는 [Github flow를 따르고 이후부터는 Git flow 또는 Gitlab flow](https://ujuc.github.io/2015/12/16/git-flow-github-flow-gitlab-flow/)로 변경할 예정입니다.

# Commit 규칙
- 하나의 커밋에는 한 단위의 작업
- 한 작업을 여러 번의 커밋으로 나눠서 하지 않습니다.
- 여러 작업을 하나의 커밋으로 포함하지 않습니다.
<br>

### Commit Message
- 커밋 메세지는 어떤 작업이 이뤄졌는지 명시적으로 작성합니다.
```bash
[Type] [ISSUE_NUMBER] : Subject

Body (optional)

Footer (optional)
```
#### Type

|Type|Description|
|:---|:---|
|``feat``|새로운 기능 추가|
|``fix``|버그 수정|
|``docs``|문서 수정|
|``style``|공백, 세미콜론 등 스타일 수정|
|``refactor``|코드 리팩토링|
|``perf``|성능 개선|
|``test``|테스트 추가|
|``build``|빌드 과정|
|``res``|리소스 추가|
|``chore``|기타|

#### Subject
- 커밋의 작업 내용 간략히 설명

#### Body
- 커밋의 작업 내용을 길게 설명 필요 시 작성
- Subject로 표현하기 모호할 때는 Body로 표현

#### Footer
- PR 요청 전 마지막 커밋일 경우에 이슈 번호 표기

#### Examples
```bash
[feat] : hobbyloop 회원가입 기능 개발

회원가입 기능 개발
- 카카오 로그인 연동
- 구글 로그인 연동

Closes #125
```
<br>

### Commit 취소
- reset : 원하시는 시점으로 돌아간 뒤 이후 내역들을 지움. soft, mixed, hard에 따라 취소된 코드의 상태가 달라짐.
- revert : 되돌리기 원하는 시점의 커밋을 거꾸로 실행, 거꾸로 실행한 이력도 커밋 내역으로 남음.

![image](https://user-images.githubusercontent.com/34837583/225057768-56a47f84-88cc-47a2-a7d0-bad6ee533480.png)

``Hobbyloop에서는 히스토리 관리를 위해 reset은 사용하지 않고 revert만 사용합니다.``

<br><br>

# Branch
### Branch 종류
1. master : 배포 가능한 상태만 관리하는 브랜치, Github Actions + Firebase App Distribution 자동화 예정
2. develop : 다음 출시 버전을 개발하는 브랜치, 모든 feature 브랜치는 해당 develop에 병합
3. feat(feature) : 기능 개발하는 브랜치, 팀원은 각자의 업무를 개발할 때 해당 브랜치 생성

<br>

### Branch 생성 네이밍 규칙
> ``<Type>/<화면>_<기능>(optional)``
- feature은 축약된 형태로 ``feat``으로만 사용합니다. 
- ``feat/kakao_login``, ``feat/splash``, ``feat/home_appbar``

<br>

### Branch 병합 방법
- Merge : feature 브랜치에서의 커밋 내용은 가져오지 않고 코드만 병합, Branch 이력이 중요할 때 사용
- Rebase : 모든 커밋 내용을 가져와서 병합, 히스토리 깔끔하게 한 줄로 병합 가능
 
![image](https://user-images.githubusercontent.com/34837583/224947985-311af0f9-d3b0-4329-9860-dfadda0fd3e9.png)

``Hobbyloop에서는 브랜치 이력 관리에 초점을 맞추기 위해 Merge만 사용합니다.``

<br>

# Pull Request
- ``Hobbyloop는 신규 기능 개발 시 develop 브랜치에서 feature 브랜치 생성 후 개발 완료되면 Pull Request 보내어 Merge 합니다.``
- ``또한 모든 PR은 이슈 기준으로 작업 후 요청합니다.``
```bash
제목 : [ISSUE_TYPE][ISSUE_NUMBER] [ISSUE_TITLE]

내용
작업 내용 

세부 작업 내용

화면

Close Issue
close [ISSUE_NUMBER]
```

### Examples
[Feat][2] 로그인 연동 기능
```bash 
로그인 연동 기능

- [x] 카카오 로그인 연동
- [x] 구글 로그인 연동

화면
이미지 첨부
```

<br>

# Tag Versioning
- Hobbyloop는 [Semantic Versioning](https://semver.org/)을 준수합니다.
- main 브랜치에 머지 시에 ``tag``를 추가합니다.
