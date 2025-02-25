## 문제 
org.springframework.data.mapping.PropertyReferenceException: No property '' found for type ‘’ 에러 발생으로 서버 실행이 안 됨

## 해결하려 접근한 방법 
패키지 구조 변경과 추상화와 구현에 대해 재정립

## 해결 방법
구현체와 인터페이스를 분리해 패키지를 구성하고 이전 Custom을 직접 사용해 쿼리를 진행하던 부분을 다시 JpaRepository를 상속 받는 리포지토리를 사용하게끔 해서 해결