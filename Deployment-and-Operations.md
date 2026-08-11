# 배포와 운영

## Pipeline 개요

```mermaid
flowchart LR
    PR[Pull Request] --> VERIFY[Gradle와 React 패키징 검증]
    PUSH[main Push 또는 수동 실행] --> VERIFY
    VERIFY --> IMAGE[멀티 스테이지 Docker Build]
    IMAGE --> GHCR[GHCR Push]
    GHCR --> BUNDLE[배포 Bundle 생성]
    BUNDLE --> EC2[EC2 전송]
    EC2 --> COMPOSE[Docker Compose 갱신]
    COMPOSE --> HEALTH[HTTP Health 확인]
```

## Workflow 단계

### Verify

- Temurin Java 17과 Node.js 24를 준비합니다.
- npm Lockfile 기준으로 Frontend를 Build합니다.
- Gradle `bootWar`로 React 정적 자산과 Backend 패키지를 검증합니다.
- 현재 CI에서는 독립 Test Profile이 없어 `-x test`를 사용합니다.

### Publish

- Docker Buildx와 GitHub Actions Cache를 사용합니다.
- Commit SHA Tag와 `latest` Tag를 GHCR에 게시합니다.
- Image Source와 Revision Label을 기록합니다.

### Deploy

- Secret과 Variable의 필수값을 검증합니다.
- `.env`, Compose와 Firebase 자격 증명 파일을 배포 Bundle로 만듭니다.
- SSH Host Key를 등록하고 EC2의 `~/sadari`로 전송합니다.
- GHCR에 로그인해 새 Image를 Pull합니다.
- `docker compose up -d --remove-orphans`로 갱신합니다.
- 최대 2분 동안 Loopback HTTP 응답을 확인합니다.
- 실패하면 Container 상태와 최근 Application Log를 출력합니다.

## Container 구성

멀티 스테이지 Docker Build는 Frontend와 Backend Build 환경을 Runtime Image에서 분리합니다. Runtime에는 Java 17 실행 환경과 최종 WAR·정적 자산만 포함합니다.

Docker Compose는 다음 서비스를 관리합니다.

| Service | 역할 |
| --- | --- |
| `app` | Spring Boot API와 React 정적 자산 |
| `redis` | 인증 상태, Token, Cache와 Session Metadata |

MySQL은 Compose 외부의 `DB_URL`로 연결합니다. 파일 저장소는 `STORAGE_PROVIDER`로 Local 또는 S3를 선택합니다.

## Secret과 Variable

### Secret

- Database URL, 사용자와 비밀번호
- JWT Secret
- Kakao Key
- Firebase Service Account와 Web 설정
- AWS 자격 증명
- EC2 SSH 접속 정보
- GHCR 읽기 Token

### Variable

- Application과 SSH Port
- HikariCP 연결·Pool 설정
- JWT 유효시간
- 영구 탈퇴 유예일
- Upload 크기 제한
- Cookie `Secure`와 `SameSite`
- Log Level
- 파일 저장소 Provider, Region과 Endpoint

실제 값은 Wiki, Source와 Log에 기록하지 않습니다.

## 운영 점검

```bash
docker compose ps
docker compose logs --tail=200 app
curl --fail http://127.0.0.1:<APP_PORT>/
```

- 새 Image가 기대한 Commit SHA인지 확인합니다.
- Application과 Redis 상태를 확인합니다.
- Database와 외부 API 연결 실패를 확인합니다.
- Secret File 권한이 `600`인지 확인합니다.
- 배포 전후 알림, 로그인과 정적 Frontend를 Smoke Test합니다.

## Rollback 원칙

1. 장애 범위가 Application Image인지 Database 변경인지 구분합니다.
2. 이전 정상 Commit SHA Image를 지정합니다.
3. Compose를 이전 Image로 갱신합니다.
4. HTTP와 핵심 기능을 다시 확인합니다.
5. Database 변경이 비호환이면 Application만 되돌리는 것으로 충분하지 않으므로 변경 중단 기준을 따릅니다.

## 현재 확인할 사항

2026년 8월 11일 GitHub Repository Metadata의 기본 Branch는 `master`이지만 Workflow Trigger는 `main`으로 설정되어 있습니다. 실제 배포 Branch 정책을 하나로 맞추기 전에는 자동 Trigger가 기대대로 실행되는지 확인해야 합니다.

## 개선 과제

- CI 독립 Test Profile과 Testcontainers를 도입합니다.
- Test를 필수 배포 Gate로 전환합니다.
- 정적 AWS Access Key를 IAM Role 또는 단기 자격 증명으로 전환합니다.
- 배포 실패 시 자동 Rollback과 Release 단위 관측성을 강화합니다.

## 구현 근거

- [GitHub Actions Workflow](https://github.com/hwaiplay/sadari/blob/master/.github/workflows/ci-cd.yml)
- [배포 설정 문서](https://github.com/hwaiplay/sadari/blob/master/docs/github-actions-deployment.md)
- [Dockerfile](https://github.com/hwaiplay/sadari/blob/master/Dockerfile)
- [Docker Compose](https://github.com/hwaiplay/sadari/blob/master/docker-compose.yml)
- [[테스트와 품질|Testing-and-Quality]]
