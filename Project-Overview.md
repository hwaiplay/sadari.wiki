# 프로젝트 개요

## 해결하려는 문제

독서 경험은 도서 검색, 읽기 상태, 독후감, 목표, 사람과의 교류가 서로 다른 도구에 흩어지기 쉽습니다. Sadari는 이 흐름을 하나의 서비스로 연결합니다.

- Kakao 도서 검색 결과에서 읽을 책을 선택합니다.
- 읽는 중과 완료 상태, 기간, 별점과 독후감을 기록합니다.
- 주간·월간·연간 목표와 달성 현황을 확인합니다.
- 공개 프로필, 팔로우, 좋아요와 댓글로 기록을 공유합니다.
- 관심분야에 맞는 독서 모임을 찾고 가입·초대·승인 흐름을 처리합니다.
- 서비스 알림과 PWA 웹 푸시로 중요한 변화를 전달합니다.

## 두 애플리케이션의 역할

| 애플리케이션 | 책임 |
| --- | --- |
| 사용자 서비스 | 로그인, 도서, 독후감, 목표, 소셜, 독서 모임, 알림, 파일과 계정 수명주기 |
| 관리자 서비스 | 공통코드, 알림 템플릿, 사용자 메뉴, 사용자 상태, 팝업·공지와 스케줄러 운영 |

두 서비스는 업무 API를 직접 호출하는 대신 공유 운영 테이블의 쓰기 주체와 읽기 주체를 구분합니다. 사용자 상태처럼 Redis 반영이 필요한 변경은 Outbox로 전달해 일시 실패를 재시도합니다.

## 주요 기능 지도

| 도메인 | 사용자 기능 | 핵심 구현 |
| --- | --- | --- |
| 도서 | 검색, 평점, 표지 색상 | Kakao Book API, 평균 평점, 대표색 추출 |
| 독후감 | 읽기 상태, 기간, 별점, 공개 설정 | 도서·독후감 원자적 등록, 상태 검증 |
| 독서 목표 | 주·월·연 목표, 이전 목표 복사 | ISO 주차, 기간 경계, 조건부 집계 |
| 소셜 | 프로필, 팔로우, 좋아요, 댓글 | 공개 범위, 범용 반응 모델 |
| 독서 모임 | 개설, 탐색, 가입, 초대, 승인 | 권한, 정원, 행 잠금, 추천 정렬 |
| 알림 | 알림센터, 읽음 상태, 웹 푸시 | 템플릿, 중복 방지, 커밋 후 FCM |
| 계정 | 로그인, 비활성화, 탈퇴 예약·취소 | OAuth 재인증, Redis 상태, 유예 삭제 |

## 기술 선택

| 계층 | 기술 |
| --- | --- |
| API | Spring Boot 4.0.3, Spring MVC, Bean Validation, OpenAPI 3 |
| 인증 | Spring Security, Kakao OAuth 2.0, JJWT 0.13, Cookie와 CSRF |
| 데이터 | MySQL 8.4, MyBatis 4.0.1, HikariCP, Redis 7 |
| 프론트 | React 19, TypeScript 5.9, Vite 7, React Query, Zustand |
| 파일·메시징 | Private S3 또는 Local Storage, Firebase Admin, FCM |
| 전달 | Gradle, Docker, GitHub Actions, GHCR, EC2 |

## 저장소 구조

```text
sadari
├─ src/main/java/org/our/sadari   Spring Boot API와 도메인
├─ src/main/frontend              React PWA
├─ src/test                       서비스·보안·파일·스케줄러 테스트
├─ scripts/db/mysql               MySQL 스키마·초기 데이터·루틴
├─ docs                           정책·설계·성능·운영 문서
├─ .github/workflows              CI/CD 파이프라인
├─ Dockerfile                     멀티 스테이지 이미지 빌드
└─ docker-compose.yml             애플리케이션과 Redis 실행
```

## 관련 페이지

- [[시스템 아키텍처|System-Architecture]]
- [[도메인과 API 안내|Domain-and-API-Guide]]
- [[백엔드와 데이터 설계|Backend-and-Data]]
- [상세 프로젝트 개요](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/project-overview.md)
