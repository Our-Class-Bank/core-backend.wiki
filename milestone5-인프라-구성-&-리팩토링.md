## goal

- aws 인프라를 구성합니다.
- 누락된 api 를 구현합니다.

## details

### 1. 인프라 구성 with lightsail

[인프라 구성 정보](https://github.com/Our-Class-Bank/core-backend/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%B8%ED%8C%85-%EC%A0%95%EB%B3%B4)
> instance
- [x] Ubuntu, 2 GB RAM, 2 vCPUs
- [x] elastic ip
> rdb
- [x] MySQL database (8.0.34), 1 GB RAM, 2 vCPUs
- [x] 계정 분리
    - root - grant all
    - application - grant select, insert, update, delete
    - monitor - grant select
> monitoring
- [x] 서버에 file 로 저장

> optional
- [ ] ssl

### 2. 기능 구현
> 신용평가
- [x] ROLE_CREDIT_EVALUATOR 가 실행한 신용평가 목록 api

> 같은 반
- [x] 현재 신용평가 점수 조회 api

### 3. 리팩토링
> 회원
- [x] 비밀번호 초기화 api 개선

> 내 정보
- [x]  용돈계좌 입출금 기록 조회 by student api -> 내 계좌 입출금 이력 조회 api
- [x]  내 계좌 목록 조회 api 병합 -> 내 정보 조회 api

> 같은 반
- [x] 전체 조회 - 같은 반 api -> 회원 전체 조회 api

> 육각형 아키텍처 구조로 개선
- [x] usecase, service 구조 구현

> 기타
- [x] 인증/인가 에러 발생시 상세 내용 응답
- [x] 에러 발생시 traceId 를 응답
