# Proov 서버

[iOS 화면별 조회 API](https://github.com/Team-Proov/Proov-Server/wiki/iOS-screen-queries)에서 앱 화면별 경로, 응답에 담긴 값과 구현 PR을 확인할 수 있다.

## 로그인과 회원 관리

`develop`에는 소셜 로그인과 JWT 인증, 회원가입과 내 프로필 조회, 토큰 재발급과 로그아웃이 반영되어 있다. [소셜 로그인 #12](https://github.com/Team-Proov/Proov-Server/pull/12), [회원가입과 내 프로필 조회 #13](https://github.com/Team-Proov/Proov-Server/pull/13), [토큰 재발급과 로그아웃 #14](https://github.com/Team-Proov/Proov-Server/pull/14)

다음 변경은 열린 PR에서 검토한다.

- [로그인 시작 API와 nonce 검증 및 인증 로그 (#15)](https://github.com/Team-Proov/Proov-Server/pull/15)
- [회원탈퇴 API와 소셜 연결 해제 (#16)](https://github.com/Team-Proov/Proov-Server/pull/16)
- [모임과 공약 및 실천 인증 도메인 엔티티 설계 (#17)](https://github.com/Team-Proov/Proov-Server/pull/17)
- [모임 생성 API, 초대 코드 조회 API 및 모임 가입 API (#18)](https://github.com/Team-Proov/Proov-Server/pull/18)

아래 흐름도는 로그인 시작과 nonce 검증(#15), 회원탈퇴와 소셜 연결 해제(#16), 탈퇴 시 모임 참여 해제(#18)를 포함한다. 가입 흐름도는 #40에서 추가한 앱 경로와 컨트롤러를 기준으로 한다. [회원가입 경로 변경 #40](https://github.com/Team-Proov/Proov-Server/pull/40)

- [기본 로그인과 JWT, JWK, TokenDto 예시](https://github.com/Team-Proov/Proov-Server/wiki/Social-login-flow)
- [401과 403 처리](https://github.com/Team-Proov/Proov-Server/wiki/Authentication-errors)
- [로그인 시도와 인증 로그](https://github.com/Team-Proov/Proov-Server/wiki/Login-attempts-and-logs)

## 소셜 로그인에 사용하는 토큰

앱은 소셜 SDK에서 받은 ID 토큰을 Proov에 보낸다. 서버는 제공자의 공개키로 서명을 검증하고 발급자(`iss`), 대상 앱(`aud`), 만료 시각(`exp`), 사용자 식별자(`sub`)를 확인한다. 제공자의 Access Token은 해당 제공자 API에 접근할 때 쓰고, Proov API에는 로그인 뒤 서버가 발급한 Access JWT를 보낸다. 공개키 선택과 토큰 예시는 [기본 소셜 로그인](https://github.com/Team-Proov/Proov-Server/wiki/Social-login-flow)에 있다.

## 로그인 시작 API와 소셜 로그인 API

1. 앱이 `POST /api/v1/auth/login/start`에 provider를 보낸다.
2. 서버가 loginToken, nonce, expiresAt을 돌려준다. 기본 5분간 유효하다.
3. 앱이 받은 nonce를 소셜 SDK의 로그인 요청에 그대로 넣는다. SDK는 로그인 화면 호출과 결과 수신을 돕는 도구다.
4. 사용자가 제공자 화면에서 로그인하면 SDK가 ID 토큰을 앱에 전달한다.
5. 앱이 provider, idToken, loginToken을 Proov에 보낸다. #16 반영 후 Apple은 authorizationCode도 보낸다.

```http
POST /api/v1/auth/login
Content-Type: application/json
```

```json
{
  "provider": "KAKAO",
  "idToken": "<provider-id-token>",
  "loginToken": "<login-token>"
}
```

provider는 APPLE, KAKAO, GOOGLE이며 대소문자를 구분하지 않는다. SDK가 Proov API까지 대신 호출하지는 않는다. 앱에서 위 요청을 구현해야 한다. 로그인 시작과 loginToken은 PR #15 반영 후 사용한다.

## 서버가 받았을 때

```mermaid
flowchart TD
    app["앱: provider, idToken, loginToken 제출"] --> controller["Security 필터 → DispatcherServlet → AuthController"]
    controller --> facade["AuthFacade: 로그인 시도 조회 후 소셜 토큰 검증"]
    facade --> verifier["SocialTokenVerifier → JwtDecoder: 서명, 발급자, Client ID, 만료와 nonce 확인"]
    provider["OidcProvider: 공개키 URL과 발급자. OAuthProperties: 우리 Client ID"] -.-> verifier
    verifier --> account["VerifiedSocialAccount: 검증한 provider, socialId, clientId. 메모리 전용"]
    account --> identity["AuthFacade → SignUpIdentity: 회원 처리에 필요한 계정 정보. 메모리 전용"]
    identity --> registered{"AuthService: 기존 회원인가?"}
    registered -->|"아니요"| pending["isCompletedSignUp=false만 반환. User와 가입 토큰을 만들지 않음"]
    pending --> profile["앱: 원본 소셜 인증 정보를 보관하고 닉네임 입력"]
    registered -->|"예"| consume["로그인 시도 사용 처리 후 커밋"]
    consume --> apple["Apple이면 인가 코드 교환. 원래 계정과 Client ID 대조"]
    apple --> tokens["AuthService → RefreshTokenService: 세션과 우리 로그인 토큰 발급"]
    tokens --> response["커밋 성공 후 앱에 로그인 완료 응답"]
```

원본 ID 토큰은 LoginRequest.idToken의 문자열로 받는다. SocialTokenVerifier가 공개키로 서명을 검증하고 필수 클레임을 확인한 뒤 VerifiedSocialAccount를 반환한다. AuthFacade는 회원 처리에 필요한 계정 정보를 SignUpIdentity로 묶어 AuthService에 넘긴다. 이 두 객체는 DB 엔티티가 아니고 토큰 원문도 담지 않는다.

신규 계정은 회원을 생성하지 않는다. 프로필 화면으로 이동할 수 있도록 false만 돌려주며 같은 로그인 시도는 가입 때까지 유지한다. 기존 회원만 시도를 별도 트랜잭션에서 소비하고 로그인한다. 검증 도중 만료되거나 이미 사용한 시도는 거절한다.

Facade는 외부 공개키 조회와 Apple 코드 교환을 DB 트랜잭션 밖에서 처리한다. DB 커넥션을 외부 응답 대기 동안 점유하지 않기 위해서다. 공개키가 캐시에 있으면 외부 요청 없이 검증할 수 있다.

회원은 provider와 sub로 찾는다. 이메일이 같아도 서로 다른 제공자의 계정을 합치지 않는다. Apple은 서버의 코드 교환 결과도 같은 계정과 Client ID인지 확인하며 제공자 Refresh Token을 암호화해 저장한다. 우리 Refresh Token과는 별개다.

PR #14는 기존 회원의 세션을 저장하고 PR #15는 로그인 시도 해시를 저장한다.

| data.isCompletedSignUp | 응답 | 앱의 다음 작업 |
| --- | --- | --- |
| true | tokens | 홈으로 이동 |
| false | 가입 필요 여부만 반환 | 원본 ID 토큰을 보관하고 닉네임 입력 |

## 회원가입 API

현재 `develop`에서 앱은 `POST /api/v1/auth/sign-up` 또는 `POST /api/v1/auth/signup`에 provider, 원본 idToken, nickname을 보낸다. #40 반영 후 새 앱의 권장 경로는 `POST /api/v1/users`다. 기존 두 경로도 같은 `UserController.signUp`에서 처리한다. #15는 loginToken을 추가하고 #16은 Apple 회원가입에 authorizationCode를 추가한다. [회원가입 경로 #40](https://github.com/Team-Proov/Proov-Server/pull/40), [로그인 시도 #15](https://github.com/Team-Proov/Proov-Server/pull/15), [Apple 자격 증명 #16](https://github.com/Team-Proov/Proov-Server/pull/16)

```json
{
  "provider": "KAKAO",
  "idToken": "<provider-id-token>",
  "loginToken": "<login-token>",
  "nickname": "성실한 수달"
}
```

```mermaid
flowchart TD
    request["UserController.signUp에서 SignUpRequest를 SignUpCommand로 변환"] --> verify["AuthFacade → SocialTokenVerifier: 원본 ID 토큰 다시 검증"]
    verify --> account["VerifiedSocialAccount 생성. 메모리 전용"]
    account --> identity["AuthFacade → SignUpIdentity.of: 검증한 계정을 서비스에 전달. 메모리 전용"]
    identity --> apple["Apple이면 이 시점에 처음 코드 교환. 원래 계정과 앱 대상 대조"]
    apple --> service
    subgraph transaction ["AuthService.signUp 트랜잭션 내부"]
        service["로그인 시도 사용 처리와 닉네임 검사"] --> user["1. UserService.register에서 User 생성. 아직 IDX 없음"]
        user --> persist["2. saveAndFlush의 save: Hibernate가 13자리 TSID 할당"]
        persist --> insert["3. flush: users에 INSERT 실행. 중복 제약 검사"]
        insert --> token["4. 회원 IDX로 Access Token과 Refresh Token을 발급하고 세션 저장"]
    end
    token --> commit["5. Spring 트랜잭션 프록시: 서비스 호출 종료 과정에서 COMMIT. 가입 확정"]
    commit --> response["6. UserController가 201 Created 응답"]
    insert -->|"중복 오류: 롤백 후 409"| error["공통 오류 응답"]
    token -->|"발급 실패: INSERT도 롤백"| error
```

엔티티 PR을 반영하면 UserService.register가 닉네임 원문으로 User를 생성한다. 이 시점에는 메모리에만 존재한다. Hibernate가 저장을 처리할 때 TSID를 할당하고 flush가 INSERT를 보낸다. saveAndFlush가 반환되어도 트랜잭션은 아직 끝나지 않았으므로 이후 토큰 발급에 실패하면 회원도 롤백된다. 커밋에 성공해야 앱에 201 응답을 보낸다.

| 객체 또는 값 | 생성 시점과 사용처 | DB 저장 여부 |
| --- | --- | --- |
| idToken: String | 앱 요청에서 받아 소셜 서명 검증에 사용 | 원문 저장 안 함 |
| VerifiedSocialAccount | 검증기가 반환하고 AuthFacade가 사용 | 메모리 전용 |
| SignUpIdentity | AuthFacade가 만들어 AuthService에 전달 | 메모리 전용 |
| User | UserService.register에서 닉네임 원문으로 생성 | saveAndFlush에서 INSERT, 커밋 후 확정 |
| 로그인 시도 | PR #15의 로그인 시작 API에서 생성 | 난수 원문 대신 해시와 만료 시각 저장 |
| 우리 Refresh Token | PR #14부터 로그인과 가입에 발급 | 원문 대신 해시 저장 |

PR #15에서는 신규 계정의 시도 소비와 회원 저장을 같은 트랜잭션으로 처리한다. 닉네임 오류나 롤백이 발생하면 같은 소셜 인증 정보로 수정해 재시도할 수 있다. 원본 소셜 ID 토큰이나 로그인 시도가 만료되면 소셜 로그인부터 다시 진행해야 한다. Apple 인가 코드는 일회용이므로 코드 교환 이후 저장이 실패했다면 새 코드를 받아야 할 수 있다.

닉네임은 앞뒤 공백을 제거하고 연속된 중간 공백을 하나로 합친 뒤 1~15자(유니코드 코드 포인트)인지 확인한다. 특수문자는 허용하고 이모지와 제어 문자는 거절한다. 욕설 목록이나 예약어 필터는 두지 않았다. 엔티티 PR에서 `User`는 원문 하나로 표시할 이름(NFC)과 중복 비교 키(NFKC, 소문자)를 함께 만든다. 가입과 닉네임 수정, 추천, 중복 조회는 회원 도메인의 같은 규칙을 사용한다. [엔티티 PR #17](https://github.com/Team-Proov/Proov-Server/pull/17)

`UserService`는 비교 키로 이미 사용 중인 닉네임을 조회한다. 여러 요청이 같은 이름으로 동시에 가입하거나 수정하면 DB의 유니크 제약이 중복을 막는다. 이 제약에 걸린 요청은 롤백 후 409를 받는다. 회원 IDX는 TSID varchar(13)이다.

## 토큰 재발급 API와 로그아웃 API

PR #14부터 로그인과 회원가입이 완료되면 Access Token과 Refresh Token을 함께 발급한다. 로그인할 때마다 새 세션이 생긴다. 같은 로그인에서 회전한 Refresh Token은 `sessionId`를 공유한다. PostgreSQL의 `refresh_tokens.session_id`와 해당 세션에서 발급한 Access JWT의 `sid`에 같은 값이 들어간다.

| 토큰 | 용도 | 기본 만료 시각 |
| --- | --- | --- |
| Access JWT | 회원 인증이 필요한 API 호출 | 발급 후 30분과 세션 만료 시각 중 더 이른 때 |
| Refresh Token | 토큰 재발급 및 해당 세션 로그아웃 | 로그인 또는 회원가입으로 세션을 처음 발급한 때부터 30일 |

응답의 `accessTokenExpiresAt`은 서명된 JWT의 `exp`와 같은 초 단위 시각이다. `refreshTokenExpiresAt`은 PostgreSQL에 저장된 세션의 만료 시각을 마이크로초 단위로 반환한다. 재발급해도 세션의 최초 만료 시각은 유지된다. 예를 들어 29일째에 회전하면 새 Refresh Token도 약 하루 뒤 만료된다.

### 토큰 재발급

앱은 `POST /api/v1/auth/refresh`의 JSON 본문에 최신 Refresh Token을 보낸다. 서버는 SHA-256 해시로 회원 ID를 찾고 회원 행과 토큰 행을 차례로 잠근다. 이전 토큰의 사용 처리와 새 토큰 저장을 한 트랜잭션으로 커밋한다. 재사용이 확인되면 서비스가 먼저 세션 폐기를 커밋하고, 그 뒤 `SessionFacade`가 재사용 오류를 반환한다.

| 제출한 Refresh Token 상태 | 응답과 처리 |
| --- | --- |
| 미사용이고 세션 만료까지 60초 이상 남음 | 200. 새 Access Token과 Refresh Token을 반환한다. 남은 시간이 정확히 60초여도 회전할 수 있다. |
| 미사용이고 세션 만료까지 60초 미만 남음 | `401 REFRESH_TOKEN_INVALID`. 토큰을 소비하거나 세션을 폐기하지 않는다. 앱에서 새 로그인을 시작한다. |
| 사용한 토큰을 기본 유예 시간 10초가 지나기 전에 다시 제출 | `409 REFRESH_TOKEN_RACE`. 세션을 유지한다. |
| 사용한 토큰을 유예 시간 이후에 다시 제출했고 세션이 아직 유효함 | 세션을 폐기하고 커밋한 뒤 `401 REFRESH_TOKEN_REUSED`를 반환한다. |
| 모르는 값, 만료 또는 이미 폐기된 토큰 | `401 REFRESH_TOKEN_INVALID`. |

재사용 유예 시간은 서비스 호출 전에 기록한 요청 시각으로 판단한다. 먼저 도착한 요청 때문에 DB 잠금을 기다려도 그 대기 시간은 유예 판정에 더하지 않는다. 앱은 동시에 시작된 갱신 요청 사이에서 성공 응답을 공유해야 한다. 서버에는 해시만 저장하므로 409 응답에서 새 토큰 원문을 다시 받을 수 없다. [토큰 회전 기준](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14)

### 로그아웃

```http
POST /api/v1/auth/logout
Content-Type: application/json

{"refreshToken": "<로그인 또는 재발급 때 받은 Refresh Token>"}
```

로그아웃할 세션은 JSON 본문의 `refreshToken`으로 정한다. Access Token이 만료돼도 요청할 수 있고, 함께 보낸 Bearer 헤더는 무시한다. 최신 토큰과 회전에 이미 사용한 이전 토큰 모두 같은 세션을 폐기할 수 있다. 다른 기기의 로그인은 유지된다.

유효한 형식으로 요청하면 로그아웃을 반복하거나 서버에 없는 토큰을 보냈을 때도 200을 반환한다. 필드가 없거나 공백뿐이거나 128자를 넘으면 400이다. 로그아웃 커밋 중에 DB 연결이 끊기면 `503 SERVICE_UNAVAILABLE`을 반환하며, 연결 복구 후 같은 토큰으로 재시도할 수 있다.

보호 API는 JWT의 `sid`로 활성 세션을 조회한다. DB 연결이 끊기면 `503 SERVICE_UNAVAILABLE`, 연결과 무관한 조회 오류는 공통 JSON 응답 `500 INTERNAL_SERVER_ERROR`로 처리한다. 재발급과 로그아웃 트랜잭션에도 같은 기준을 적용한다. 보호 API에서 토큰이 없으면 `401 UNAUTHORIZED`, 만료됐으면 `401 EXPIRED_TOKEN`, 토큰이 유효하지 않거나 세션이 폐기됐으면 `401 INVALID_TOKEN`을 반환한다. 인증된 회원에게 필요한 권한이 없으면 `403 FORBIDDEN`을 반환한다.

### 만료된 Refresh Token 정리

`RefreshTokenScheduler.deleteExpiredTokens()`는 기본 설정에서 스케줄러가 시작된 뒤 1분 후에 처음 실행되고, 이후에는 직전 실행이 끝난 뒤 1분을 기다린다. `REFRESH_CLEANUP_DELAY`로 두 대기 시간을 함께 설정한다. 실행할 때마다 한 트랜잭션에서 만료 시각이 지난 행과 현재 시각에 만료된 행을 만료 순서대로 최대 1,000건 삭제한다. 다른 트랜잭션이 잠근 행은 건너뛴다. 만료 전에는 이미 사용한 행도 남겨 재사용을 판정하고 이전 토큰으로 로그아웃할 수 있게 한다.

## 회원탈퇴 API와 소셜 연결 해제

`POST /api/v1/auth/withdrawal`은 모든 세션을 폐기하고 회원을 soft delete한다. confirmed=true가 필요하며 OTHER 상세 사유는 앞뒤 공백 제거 후 15~300자다.

회원 행과 IDX는 보존하고 소셜 식별 정보와 닉네임 비교 키를 해제한다. 재가입하면 새 IDX를 받으며 이전 기록을 복구하지 않는다.

```mermaid
sequenceDiagram
    participant App as 앱
    participant Facade as WithdrawalFacade
    participant Service as WithdrawalService
    participant DB as PostgreSQL
    participant Worker as SocialUnlinkProcessor
    participant Provider as Apple 또는 Kakao
    App->>Facade: 탈퇴 사유와 확인
    Facade->>Service: 회원과 세션 삭제 처리
    Service->>DB: soft delete와 외부 해제 작업 저장
    DB-->>Service: 한 트랜잭션으로 커밋
    Facade->>Worker: 한 건 즉시 시도
    Worker->>Provider: 토큰 폐기 또는 연결 해제
    alt 성공
        Worker->>DB: 완료 처리
    else 실패
        Worker->>DB: 다음 재시도 예약
    end
    Facade-->>App: 탈퇴 완료와 연결 해제 상태
```

외부 호출 실패가 우리 계정 삭제를 되돌리지 않는다. 작업은 DB에 남으므로 재시작 뒤에도 처리할 수 있다. 작업 임대와 소유권 확인으로 오래된 작업자가 새 결과를 덮어쓰지 못하게 한다.

자동 재시도 상한 뒤에는 MANUAL_REQUIRED로 전환하고 자동 실행을 멈춘다. 관리자가 외부 연결 해제를 확인하기 전까지 재가입을 허용하지 않는다. 그렇지 않으면 뒤늦은 이전 작업이 새 연결을 끊을 수 있기 때문이다.

| revocationStatus | 상태 |
| --- | --- |
| COMPLETED | 우리 계정 삭제와 외부 연결 해제 완료 |
| PENDING | 우리 계정은 삭제됐고 외부 해제 재시도 중 |
| MANUAL_REQUIRED | 자동 처리를 멈추고 수동 확인 필요 |
| NOT_REQUIRED | 현재 Google ID 토큰 전용 경로로 해제 작업 없음 |

PR #18은 회원탈퇴 시 모임 참여를 해제한다. 모임장이 회원탈퇴하면 소유한 모임을 종료한다. 모임장에게는 모임 종료와 참여자 내보내기 권한이 있고 일반 참여자는 스스로 나갈 수 있다. 별도로 나가기와 종료를 요청하는 API는 #45에서 검토 중이다. [모임 참여 #18](https://github.com/Team-Proov/Proov-Server/pull/18), [모임 관리 #45](https://github.com/Team-Proov/Proov-Server/pull/45)

## 검증과 남은 범위

이전 전체 빌드 기록에서는 모든 변경이 적용된 상태로 누적 테스트 169개가 통과했다. 실제 PostgreSQL 17과 JWT 서명을 사용하고 제공자 HTTP 응답만 목업으로 대체했다. Redis는 사용하지 않는다.

엔티티 테스트에서는 UTC 저장과 조회, TSID, 물리 FK 부재, 논리 참조 인덱스, 부분 유니크 제약과 실행 계획을 확인했다. API 테스트에서는 동시 가입과 재발급, 탈퇴 후 접근 차단, 모임 정원과 중복 가입, nonce 재사용과 로그 비밀값 제외를 확인했다. 별도로 로컬 서버에 HTTP 요청 26건을 보내 회원가입부터 모임 가입, 재발급, 로그아웃과 탈퇴 후 토큰 거절까지 확인했다. 운영 부하 테스트나 실계정 SDK 검증을 뜻하지 않는다.

다음 기능은 구현 PR이 열려 있어 `develop` 반영 전이다.

| 기능 | 검토 중인 PR |
| --- | --- |
| 회원가입과 프로필 | [가입용 닉네임 추천 #35](https://github.com/Team-Proov/Proov-Server/pull/35), [회원가입 경로와 닉네임 수정 #40](https://github.com/Team-Proov/Proov-Server/pull/40), [프로필 사진 변경과 기본 이미지 복귀 #48](https://github.com/Team-Proov/Proov-Server/pull/48), [마이페이지 연속 인증 일수 #49](https://github.com/Team-Proov/Proov-Server/pull/49) |
| 모임 | [도메인 엔티티 #17](https://github.com/Team-Proov/Proov-Server/pull/17), [생성, 초대 코드와 가입 #18](https://github.com/Team-Proov/Proov-Server/pull/18), [목록과 상세 #25](https://github.com/Team-Proov/Proov-Server/pull/25), [정보 수정, 종료, 내보내기와 나가기 #45](https://github.com/Team-Proov/Proov-Server/pull/45), [모임 대표 사진 #51](https://github.com/Team-Proov/Proov-Server/pull/51) |
| 공약과 인증 | [공약 생성, 상세, 수정과 삭제 #26](https://github.com/Team-Proov/Proov-Server/pull/26), [인증 등록과 기록 조회 #31](https://github.com/Team-Proov/Proov-Server/pull/31), [사진 인증 #47](https://github.com/Team-Proov/Proov-Server/pull/47), [인증 완료 결과와 상세 조회 #50](https://github.com/Team-Proov/Proov-Server/pull/50) |
| 응원과 홈 | [응원 보내기와 조회 #32](https://github.com/Team-Proov/Proov-Server/pull/32), [홈 조회와 주간 캘린더 #33](https://github.com/Team-Proov/Proov-Server/pull/33) |
| 사진 저장 | [S3 사진 업로드 #27](https://github.com/Team-Proov/Proov-Server/pull/27), [비공개 사진 첨부, 조회와 만료 정리 #44](https://github.com/Team-Proov/Proov-Server/pull/44) |
| 개발 환경 | [개발 하네스 #19](https://github.com/Team-Proov/Proov-Server/pull/19), [PR 자동 검증과 서버 이미지 배포 구성 #24](https://github.com/Team-Proov/Proov-Server/pull/24) |

모임 초대 코드는 영문 대문자 A–Z와 숫자 0–9로 이루어진 8자리다. 모임장이 멤버를 내보내면 모임의 초대 코드가 교체된다. 이전에 공유한 코드로는 누구도 모임을 미리 보거나 가입할 수 없고, 남아 있는 멤버는 모임에서 새 코드를 확인할 수 있다. 멤버가 스스로 나가면 현재 코드를 계속 쓴다. 내보낸 멤버도 새 코드를 받으면 새 참여자로 다시 가입할 수 있다. 이전에 만든 공약과 인증 기록은 복구되지 않는다. [모임 가입 PR #18](https://github.com/Team-Proov/Proov-Server/pull/18), [모임 관리 PR #45](https://github.com/Team-Proov/Proov-Server/pull/45)

알림은 후속 개발로 보류했다. AI 기능은 현재 확인된 구현 PR이 없다.

저장소에 스키마 마이그레이션 파일이 없다. 기본 DDL은 validate이므로 배포 전 스키마 적용이 필요하다. 실제 키 발급과 배포는 보류 상태다.

## 연동 전에 준비할 것

| 제공자 | 준비 |
| --- | --- |
| Google | Cloud 프로젝트, 동의 화면, OAuth Client, Android와 iOS 플랫폼 등록 |
| Kakao | Developers 앱, 플랫폼 설정, 카카오 로그인과 OpenID Connect 활성화 |
| Apple | iOS 앱의 개발자 팀, App ID와 Bundle ID, Sign in with Apple 설정 |

Client ID는 앱 식별자다. Client Secret이나 Proov의 JWT 서명키와는 다르다. 서버에는 실제 앱이 받는 ID 토큰의 `aud`에 해당하는 ID만 허용한다.

Apple ID 토큰의 공개키 검증 자체에는 .p8 키가 필요하지 않다. 탈퇴 PR의 인가 코드 교환과 토큰 폐기를 연동할 때는 Team ID, Key ID, .p8 파일과 토큰 암호화 키가 필요하다. [Apple 설정 안내](https://developer.apple.com/help/account/capabilities/about-sign-in-with-apple)

앱 배포용 개발자 계정의 등록 요건과 비용은 각 스토어의 공식 안내에서 확인한다. [Apple Developer Program](https://developer.apple.com/programs/enroll/), [Google Play Console](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en&rd=2)

구현 코드와 선택 근거는 [PR #12](https://github.com/Team-Proov/Proov-Server/pull/12)와 [PR #13](https://github.com/Team-Proov/Proov-Server/pull/13)에 있다.


- [API 명세서](https://app.notion.com/p/4277c14dd2658129903cc9a57130ca52)
- [환경설정 보드](https://app.notion.com/p/4287c14dd26581e19a34e2ce8d7485de)
