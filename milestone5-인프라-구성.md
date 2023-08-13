## goal

- aws 인프라를 구성합니다.
- 누락된 api 를 구현합니다.

## details

> 인프라 구성 with lightsail

[인프라 구성 정보](https://github.com/Our-Class-Bank/core-backend/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%B8%ED%8C%85-%EC%A0%95%EB%B3%B4)
- [x] instance
    - Ubuntu, 2 GB RAM, 2 vCPUs
    - [x] elastic ip
- [x] rdb
    - MySQL database (8.0.34), 1 GB RAM, 2 vCPUs
    - [x] 계정 분리
        - root - grant all
        - application - grant select, insert, update, delete
        - monitor - grant select
- monitoring
    - [x] 서버에 file 로 저장
- [ ] ssl

> 기능 구현
- 신용평가
    - [ ] ROLE_CREDIT_EVALUATOR 가 실행한 신용평가 목록 api
    - [ ] 같은 반 현재 신용평가 점수 조회 api

> 리팩토링
- 회원
    - [x] 비밀번호 초기화 api 개선
- [x] 인증/인가 에러 발생시 상세 내용 응답
- [x] 에러 발생시 traceId 를 응답
- 내 정보 tag 로 관련 기능 응집
    - [x] 용돈계좌 입출금 기록 조회 by student api 를 내 계좌 입출금 이력 api 로 이관
