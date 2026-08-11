# 시스템 아키텍처

## 논리 구성

```mermaid
flowchart LR
    USER[사용자] --> PWA[React PWA]
    ADMIN[관리자] --> ADMINAPP[Sadari Admin]
    PWA --> API[Spring Boot API]
    KAKAO[Kakao OAuth와 Book API] --> API
    API --> MYSQL[(MySQL 8.4)]
    ADMINAPP --> MYSQL
    MYSQL --> OUTBOX[회원 상태 Outbox]
    OUTBOX --> SCHEDULER[제한 배치와 재시도]
    SCHEDULER --> REDIS[(Redis 7)]
    API <--> REDIS
    API --> STORAGE[Private S3 또는 Local Storage]
    API --> FCM[Firebase Cloud Messaging]
    ACTIONS[GitHub Actions] --> GHCR[GHCR]
    GHCR --> EC2[EC2 Docker Compose]
```

## 요청 경계

### 브라우저와 API

React PWA는 공통 Axios Client로 API를 호출합니다. HTTP 2xx만으로 업무 성공을 판단하지 않고 공통 `ResultData.code`를 확인합니다. Cookie 인증을 사용하므로 상태 변경 요청에는 CSRF Header가 필요합니다.

### API와 데이터베이스

Controller는 입력과 인증 사용자를 Service에 전달하고, Service가 트랜잭션 경계와 도메인 정책을 관리합니다. Mapper 인터페이스와 XML이 업무 SQL을 분리합니다.

### 데이터베이스와 외부 시스템

DB 커밋과 외부 시스템 성공 시점을 동일하게 가정하지 않습니다.

- 알림 DB 커밋 뒤에 FCM 푸시를 발송합니다.
- DB가 새 파일을 참조한 뒤 이전 파일을 삭제합니다.
- DB 롤백 시 요청 중 먼저 생성된 파일을 정리합니다.
- 관리자 회원 상태 변경은 Outbox에 남겨 Redis 반영을 재시도합니다.

## 대표 흐름

### 독후감 등록

```mermaid
sequenceDiagram
    participant UI as React PWA
    participant API as Report Service
    participant DB as MySQL
    participant PUSH as FCM
    UI->>API: 도서와 독후감 등록 요청
    API->>DB: 도서 마스터 확인 또는 등록
    API->>DB: 독후감 등록
    DB-->>API: 트랜잭션 커밋
    API->>PUSH: 필요한 알림 푸시 발송
    API-->>UI: ResultData 응답
```

### 로그인과 인증 갱신

```mermaid
sequenceDiagram
    participant UI as React PWA
    participant K as Kakao OAuth
    participant API as Auth API
    participant R as Redis
    UI->>K: 로그인 및 동의
    K-->>API: OAuth callback
    API->>R: Refresh Token과 사용자 상태 저장
    API-->>UI: HttpOnly 인증 Cookie
    UI->>API: 보호 API 요청과 CSRF Header
    API->>R: 토큰과 계정 상태 검증
```

## 배포 구성

GitHub Actions는 패키징 검증, GHCR 이미지 게시, EC2 배포를 순차 실행합니다. EC2에서는 애플리케이션과 Redis를 Docker Compose로 실행하고 MySQL은 외부 연결 설정을 사용합니다.

## 관련 페이지

- [[인증과 보안|Authentication-and-Security]]
- [[알림과 스케줄러|Notifications-and-Schedulers]]
- [[배포와 운영|Deployment-and-Operations]]
- [프로젝트 아키텍처 근거](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/project-overview.md)
