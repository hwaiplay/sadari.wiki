# 로컬 개발 환경

## 사전 준비

| 도구 | 기준 |
| --- | --- |
| Java | 17 |
| Node.js | 24 권장, CI 기준 |
| npm | Frontend Lockfile과 호환되는 버전 |
| MySQL | 8.4 |
| Redis | 7 |
| Docker | 운영과 유사한 Container 검증 시 필요 |

Kakao OAuth·도서 검색, Firebase, Database와 파일 저장소 설정값이 별도로 필요합니다. 실제 Secret은 저장소에 Commit하지 않습니다.

## 저장소 받기

```bash
git clone https://github.com/hwaiplay/sadari.git
cd sadari
```

## Database 준비

빈 MySQL Database에 스키마, 기준정보와 저장 Routine을 순서대로 적용합니다. 자세한 절차는 [[데이터베이스 초기 구축|Database-Bootstrap]]을 참고합니다.

## Backend 실행

로컬 Profile 설정을 준비한 뒤 실행합니다.

```bash
./gradlew bootRun --args='--spring.profiles.active=loc'
```

Windows에서는 다음 명령을 사용할 수 있습니다.

```powershell
.\gradlew.bat bootRun --args='--spring.profiles.active=loc'
```

`application-loc.yml`과 환경변수에는 실제 개발 환경 값을 사용하되 공개 문서와 Git에 Secret을 남기지 않습니다.

## Frontend 실행

```bash
cd src/main/frontend
npm install
npm run dev
```

Vite 개발 서버는 Backend API와 Cookie·CORS·CSRF 조건이 맞아야 합니다. Frontend Domain과 Backend Domain 설정을 함께 확인합니다.

## 주요 검증 명령

### Backend

```bash
./gradlew test
./gradlew bootWar -PfrontendInstallCommand=ci
```

### Frontend

```bash
cd src/main/frontend
npm run lint
npx tsc --noEmit
npm run build
```

## Docker Compose

```bash
cp .env.example .env
docker compose up --build
```

현재 Compose는 애플리케이션과 Redis를 실행합니다. MySQL은 `DB_URL`이 가리키는 별도 인스턴스가 필요합니다. Firebase Service Account 파일과 `.env`는 Commit하지 않습니다.

## 자주 확인할 위치

| 대상 | 경로 |
| --- | --- |
| Backend 설정 | `src/main/resources/application-*.yml` |
| Frontend 앱 | `src/main/frontend/src` |
| Mapper XML | 각 도메인의 `mapper` 디렉터리 |
| 메시지 | Backend와 Frontend 메시지 Properties |
| DB 스크립트 | `scripts/db/mysql` |
| 정책·설계 | `docs` |

## 문제 해결 순서

1. 활성 Spring Profile과 환경변수를 확인합니다.
2. MySQL·Redis 연결과 Port를 확인합니다.
3. Frontend Origin, Backend CORS와 Cookie `SameSite`를 확인합니다.
4. 상태 변경 `403`이면 CSRF 조회와 Header를 확인합니다.
5. Push 문제는 Service Worker, Firebase 공개 설정과 서버 자격 증명을 분리해 확인합니다.
6. 파일 문제는 `STORAGE_PROVIDER`와 Local Root 또는 S3 설정을 확인합니다.

## 관련 페이지

- [[데이터베이스 초기 구축|Database-Bootstrap]]
- [[테스트와 품질|Testing-and-Quality]]
- [[배포와 운영|Deployment-and-Operations]]
