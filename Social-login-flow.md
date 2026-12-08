# 소셜 로그인 흐름

PR #12는 소셜 계정 검증과 기존 회원의 Access Token 발급까지 다룬다. 미가입 계정은 404 SIGNUP_REQUIRED를 반환한다. PR #13의 원본 소셜 ID 토큰을 사용한 회원가입과 PR #14의 Refresh Token은 [로그인과 회원 관리](https://github.com/Team-Proov/Proov-Server/wiki)에 정리했다.

인증 로그와 nonce 검증은 [PR #15의 별도 흐름](https://github.com/Team-Proov/Proov-Server/wiki/Login-attempts-and-logs)으로 분리했다. 아래 예시는 PR #12의 요청과 응답이다. 현재 develop에서 미가입 계정은 `isCompletedSignUp=false`를 받는다.

## 1. 앱이 카카오에서 ID 토큰을 받는다

```mermaid
sequenceDiagram
    actor User as 사용자
    participant App as Proov 앱과 Kakao SDK
    participant Kakao as 카카오 인증 서버
    participant Proov as Proov 백엔드

    User->>App: 카카오로 시작하기
    App->>Kakao: SDK가 로그인 화면 열기
    User->>Kakao: 카카오 계정 로그인과 동의
    Kakao-->>App: 앱의 콜백으로 인가 코드 전달
    App->>Kakao: SDK가 POST /oauth/token으로 코드 교환
    Kakao-->>App: 토큰 응답의 id_token
    Note over App,Kakao: OpenID Connect가 활성화된 앱의 로그인 흐름
    App->>Proov: POST /api/v1/auth/login
    Note over App,Proov: provider=KAKAO, idToken=카카오가 발급한 JWT
```

SDK는 로그인 화면 호출과 결과 수신을 돕는 도구다. 앱은 SDK에서 받은 ID 토큰을 꺼내 Proov API를 별도로 호출해야 한다. SDK가 Proov 회원을 찾거나 우리 토큰을 발급해주지는 않는다.

인가 코드는 토큰으로 교환하는 짧은 일회용 코드다. 이 카카오 흐름에서는 앱의 SDK가 교환을 처리한다. Proov 서버는 카카오 인가 코드를 받지 않고, 교환이 끝난 ID 토큰을 받는다. [Kakao 로그인 문서](https://developers.kakao.com/docs/ko/kakaologin/rest-api)

```json
{
  "provider": "KAKAO",
  "idToken": "<카카오가 발급한 ID 토큰>"
}
```

## 2. 서버가 계정을 확인하고 우리 토큰을 만든다

```mermaid
sequenceDiagram
    participant App as Proov 앱
    participant Kakao as 카카오 공개키 서버
    participant Proov as Proov 백엔드
    participant DB as PostgreSQL

    App->>Proov: provider와 idToken 전송
    Proov->>Proov: AuthController에서 입력 검증
    Proov->>Proov: AuthService가 SocialTokenVerifier 호출
    opt 검증에 필요한 공개키가 캐시에 없음
        Proov->>Kakao: GET /.well-known/jwks.json
        Kakao-->>Proov: 공개키 목록인 JWKS
    end
    Proov->>Proov: kid에 맞는 키로 RS256 서명 검증
    Proov->>Proov: iss, aud, exp와 nbf 검증, 원본 iat 존재 확인
    Proov->>Proov: 비어 있지 않은 sub를 socialId로 사용
    Note right of Proov: 예시 socialId는 12345
    Proov->>DB: KAKAO와 socialId=12345로 회원 조회
    alt 연결된 회원이 있음
        DB-->>Proov: 회원 IDX 0ABCDEFGHJKMN
        Proov->>Proov: sub에 회원 IDX를 넣어 새 JWT 생성
        Proov->>Proov: iss=proov, iat=현재, exp=설정된 만료 시각
        Proov->>Proov: JWT_SECRET으로 HS256 서명
        Proov-->>App: 200, accessToken과 accessTokenExpiresAt
    else 연결된 회원이 없음
        DB-->>Proov: 조회 결과 없음
        Proov-->>App: 404 SIGNUP_REQUIRED
        Note right of Proov: PR #12에서는 회원이나 토큰을 만들지 않음
    end
```

공개키 주소는 `https://kauth.kakao.com/.well-known/jwks.json`으로 고정한다. 요청의 URL이나 토큰의 임의 주소를 따라가지는 않는다. 공개키 캐시와 갱신은 NimbusJwtDecoder가 처리하며, 검증은 DB 트랜잭션 밖에서 먼저 끝낸다.

서명만 맞는다고 로그인시키지는 않는다. `iss`는 카카오의 발급자여야 하고, `aud`에는 서버에 등록한 Client ID가 있어야 한다. `exp`는 필수이며 시간 검증에는 Spring의 허용 오차를 적용한다. `iat`는 원본 토큰에 실제로 들어 있어야 한다. `sub`가 없거나 공백이면 계정 식별에 쓸 수 없어 거절한다.

여기서 `sub`는 두 번 나오지만 값의 의미가 다르다.

| 위치 | sub 예시 | 의미 |
| --- | --- | --- |
| 카카오 ID 토큰 | 12345 | 카카오 안에서의 사용자 번호 |
| Proov Access JWT | 0ABCDEFGHJKMN | Proov DB의 회원 IDX |

둘을 연결하는 단계가 `(KAKAO, 12345)`로 회원을 조회하는 부분이다. 이메일로 다른 소셜 계정을 합치지 않는다.

## JWT, JWK와 JWKS

아래 값은 구조 설명을 위한 가짜 예시다.

| 용어 | 뜻 | 로그인 코드에서의 위치 | 형태 |
| --- | --- | --- | --- |
| JWT | 클레임을 담은 토큰 형식 | 요청의 idToken 전체와 응답의 accessToken | Header.Payload.Signature |
| JWK | 키 하나를 JSON으로 표현한 객체 | 서명 검증에 선택한 공개키 | kid, kty, n, e 등이 있는 객체 |
| JWKS | JWK를 keys 배열로 묶은 객체 | 공개키 주소에서 받는 응답 본문 | keys 배열 안에 여러 JWK |

이 코드에서 쓰는 서명된 JWT는 점으로 나눈 세 부분이다. Header와 Payload는 Base64URL로 인코딩되어 있어 누구나 읽을 수 있다. 읽는 것과 검증하는 것은 다르다.

ID 토큰 헤더 예시:

```json
{
  "alg": "RS256",
  "kid": "K1"
}
```

공개키 서버의 JWKS 예시:

```json
{
  "keys": [
    {
      "kid": "K1",
      "kty": "RSA",
      "alg": "RS256",
      "use": "sig",
      "n": "<RSA 공개키의 modulus>",
      "e": "AQAB"
    }
  ]
}
```

바깥 객체가 JWKS이고 `keys[0]`이 JWK 하나다. `kid=K1`은 사용할 키를 고르는 이름이다. RSA 공개키 자체는 `n`과 `e`로 구성된다. 서버는 이 공개키로 카카오가 서명했는지 검증하며, 공개키로 카카오 토큰을 발급할 수는 없다. [JWT 표준](https://www.rfc-editor.org/rfc/rfc7519.html), [JWK 표준](https://www.rfc-editor.org/rfc/rfc7517.html)

## TokenDto는 무엇을 전달하나

TokenDto는 토큰 원문과 만료 시각을 전달하는 내부 객체다. JWT 문자열 자체도 아니고 HTTP 응답 전체도 아니다. 토큰 종류를 정하거나 토큰을 발급하지도 않는다.

| TokenDto 필드 | 담기는 값 | PR #12의 응답 위치 |
| --- | --- | --- |
| value | Proov 회원 IDX를 sub에 넣어 HS256으로 서명한 JWT 문자열 | data.accessToken |
| expiresAt | 그 토큰의 UTC 만료 시각 | data.accessTokenExpiresAt |

AccessTokenGenerator는 JWT 서명과 Access Token의 클레임 생성을 맡기 때문에 Access만 발급한다. PR #14의 Refresh Token은 재발급용 난수로 생성 정책과 저장 방식이 다르다. 생성기는 분리하되 원문과 만료 시각이라는 전달 구조는 TokenDto로 공유할 수 있다.

TokenDto는 data class가 아니어서 기본 toString에 필드가 들어가지 않는다. 별도로 토큰을 문자열에 넣거나 JSON으로 기록하는 로그까지 막아주는 것은 아니므로 토큰 원문은 로그에 남기지 않는다.

PR #12의 성공 응답 예시다. 토큰과 시각은 설명용 값이며 기본 유효기간은 30분이다.

```json
{
  "status": 200,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "accessToken": "<Proov가 서명한 JWT>",
    "accessTokenExpiresAt": "2026-12-02T07:30:00Z"
  }
}
```

## 3. 앱이 우리 API를 호출한다

```mermaid
sequenceDiagram
    participant App as Proov 앱
    participant Filter as Spring Security 필터
    participant Decoder as JwtDecoder
    participant Controller as Controller

    App->>Filter: Authorization: Bearer Proov Access JWT
    Filter->>Decoder: JWT 디코딩과 검증
    Decoder->>Decoder: JWT_SECRET으로 HS256 서명 검증
    Decoder->>Decoder: iss와 시간 검증
    Decoder-->>Filter: 검증된 Jwt
    Filter->>Filter: 인증 정보 저장 후 경로 권한 확인
    Filter->>Controller: DispatcherServlet을 통해 요청 전달
    Controller-->>App: API 응답
```

앱은 `data.accessToken` 문자열만 꺼내 Authorization 헤더에 넣는다. 카카오 ID 토큰이나 TokenDto 전체를 헤더에 넣지 않는다. PR #12의 `/test/me`는 테스트 소스에만 있는 검증용 경로이며 운영 API가 아니다. PR #13은 실제 내 정보 API를, PR #14는 세션 검증을 추가한다.

실패 경로는 [401과 403 처리 흐름](https://github.com/Team-Proov/Proov-Server/wiki/Authentication-errors)에 정리했다.

### 코드

- [로그인 조합](https://github.com/Team-Proov/Proov-Server/blob/4b9ae5d879c56c5ac7c3c07284574a6622dfe2c3/src/main/kotlin/proov/domain/auth/service/AuthService.kt)
- [외부 ID 토큰 검증](https://github.com/Team-Proov/Proov-Server/blob/4b9ae5d879c56c5ac7c3c07284574a6622dfe2c3/src/main/kotlin/proov/domain/auth/oidc/SocialTokenVerifier.kt)
- [Access JWT 발급](https://github.com/Team-Proov/Proov-Server/blob/4b9ae5d879c56c5ac7c3c07284574a6622dfe2c3/src/main/kotlin/proov/global/auth/jwt/components/AccessTokenGenerator.kt)
- [TokenDto](https://github.com/Team-Proov/Proov-Server/blob/4b9ae5d879c56c5ac7c3c07284574a6622dfe2c3/src/main/kotlin/proov/global/auth/jwt/dto/TokenDto.kt)
