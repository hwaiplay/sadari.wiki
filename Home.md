# Sadari 프로젝트 Wiki

> 읽고, 기록하고, 함께 성장하는 독서 기록 플랫폼

Sadari Wiki는 사용자용 React PWA와 Spring Boot API, 관리자 서비스와 운영 인프라를 한곳에서 이해하기 위한 개발 문서입니다. 현재 저장소 구현을 기준으로 작성했으며, 설계 제안은 구현 완료 기능과 구분해 표시합니다.

## 한눈에 보기

| 관점 | 현재 구현 |
| --- | --- |
| 제품 | 도서 검색, 독서 기록, 주·월·연 목표, 소셜, 댓글, 독서 모임, 알림과 PWA 푸시 |
| 백엔드 | Java 17, Spring Boot 4.0.3, Spring MVC, Spring Security, MyBatis |
| 데이터 | MySQL 8.4, Redis 7, 공통코드 기반 업무 상태, 운영 테이블 공유 |
| 프론트엔드 | React 19, TypeScript 5.9, Vite 7, TanStack Query, Zustand |
| 배포 | Gradle, 멀티 스테이지 Docker, GHCR, GitHub Actions, EC2 Docker Compose |
| 품질 | Java 154개, Controller 19개, Mapper XML 23개, `@Test` 메서드 102개 |

위 소스 수치는 2026년 8월 11일 현재 저장소에서 계산한 값이며 운영 성능 지표가 아닙니다.

## 추천 열람 순서

### 처음 프로젝트를 보는 경우

1. [[프로젝트 개요|Project-Overview]]
2. [[시스템 아키텍처|System-Architecture]]
3. [[도메인과 API 안내|Domain-and-API-Guide]]
4. [[로컬 개발 환경|Local-Development]]

### 백엔드 설계를 보는 경우

1. [[백엔드와 데이터 설계|Backend-and-Data]]
2. [[인증과 보안|Authentication-and-Security]]
3. [[알림과 스케줄러|Notifications-and-Schedulers]]
4. [[성능과 알고리즘|Performance-and-Algorithms]]

### 운영과 배포를 보는 경우

1. [[관리자 서비스 연동|Admin-Integration]]
2. [[데이터베이스 초기 구축|Database-Bootstrap]]
3. [[배포와 운영|Deployment-and-Operations]]
4. [[테스트와 품질|Testing-and-Quality]]

## 설계 하이라이트

- 마이페이지 독서 요약을 최대 19개 SQL에서 집계 1회와 통합 목록 1회로 줄였습니다.
- Kakao OAuth, JWT Cookie, CSRF Token, Redis 세션 메타데이터와 로그아웃 블랙리스트를 결합했습니다.
- 도서와 독후감을 하나의 트랜잭션으로 등록하고 외부 푸시는 커밋 이후에 실행합니다.
- 알림 템플릿, 메뉴, 공통코드와 스케줄러 상태를 관리자 서비스에서 운영합니다.
- 이미지 시그니처, 디코더, 해상도와 EXIF 방향을 검증하고 재인코딩합니다.
- 독서 모임 가입과 초대 승인 시 행 잠금으로 정원 경쟁을 제어합니다.
- 비속어 탐지에는 Aho-Corasick, 표지 색상 매칭에는 CIELAB 색차를 적용했습니다.

## 빠른 링크

- [사용자 서비스 저장소](https://github.com/hwaiplay/sadari)
- [관리자 서비스 저장소](https://github.com/vellahw/sadari-admin)
- [프로젝트 README](https://github.com/hwaiplay/sadari/blob/master/README.md)
- [정책 문서 모음](https://github.com/hwaiplay/sadari/tree/master/docs/policies)
- [포트폴리오 기술 문서](https://github.com/hwaiplay/sadari/tree/master/docs/portfolio)
- [GitHub Actions](https://github.com/hwaiplay/sadari/actions)

## 문서 기준

- 기준일: 2026년 8월 11일
- 구현 근거: `master` 저장소의 코드, SQL, 설정과 `docs` 문서
- 비밀정보: 환경변수 이름만 기록하고 실제 값은 기록하지 않습니다.
- 상태 구분: 구현된 기능과 향후 설계 또는 개선 과제를 같은 사실처럼 섞지 않습니다.
