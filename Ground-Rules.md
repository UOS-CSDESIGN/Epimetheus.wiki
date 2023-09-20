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

# commit, PR, convention
github에서는 issue 안만들기
commit의 단위
구조적 기능 단위
jira smart commit
	Notes. 커밋 올리는 사람은 Jira 계정이랑 github 계정이 일치해야함
         . 물론 권한도 있어야함

comment :=
<ignored text> <ISSUE_KEY> <ignored text> #comment <comment>

ex. JIRA-32 #comment “input comment here”

time :=
		<ignored text> <ISSUE_KEY> <ignored text> #time <time value> <comment>
		<time value> := <value> w <value> d <value> h <value> m

		ex. JIRA-32 #time 1w 2d 4h 30m “comment input here”

transition :=
		<ignored text><ISSUE_KEY><ignored text> #<transition_name> <additional>
		<additional>:=#comment <comment>

		ex. JIRA-32 #close #comment “comment input there”
		
3. Sprint 회의
- spring 회의 (1~2h)
  - 수요일
- 회고, 세미나
  - 화요일
