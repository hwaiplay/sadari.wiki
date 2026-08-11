# 인증과 보안

## 인증 구성

Sadari는 Kakao OAuth 2.0 로그인, 짧은 Access Token, Redis에 보관하는 Refresh Token, HttpOnly Cookie와 CSRF 보호를 함께 사용합니다.

```mermaid
flowchart LR
    USER[사용자] --> KAKAO[Kakao OAuth]
    KAKAO --> AUTH[Auth API]
    AUTH --> COOKIE[HttpOnly Cookie]
    AUTH --> REDIS[(Redis)]
    COOKIE --> FILTER[JwtFilter]
    FILTER --> REDIS
    FILTER --> API[보호 API]
```

## JWT와 Redis의 역할

| 항목 | 역할 |
| --- | --- |
| Access Token | 사용자 번호와 권한을 담고 API 인증에 사용 |
| Refresh Token | Access Token 재발급, Redis에서 서버 측 폐기 가능 |
| 로그아웃 블랙리스트 | Access Token의 `jti`를 남은 TTL 동안 차단 |
| 사용자 메타데이터 | 닉네임과 계정 상태를 Refresh Token과 같은 TTL로 보관 |

`TokenRedisService`는 Lua Script로 Refresh Token, 닉네임과 상태를 원자적으로 저장합니다. 닉네임 갱신은 기존 TTL을 보존합니다.

## 요청 인증 순서

1. Cookie에서 Access Token을 읽습니다.
2. 서명과 만료를 확인합니다.
3. Redis 블랙리스트를 확인합니다.
4. Redis 회원 상태를 확인합니다.
5. 허용된 상태이면 Spring Security 인증 객체를 구성합니다.

## CSRF 보호

Cookie는 브라우저가 자동 전송하므로 상태 변경 요청에 CSRF 보호가 필요합니다.

- `GET /api/oauth/csrf`로 Token을 조회합니다.
- 공통 Axios Client가 `POST`, `PUT`, `PATCH`, `DELETE`에 `X-XSRF-TOKEN`을 추가합니다.
- Token 불일치 `403`은 새 Token을 받은 뒤 원 요청을 한 번만 재시도합니다.
- Service Worker도 알림 읽음과 Token 갱신에 같은 규칙을 적용합니다.
- Access Token Refresh와 Logout도 CSRF 검증에서 제외하지 않습니다.

## 재발급 동시성

여러 API가 동시에 인증 만료를 감지해도 `refreshRequest` Promise 하나를 공유합니다. 최초 요청만 Refresh API를 호출하고 나머지는 결과를 기다린 뒤 원 요청을 재시도합니다. Refresh와 Logout 요청 자체는 재발급 대상에서 제외합니다.

## OAuth 식별값 저장

Kakao 사용자 식별값은 내부 회원 조회 키로 사용되며 평문 대신 결정적 암호문으로 저장합니다. 현재 `AES/ECB/PKCS5Padding`을 사용하므로 평문 제거 단계의 구현이며, 인증된 암호화 또는 별도 결정적 암호화 전략으로의 고도화가 남아 있습니다.

## 이미지 업로드 방어

`FileService`는 확장자와 Content-Type만 신뢰하지 않습니다.

1. 업로드 바이트 크기를 제한합니다.
2. JPEG·PNG 시그니처를 확인합니다.
3. ImageIO 디코더 판독 결과를 확인합니다.
4. 시그니처와 실제 형식이 일치하는지 확인합니다.
5. 가로·세로와 전체 픽셀 수를 제한합니다.
6. 새 바이트로 재인코딩해 위장 데이터와 메타데이터를 제거합니다.
7. UUID 저장명을 사용합니다.
8. DB 롤백 시 생성한 파일을 정리합니다.

## 외부 표지 URL과 SSRF

표지 색상 분석은 HTTPS와 허용된 Kakao·NAVER 이미지 호스트만 사용합니다. 사용자 정보가 있는 URI, 비표준 포트, 리다이렉트와 5MB 초과 응답을 거부하고 이미지 크기와 Timeout을 제한합니다.

## API 문서 접근

`/swagger-ui/**`, `/v3/api-docs/**`와 관리자 API는 `ADMIN` 권한으로 제한합니다. API 계약을 문서화하되 문서 자체를 일반 사용자에게 공개하지 않습니다.

## 남은 보안 과제

- OAuth 식별값 암호화를 인증된 방식으로 고도화합니다.
- 관리자 비밀번호의 단순 SHA-256 비교를 BCrypt 또는 Argon2로 전환합니다.
- 관리자 권한 그룹 변경 시 기존 Redis 세션을 즉시 무효화합니다.
- 장기 AWS Key를 EC2 IAM Role 또는 단기 자격 증명으로 전환합니다.

## 구현 근거

- [인증과 보안 상세 문서](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/auth-security.md)
- [SecurityConfig](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/global/security/config/SecurityConfig.java)
- [JwtFilter](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/global/security/jwt/JwtFilter.java)
- [Axios 공통 인증 처리](https://github.com/hwaiplay/sadari/blob/master/src/main/frontend/src/app/api/axios.ts)
- [[계정 수명주기와 정책|Account-Lifecycle-and-Policies]]
