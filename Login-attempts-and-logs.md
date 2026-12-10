# 로그인 시도와 인증 로그

[소셜 로그인 API (#12)](https://github.com/Team-Proov/Proov-Server/pull/12)는 앱이 보낸 ID 토큰을 검증한다. 열린 [PR #15](https://github.com/Team-Proov/Proov-Server/pull/15)에서는 로그인 시작 API를 추가해 로그인 시도와 ID 토큰의 nonce를 대조하고 인증 처리 결과를 기록한다. 검증 요구사항은 [이슈 #5](https://github.com/Team-Proov/Proov-Server/issues/5)에 정리되어 있다.

로그인 시작은 #15의 `POST /api/v1/auth/login/start`에서 처리한다. 아래 가입 단계는 #40 반영 후 앱이 사용할 `POST /api/v1/users`를 기준으로 한다. 현재 `develop`의 `POST /api/v1/auth/sign-up`과 `POST /api/v1/auth/signup`도 #40에서 호환 경로로 유지한다. [로그인 시작 #15](https://github.com/Team-Proov/Proov-Server/pull/15), [회원가입 경로 #40](https://github.com/Team-Proov/Proov-Server/pull/40)

## nonce를 붙이는 순서

nonce는 이번 로그인 요청을 구분하는 난수다. 서명이 유효한 예전 ID 토큰을 다시 제출하는 것과 이번 로그인 결과를 구분하기 위해 사용한다.

```mermaid
sequenceDiagram
    participant App as Proov 앱
    participant Social as 소셜 로그인 제공자
    participant API as Proov 백엔드
    participant DB as PostgreSQL

    App->>API: POST /api/v1/auth/login/start, provider
    API->>DB: loginToken 해시와 nonce 해시, 만료 시각 저장
    API-->>App: loginToken, nonce, expiresAt
    App->>Social: SDK 로그인 요청에 nonce 포함
    Social-->>App: nonce가 들어간 ID 토큰
    App->>API: POST /api/v1/auth/login
    Note over App,API: provider, idToken, loginToken
    API->>DB: 아직 사용하지 않은 로그인 시도 조회
    API->>API: ID 토큰 서명과 필수 클레임 검증
    API->>API: 검증된 nonce의 해시를 저장값과 비교
    API->>DB: 기존 회원인지 확인
    alt 기존 회원
        API->>DB: 로그인 시도를 한 번만 사용 처리하고 커밋
        API-->>App: 로그인 토큰
    else 신규 계정
        API-->>App: isCompletedSignUp=false만 반환
        App->>API: POST /api/v1/users, 원본 ID 토큰과 loginToken, 닉네임
        API->>API: 원본 ID 토큰과 같은 시도의 nonce 재검증
        API->>DB: 시도 사용 처리와 회원 INSERT를 같은 트랜잭션으로 처리
        API->>DB: 토큰 발급까지 성공하면 커밋
        API-->>App: 201 로그인 토큰
    end
```

앱이 nonce를 SDK에 전달해야 제공자가 ID 토큰에 넣어준다. 서버는 앱이 본문에 임의로 적은 nonce가 아니라 서명 검증을 마친 ID 토큰의 값을 대조한다. 반환한 nonce를 그대로 전달하고 한 번 더 해시하지 않는 계약이다. 실제 Android와 iOS SDK에서 이 값이 그대로 돌아오는지는 별도 연동 검증이 필요하다.

loginToken과 nonce는 서로 다른 난수이며 기본 유효기간은 5분이다. loginToken은 DB의 로그인 시도를 찾는 데 쓰고 nonce는 소셜 ID 토큰과 연결하는 데 쓴다. DB에는 원문 대신 SHA-256 해시를 저장한다.

외부 공개키 조회 중에는 DB 트랜잭션을 열어두지 않는다. 검증 후 조건부 UPDATE로 한 요청만 사용 처리한다. 기존 회원은 별도 트랜잭션에서 소비를 커밋하므로 이후 실패해도 되살리지 않는다. 신규 계정은 회원가입 때까지 시도를 유지하고 회원 저장과 같은 트랜잭션에서 소비한다. 닉네임 검증이나 저장 실패로 롤백되면 시도 소비도 롤백된다. 별도 가입 JWT나 가입 토큰 해시는 없다.

이 저장소는 Redis가 아니라 PostgreSQL이다. 별도 캐시 장애 지점을 추가하지 않는 대신 발급과 소비에 DB 작업이 생긴다. 연결 장애는 503으로 응답하고 검증을 생략하지 않는다. 만료 데이터는 인덱스와 SKIP LOCKED로 최대 1,000건씩 정리한다.

## 로그는 어디에 남기나

소셜 로그인 API, 회원가입 API, 토큰 재발급 API와 로그아웃 API의 성공을 서비스 트랜잭션이 끝난 뒤 기록한다. 로그아웃의 성공은 요청 처리를 마쳤다는 뜻이다. 이미 폐기됐거나 저장소에 없는 Refresh Token도 같은 200을 반환하므로 이 로그만으로 세션이 새로 폐기됐는지는 알 수 없다. 회원탈퇴 API의 성공 로그는 PR #16에서 추가된다. 이벤트 이름과 결과, 필요한 제공자 정보만 남기고 회원 IDX와 소셜 ID는 제외했다. 실패는 공통 예외 응답을 만드는 경계에서 한 번 기록한다.

| 남기는 값 | 용도 |
| --- | --- |
| event.action | 로그인 성공과 요청 실패 구분 |
| error.code, HTTP 상태 | 오류별 검색 |
| HTTP 메서드와 매핑 경로 | 실패한 API 확인 |
| traceId와 spanId | 같은 요청의 서버와 외부 호출 연결 |
| 예외 타입과 스택 프레임 | 서버 오류의 발생 위치 확인 |

ID 토큰, Access Token, loginToken과 nonce 원문은 기록하지 않는다. 요청 본문과 쿼리, 원본 예외 메시지도 제외한다. Hibernate의 DB 오류 상세 메시지와 SQL 바인딩값 로그도 꺼서 제약 위반에 저장값이 노출되지 않게 한다. 중첩 예외 메시지에 외부 응답이나 비밀값이 들어갈 수 있어 서버 오류에서도 타입과 프레임만 복사한다.

기존 ECS JSON 로그와 Micrometer 추적을 사용한다. 공개키 요청은 Boot가 구성한 클라이언트로 trace를 이어간다. 새 로그 수집 서버를 추가한 것은 아니다.

## 검증 범위

기존 검증 기록에는 로그인 시작 API와 nonce 검증에 대한 API 테스트 18개가 포함되어 있다. 실제 PostgreSQL과 JWT 검증기를 사용하고 제공자 HTTP 응답만 목업으로 대체했다. nonce 누락과 불일치, 잘못된 타입, 만료와 검증 중 만료, 재사용과 동시 제출을 확인했다. 401과 503 응답 로그에 토큰이나 외부 비밀 메시지가 없는지도 확인했다.

모바일 SDK와 실계정 로그인을 검증한 결과는 아니다. 공개 발급 API의 요청 제한과 운영 모니터링도 배포 전 점검해야 한다.

### 코드

- [로그인 시도 발급과 사용 처리](https://github.com/Team-Proov/Proov-Server/blob/efc4e06c9b383f45bfe619a8f0114e0bc640d78c/src/main/kotlin/proov/domain/auth/service/LoginChallengeService.kt)
- [소셜 토큰의 nonce 대조](https://github.com/Team-Proov/Proov-Server/blob/efc4e06c9b383f45bfe619a8f0114e0bc640d78c/src/main/kotlin/proov/domain/auth/oidc/SocialTokenVerifier.kt)
- [공통 실패 로그](https://github.com/Team-Proov/Proov-Server/blob/efc4e06c9b383f45bfe619a8f0114e0bc640d78c/src/main/kotlin/proov/global/exception/GlobalExceptionHandler.kt)
