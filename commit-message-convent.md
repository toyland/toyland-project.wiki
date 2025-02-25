## Git Commit Message

기본 컨벤션

```
[티켓번호] 티켓명 또는 기능명

- 상세 내용 1
- 상세 내용 2
```

commit 상세 컨벤션

```
ex) #4 feat: application.yml 환경설정 추가 및 Auditing BaseEntity 생성

application.yml은 db 설정과 secret key 설정
BaseEntity를 상속해 생성, 수정, 삭제를 자동화 사용
- AuditorAwareImpl의 getCurrentAuditor 메서드는 Security 구성 후 수정
```

```
type

- feat : feature, 기능 개발
- fix : bug fix, 버그 수정
- refactor : refactoring, 코드 개선
- docs : documentations, 문서 작성
- test : when adding missing tests, 누락된 테스트를 추가할 때
- style : code formatting, add missing expresstion ...
- chore : 잡일 (maintain: 유지)

scope

type뒤에()안에 IssueNumber쓰기

subject

- 변경 사항에 대한 간결한 설명
- 명령형, 현제 시제를 이용한 마침표 없는 문장으로 구성

Body

- 변경 목적, 참조 근거와 이전 작업(AS-IS로 부터 TO-BE로 변경된)과의 구현 차이를 포함
- 일반적으로 글머리 기호(-, *)를 사용하여 표현
- 명령형, 현제 시제를 이용한 문장으로 구성

footer

- 주요 변경 사항에 대한 설명
- 작업 종료시, ‘Closes #{issue no}’를 이용하여 연관된 issue(ticket)에 대한 참조

```



