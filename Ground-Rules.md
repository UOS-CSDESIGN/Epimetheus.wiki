# Branch 전략
- Main branch
  - 기능별 로 구현후 main branch에 pull request
- merge 시 conflict 날 때 버전이 안맞을 수 있음
- 버전 호환을 위해 최대한 main branch는 안건드리는 방향으로 전략 수립
- conflict를 피하기 위해 Branch 전략을 세운다
  - Branch 전략의 핵심
    - 개발을 진행하는 Branch와 배포하는 Branch를 분리해서 실제 상용중인 서비스에 영향을 주지 않을 수 있게 만들어줌

# 우리의 Branch 전략
1. 브랜치 각 이슈별 브랜치명
  - [파트]-[기능타입]/[기능명]
  - 파트
    - ai
    - be
    - fe
  - 기능 타입
    - feat
    - hotfix
    - bugfix
    - test
    - refac
    - etc
  - 기능명
2. 브랜치 생성 기준을 어디까지?
- Jira의 TASK
  - Task의 단위는?
    - 기능
    - SubTask
3. 브랜치 merge 전략 종류
- dev에서는 squash&merge or rebase
- release는 squash&merge
- hotfix는 merge

# Commit Convention
- github에서는 issue 안만들기
- commit의 단위
- 구조적 기능 단위
- JIRA SMART COMMIT
  - 커밋 올리는 사람은 Jira 계정이랑 github 계정이 일치해야함
  - 권한도 있어야함

### Commit Message Rule
규칙 : [Task Number] [#Transition Name] #comment "Comment Message" </br>
`ex) JIRA-32 #FEAT #comment "기능 추가"`

- Task Number는 Jira에 있는 Task 번호
  - ex) JIRA-32

- Transition Name은 workflow를 일으키는 명령어
  - FEAT: `Ready -> In Progress` | `In Progress -> In Progress` | `Test -> In Progress` 상태 전이 시
  - TEST: `In Progress -> Test` | `Test -> Test` 상태 전이 시
  - BUG FIX: `In Progress -> In Progress` | `Test -> In Progress` 상태 전이 시
  - DOCS: `Ready -> Done` 상태 전이 시
  - HOTFIX: `Ready -> Hot Fix` | `Done -> Hot Fix` 상태 전이 시

### 주의사항
- Task의 상태는 현재까지 완료한 상태
  => ex) Feat을 진행했다면 In Progress 상태가 된 것임 

#### 기타
time :=
		<ignored text> <ISSUE_KEY> <ignored text> #time <time value> <comment>
		<time value> := <value> w <value> d <value> h <value> m

		ex. JIRA-32 #time 1w 2d 4h 30m “comment input here”

transition :=
		<ignored text><ISSUE_KEY><ignored text> #<transition_name> <additional>
		<additional>:=#comment <comment>

		ex. JIRA-32 #close #comment “comment input there”


# Pull Request 전략
### Merge 전략
- feat등 생성한 브랜치에서 dev로 보낼 때 : Rebase
- dev에서 main으로 보낼 때 : Squash & Merge
  - 이때 PR은 `URL + &template=main_merge_template.md`를 붙여 template을 호출할 수 있음
- main등 다른 브랜치에서 pull 해올 때 : Merge

### Review
- 어떤 개선사항이나 오류를 발견한 경우 : 해당 라인에 Hover하면 생기는 [+] 버튼을 눌러 comment 작성 후 Add Review 클릭
- 코드에 관련하여 궁금한 사항이 있는 경우 : 해당 라인에 comment작성 후 Add a single comment 클릭
- 리뷰어는 기존 Rule에 따라 자동 배정됨

### 기타사항
- main에 바로 commit은 가능하지만, dev에서는 불가능하다.
- main에 한 수정사항을 dev로 가져오는 건 불가능하다. 하지만 각 파트 admin으로 지정한 (tank3a, CsLsj, jackine08)은 가능하므로 요청하여 해결하도록 한다.
- 로컬에서 dev를 직접 수정하는건 불가능하다(어짜피 push 안됨)
- main으로 merge하는 pr은 reviewer가 필요하지 않다.
		
# 기타 Rules
### Sprint 회의
- spring 회의 (1~2h)
  - 수요일
- 회고, 세미나
  - 화요일
