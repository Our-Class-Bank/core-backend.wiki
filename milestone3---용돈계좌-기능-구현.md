## goal

- 용돈계좌 기능 구현
- banker 는 용돈계좌를 조작할 수 있다.

## details

- [x] 계좌 설계
    - immutable 로 설계하며 용돈 type 을 구분한다.
    - 용돈계좌 입출금 기록 구분
        - 수입: 월급, 상금, 기타
        - 지출: 마켓, 벌금, 기타
- TEACHER api
    - [x] 모든 api 접근 가능
- STUDENT api
    - [x] 내 용돈계좌 입출금 기록 조회
- BANKER api    
    - [x] 같은 반 회원 목록 조회
    - [x] 용돈계좌입금 
    - [x] 용돈계좌출금 
    - [x] BANKER 가 수행한 용돈계좌 입출금 기록 조회 
- enum api
    - [x] 용돈계좌 입출금 기록 구분