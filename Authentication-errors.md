# 인증 오류는 어디서 처리하나

로그인 본문의 외부 ID 토큰은 MVC 안에서 검증하고, Authorization 헤더의 우리 Access Token은 MVC보다 앞선 Security 필터에서 검증한다.

이 페이지의 기본 흐름은 PR #12 기준이다. AuthFacade와 로그인 시도가 추가된 최종 흐름은 [회원 관리](https://github.com/Team-Proov/Proov-Server/wiki)에서 확인한다.

## 요청이 들어오는 순서

```mermaid
flowchart TD
    Request[HTTP 요청] --> Security[SecurityFilterChain]
    Security --> Login{POST 로그인 경로인가}
    Login -->|예| LoginMVC[DispatcherServlet과 입력 검증]
    LoginMVC --> Controller[AuthController]
    Controller --> Service[AuthService]
    Service --> OIDC[SocialTokenVerifier]
    OIDC -->|외부 토큰 오류 또는 제공자 장애| Advice[GlobalExceptionHandler]

    Login -->|아니오| Bearer[BearerTokenAuthenticationFilter]
    Bearer -->|토큰 있음| Decoder[JwtDecoder와 검증기]
    Decoder -->|인증 성공| Context[SecurityContext에 인증 정보 저장]
    Decoder -->|서명 또는 클레임 실패| Entry[JwtAuthenticationEntryPoint]
    Bearer -->|토큰 없음| Authorization[AuthorizationFilter 경로 권한 검사]
    Context --> Authorization
    Authorization -->|허용| ProtectedMVC[DispatcherServlet]
    ProtectedMVC --> APIController[호출한 API의 Controller]
    Authorization -->|인증이 필요함| Translation[ExceptionTranslationFilter]
    Authorization -->|인증됐지만 권한 부족| Translation
    Translation -->|인증 실패 401| Entry
    Translation -->|권한 부족 403| Denied[JwtAccessDeniedHandler]
    Entry --> Resolver[HandlerExceptionResolver]
    Denied --> Resolver
    Resolver --> Advice
    Advice --> JSON[공통 JSON 오류 응답]
```

Security 필터는 DispatcherServlet보다 먼저 실행된다. 그래서 필터 예외는 ControllerAdvice가 자동으로 받아주지 않는다. 두 보안 핸들러가 HandlerExceptionResolver에 CustomException을 전달해 기존 GlobalExceptionHandler의 응답 형식과 로깅을 재사용한다. [Spring Security 구조](https://docs.spring.io/spring-security/reference/servlet/architecture.html)

ExceptionTranslationFilter는 권한 검사보다 앞에서 뒤쪽 필터를 감싼다. 권한 검사 중 발생한 예외가 이 필터로 돌아오면 인증 여부에 따라 401 진입점이나 403 핸들러를 호출한다.

로그인 경로에서는 본문의 ID 토큰으로 새 로그인을 진행한다. 오래된 Authorization 헤더가 남아 있어도 로그인 자체가 막히지 않도록 BearerTokenResolver가 이 경로의 Bearer 토큰은 읽지 않는다. permitAll만 설정하면 Bearer 필터가 먼저 잘못된 헤더를 검사할 수 있어 따로 처리했다.

## 401과 403

| 상황 | 담당 | 응답 |
| --- | --- | --- |
| 로그인이 필요한 경로에 토큰 없이 접근 | JwtAuthenticationEntryPoint | 401 UNAUTHORIZED |
| 우리 JWT가 잘못됐거나 서명이 맞지 않음 | JwtAuthenticationEntryPoint | 401 INVALID_TOKEN |
| 우리 JWT가 시간 오차 허용 범위를 넘어 만료됨 | JwtAuthenticationEntryPoint | 401 EXPIRED_TOKEN |
| 인증은 됐지만 경로에 필요한 권한이 없음 | JwtAccessDeniedHandler | 403 FORBIDDEN |
| 로그인 본문의 외부 ID 토큰이 잘못됨 | SocialTokenVerifier에서 분류 후 공통 핸들러 | 401 INVALID_ID_TOKEN |
| 제공자의 공개키 서버에 접근할 수 없음 | SocialTokenVerifier에서 분류 후 공통 핸들러 | 503 SOCIAL_LOGIN_UNAVAILABLE |
| provider나 idToken 입력이 잘못됨 | MVC 입력 검증과 공통 핸들러 | 400 INVALID_INPUT |

PR #12에서 로그인이 필요한 경로는 로그인 여부만 요구한다. 별도 역할 권한을 요구하는 운영 경로는 아직 없다. 403 처리는 이후 권한 정책에 쓸 공통 경로이며, 테스트 전용 권한 체인에서 인증된 권한 부족은 403, 미인증은 401인지 확인한다.

## try/catch와 공통 핸들러는 역할이 다르다

SocialTokenVerifier의 catch는 응답을 직접 쓰지 않는다. BadJwtException은 잘못된 토큰으로, 그 외 JwtException은 공개키 조회 같은 검증 인프라 실패로 구분한 뒤 CustomException을 던진다. HTTP 상태와 JSON 작성은 GlobalExceptionHandler가 맡는다.

이 구분까지 공통 핸들러로 옮기면 전역 코드가 어떤 제공자를 검증하다 실패했는지 알아야 한다. 같은 JWT 라이브러리를 사용하는 우리 토큰 검증과 소셜 토큰 검증도 섞인다. 외부 라이브러리의 의미를 아는 로그인 검증 경계에서 번역하는 이유다.

```mermaid
flowchart LR
    Library[외부 검증 라이브러리] --> Catch[SocialTokenVerifier의 catch]
    Catch --> Error[의미가 정해진 CustomException]
    Error --> Handler[GlobalExceptionHandler]
    Handler --> Response[401 또는 503 JSON]
```

## 작은 클래스와 함수의 역할

| 코드 | 맡는 일 | 맡지 않는 일 |
| --- | --- | --- |
| AccessTokenExpiryValidator | Spring 시간 검증 결과 중 만료에 전용 오류 코드 부여 | JWT 파싱과 서명 검증 |
| JwtDecoder | 서명 검증 후 설정된 검증기 조합 실행 | 회원가입과 토큰 재발급 |
| JwtAuthenticationEntryPoint | 인증 실패를 401 공통 응답에 연결 | 로그인 본문의 소셜 토큰 검증 |
| JwtAccessDeniedHandler | 인증 후 권한 부족을 403 공통 응답에 연결 | 만료 토큰 처리 |
| ofIgnoreCase | 필수 enum 변환, 실패하면 공통 입력 오류 | 응답 직렬화 |
| ofIgnoreCaseOrNull | 선택 enum 변환, 불일치하면 null | 기본값이나 실패 정책 결정 |

필수 요청값은 non-null String으로 받고 `@NotBlank`로 공백을 거절한다. null이나 필드 누락은 JSON 변환 단계에서 400으로 처리한다. 따라서 requireText 확장은 제거했고 toCommand는 검증된 값을 Command.of에 전달한다.

enum 변환은 소셜 제공자에만 필요한 기능이 아니므로 global/common/extension에 둔다. enumEntries를 사용해 변환마다 enum 배열을 새로 만들지 않는다. [Kotlin enum 설명](https://kotlinlang.org/docs/enum-classes.html)

OIDC는 프로토콜 이름이지만 현재 구현은 제공자별 소셜 계정 검증에만 쓰인다. SocialProvider와 로그인 규칙을 아는 코드는 domain/auth/oidc에 두고, 모든 로그인이 필요한 API에 적용되는 우리 JWT 인증은 global/auth/jwt에 둔다. Bean 구성과 HTTP 제한 시간 설정은 Config가 맡는다.

### 코드

- [Security 설정](https://github.com/Team-Proov/Proov-Server/blob/e08f50e9abac8a6d9886c9ca4806921a93f59ecb/src/main/kotlin/proov/global/config/SecurityConfig.kt)
- [401 진입점](https://github.com/Team-Proov/Proov-Server/blob/e08f50e9abac8a6d9886c9ca4806921a93f59ecb/src/main/kotlin/proov/global/auth/jwt/handler/JwtAuthenticationEntryPoint.kt)
- [403 핸들러](https://github.com/Team-Proov/Proov-Server/blob/e08f50e9abac8a6d9886c9ca4806921a93f59ecb/src/main/kotlin/proov/global/auth/jwt/handler/JwtAccessDeniedHandler.kt)
- [만료 검증기](https://github.com/Team-Proov/Proov-Server/blob/e08f50e9abac8a6d9886c9ca4806921a93f59ecb/src/main/kotlin/proov/global/auth/jwt/components/AccessTokenExpiryValidator.kt)
- [401과 403 회귀 테스트](https://github.com/Team-Proov/Proov-Server/blob/e08f50e9abac8a6d9886c9ca4806921a93f59ecb/src/test/kotlin/proov/global/auth/jwt/handler/JwtSecurityIntegrationTest.kt)
