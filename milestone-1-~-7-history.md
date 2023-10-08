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