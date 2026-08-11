# 도메인과 API 안내

## 공통 계약

대부분의 Controller는 다음 공통 응답을 사용합니다.

```json
{
  "code": 200,
  "message": "처리가 완료되었습니다.",
  "data": {}
}
```

- 인증 사용자는 `@AuthenticationPrincipal`로 서버가 결정합니다.
- 입력 DTO는 Jakarta Validation으로 검증합니다.
- Cookie 인증의 상태 변경 요청에는 CSRF Token이 필요합니다.
- Swagger UI와 OpenAPI 문서는 `ADMIN` 권한으로 제한합니다.

## API 영역

| 영역 | 기본 경로 | 주요 기능 |
| --- | --- | --- |
| 인증 | `/api/oauth` | Kakao 로그인, CSRF, Token 확인·갱신, 로그아웃 |
| 사용자 | `/api/user` | 내 정보, 온보딩, 관심분야, 프로필과 독서 목표 |
| 계정 제한 | `/api/user/suspension`, `/api/user/withdrawal` | 정지 상세, 탈퇴 재인증·상태·취소 |
| 도서·독후감 | `/api/book` | 도서 검색, 평점, 목록·상세, 독후감 CRUD |
| 소셜 | `/api/social` | 공개 프로필, 독서 요약, 팔로우, 좋아요 |
| 댓글 | `/api/reply` | 댓글 CRUD와 좋아요 |
| 독서 모임 | `/api/reading-clubs` | 내 모임, 탐색, 개설, 가입, 초대와 신청 관리 |
| 알림 | `/api/alim` | 알림 목록, 미확인 건수, 읽음, 전체 삭제 |
| 푸시 | `/api/push` | 공개 설정 조회, 구독 등록·삭제 |
| 운영 콘텐츠 | `/api/notices`, `/api/popup-content`, `/api/user-menu` | 공지, 팝업, 사용자 메뉴 |
| 공통코드 | `/api/code` | 코드 그룹 또는 전체 코드 조회 |

## 대표 Endpoint

### 독서 요약과 목표

| Method | Path | 역할 |
| --- | --- | --- |
| `GET` | `/api/user/monthly-reading-summary` | 기간별 독서량·목표·달성 횟수와 목록 조회 |
| `PUT` | `/api/user/reading-goal` | 주·월·연 목표 저장 |
| `POST` | `/api/user/reading-goal/previous` | 이전 기간 목표 복사 |
| `GET` | `/api/user/reading-calendar` | 독서 달력 조회 |

### 독서 모임

| Method | Path | 역할 |
| --- | --- | --- |
| `GET` | `/api/reading-clubs/mine` | 내가 참여한 모임 조회 |
| `GET` | `/api/reading-clubs` | 공개 모임 탐색 |
| `POST` | `/api/reading-clubs` | 모임 개설 |
| `POST` | `/api/reading-clubs/{clubNumb}/memberships` | 공개 모임 가입 또는 신청 |
| `POST` | `/api/reading-clubs/{clubNumb}/invitations` | 모임장 초대 |
| `PUT` | `/api/reading-clubs/{clubNumb}/applications/{applNumb}` | 가입 신청 승인·거절 |

### 계정 수명주기

| Method | Path | 역할 |
| --- | --- | --- |
| `POST` | `/api/user/withdrawal/reauth` | 민감한 탈퇴 작업 전 Kakao 재인증 시작 |
| `GET` | `/api/user/withdrawal/status` | 탈퇴 예약과 외부 연결 해제 상태 조회 |
| `POST` | `/api/user/withdrawal/cancel` | 유예기간 안의 영구 탈퇴 취소 |

## 호환성 메모

일부 기존 `/api/book` Endpoint에는 camelCase와 동사형 경로가 남아 있습니다. 현재 구현을 호출할 때는 Controller 선언을 기준으로 하며, 신규 API는 소문자 명사형과 하이픈 규칙을 적용합니다. 기존 경로 정리는 프론트 호출부와 함께 변경해야 하는 호환성 작업입니다.

## 구현 근거

- [Controller 패키지](https://github.com/hwaiplay/sadari/tree/master/src/main/java/org/our/sadari)
- [Spring Security 설정](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/global/security/config/SecurityConfig.java)
- [[인증과 보안|Authentication-and-Security]]
- [[용어와 공통코드|Glossary-and-Codes]]
