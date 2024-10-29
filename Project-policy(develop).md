# **브랜치 전략**

기본적으로,  Github Flow를 따릅니다. (develop 브랜치를 곁드린….)

# Step

1. 이슈를 등록한다.(자신이 해야 할 작업)
    - 이슈 제목 형식 : `<task-type> : description`
    - 이슈를 등록할 때 project 연동을 시켜주세요.
2. 이슈에 맞은 브랜치를 생성합니다.
    - 브랜치 명 형식 : <task-type> -# <issue-number>
    - ex) bug-#190
3. 브랜치에서 작업하고 develop 브랜치로 PR 을 날립니다.
    - develop 브랜치는 개발서버와 연결된 브랜치입니다.
4. develop 브랜치에서 main 브랜치로 PR을 날립니다.
    - main 브랜치는 운영서버와 연결된 브랜치입니다.

# **PR Guide**

기본적으로 Create Merge Commit으로 진행

Merge Commit 명은 아래와 같이 설정합니다.

**`<task-type>: <PR-title>(<#PR-number>)`**

Merge Commit 예시)

feat: 로그인 페이지 화면 구현 (#25)

# 커밋 컨벤션

- feat : 새로운 기능 추가
- fix : 버그 수정
- docs : 문서의 수정
- style : 코드 수정 없이 들여쓰기, 세미콜론 등 코드 스타일만 변경
- refactor : 코드 리팩토링
- test : test 코드 관련
- chore : 설정 변경 및 새로운 라이브러리 설치 등