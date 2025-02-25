## 문제
**POST / API 호출 시 에러. 에러 로그 없이 쿼리만 보내고 멈춤 상태로 403에러만 띄움.**

## 해결하려 접근한 방법
### 1. 디버깅
`Qna result = saveQna(qnaRequestDto, store);
 return result;`
로 saveQna에서 result 값이 무사히 받아와지는 것 확인하였으나 return 에서 넘기지 못함.

**return null; 로 바꾸어 디버깅 하니 result값의 문제가 아니라 return 자체가 안되고 있었음.**

### 2. 팀원들과 논의
별다른 에러로그 없이 'AOPUtils'의 exception으로 빠진다고 하자
프록시 객체 문제라는 의견이 있어 관련하여 찾아 보았음.

## 원인
### * @Transactional과 반환 타입의 관계
@Transactional은 트랜잭션이 종료될 때 변경된 엔티티를 데이터베이스에 반영.
그런데 트랜잭션이 끝나는 시점에 엔티티를 어떻게 반환하는지가 매우 중요.
@Transactional이 적용된 메서드는 트랜잭션이 종료되는 시점에 데이터를 DB에 반영.
반환된 Qna엔티티는 프록시 객체일 가능성이 있음.(실제 Qna에 Store가 lazy로 설정되어있었음)

### * LAZY 로딩과 직렬화 문제
LAZY 로딩을 설정한 Qna 엔티티의 연관 엔티티(Store)를 컨트롤러에서 바로 반환하면 Hibernate 프록시 객체(store)를 가지고 있는데
프록시 객체는 실제 데이터를 가지지 않기 때문에 직렬화할 수 없어 예외가 발생.

## 해결방법
### DTO패턴 사용
DTO를 사용하여 직렬화가 필요한 필드만 포함하여 반환하도록 함.