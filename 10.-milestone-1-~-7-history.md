```
milestone 은 7 로 종료 되었습니다.  
이후 작업 대상 및 이력은 release 에 기록 됩니다.
```

# milestone1 jwt 기반 회원 기능 개발

## goal

- jwt 기반 회원 기능 개발

## details

- [x] jwt 구현
    - [x] set spring security 
    - [x] accessToken 구현
- [x] 회원 구현
    - [x] in-memory 기반으로 구현 후 mysql 로 이관
    - [x] 회원가입, 회원로그인 api 구현
- [x] 인가 테스트 api 제공
    - [x] user, banker 권한이 필요한 api 구현

---
# milestone2 회원 고도화 & 반 개념 추가

## goal

- 하나의 회원은 복수개의 권한을 가질 수 있습니다.
- 모든 회원은 비밀번호를 초기화할 수 있습니다.
- 모든 회원은 반 정보를 가지고 있습니다.

## details

> ROLE 정의 - 아직 용돈계좌 기능이 없기에 권한만 구현 됩니다.
- ROLE_STUDENT 
    - 자신의 용돈계좌를 조회할 수 있습니다.
- ROLE_BANKER
    - 타인의 용돈계좌에 입출금할 수 있습니다.
- ROLE_TEACHER
    - 반을 생성할 수 있습니다.
    - 타인의 용돈계좌를 조회할 수 있습니다.
    - 타인의 용돈계좌에 입출금할 수 있습니다.

> 반
- 학교, 학년, 반, 출석번호의 조합은 unique 합니다.

---
# milestone3 용돈계좌 기능 구현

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

---
# milestone4 신용평가 모델 CRUD 구현

## goal

- 신용평가 모델의 초기 구현으로 crud 를 구현합니다.
- 신용평가 모델은 CREDIT_EVALUATOR 가 조작 합니다.

## details

### 신용평가 모델
- [x] CREDIT_EVALUATOR 권한 생성 및 부여
- [x] crud 구현
    - [x] 개인 회원 평가 api
    - [x] 이력 조회 api for CREDIT_EVALUATOR
- [x] validation
    - [x] 신용평가점수 범위는 0 to 100 입니다.

### 내 정보
- [x] 내 신용평가 이력 api
- [x] 내 계좌 목록 api

### 리팩토링
- [x] jpql 이 작동하지 않던 문제 해결

---

# milestone5 인프라 구성 & 리팩토링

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

---

# milestone6 베타 오픈

## goal

- 베타 오픈에 필요한 준비를 합니다.

## details

### 1. 기능 구현 & 리팩토링
> admin 기능
- [x] 회원가입 api

> api 개선
- [x] 계좌이력 조회시 소유회원, 실행회원 이름이 나오도록 수정

> 도메인 로직 추가 구현
- [x] 용돈계좌 출금시 0원 이하로 내려가지 않도록 구현

> 모니터링
- [x] slack 알림 구현
- [x] 500 exception 은 모두 알림 설정

> 리팩토링 
- [x] util, test api endpoint 개선

### 2. 초기 데이터 삽입
- [x] 1개 반 인원을 회원 가입

### 3. dev 인프라 구성
- [x] prod 와 동일하게 구성

---

# milestone7 v1.0.0 오픈

## goal

- 231009 에 v1.0.0 오픈을 합니다.

## details

### 1. 기능 구현 & 리팩토링

> 신용점수 초기화 api
- [x] 입력되는 기준 점수로 초기화 - 단일 회원

> 교사용 api
- [x] 용돈계좌 입출금 이력 조회
- [x] 신용평가 이력 조회