# 테스트와 품질

## 현재 테스트 자산

2026년 8월 11일 저장소 기준으로 `src/test`에는 29개 파일과 102개의 `@Test` 메서드가 있습니다.

| 영역 | 대표 검증 |
| --- | --- |
| 인증 | JWT, Redis Token, OAuth와 계정 상태 |
| 독후감 | 상태 검증, 독서 요약 요청과 Service 계약 |
| 파일 | 이미지 형식, 크기, 저장소와 Rollback 정리 |
| 표지 색상 | 외부 URL 제한, 이미지 분석과 색상 선택 |
| 비속어 | 일반·우회 표현, 예외어와 반복 문자 |
| 알림 | 템플릿, 중복 방지와 푸시 처리 |
| 스케줄러 | 제한 건수, 성공·실패 집계와 사용자 삭제 |
| 사용자 | Nickname 동시성, 관심분야와 탈퇴 흐름 |

## 로컬 검증

### Backend

```bash
./gradlew test
```

Application 패키지까지 확인할 때는 Frontend Build가 함께 실행됩니다.

```bash
./gradlew clean bootWar -PfrontendInstallCommand=ci
```

### Frontend

```bash
cd src/main/frontend
npm run lint
npx tsc --noEmit
npm run build
```

## CI의 현재 범위

GitHub Actions의 Verify Job은 React와 Spring Boot 패키징을 검사하지만 `-x test`를 사용합니다. Git에서 제외된 로컬 Profile과 외부 MySQL·Redis 의존성 때문에 전체 Test를 실행하지 않습니다.

따라서 다음 두 문장은 구분해야 합니다.

- CI Build 성공: Source와 Package Build가 성공했습니다.
- 전체 Test 성공: 별도 환경에서 `./gradlew test`가 성공해야 합니다.

## 문서 품질 기준

- 현재 구현을 설명하기 전에 Source, SQL과 설정을 확인합니다.
- 실측값, Source 계산값과 예상 효과를 구분합니다.
- 환경, 데이터 규모와 반복 횟수 없이 성능 수치를 일반화하지 않습니다.
- 실제 사용자 식별값, Secret과 운영 접속 정보를 기록하지 않습니다.
- 내부 Link와 구현 근거가 존재하는지 확인합니다.

## Code Review Checklist

### Java와 API

- Service 트랜잭션 경계가 업무 변경 전체를 포함하는지 확인합니다.
- Controller가 인증 사용자와 요청값을 신뢰 경계에서 검증하는지 확인합니다.
- `ResultData`, Swagger와 DTO 계약이 일치하는지 확인합니다.
- Method 이름은 프로젝트 접두사와 25자 제한을 따릅니다.

### SQL

- 사용자 입력은 Bind Parameter를 사용합니다.
- 필요한 Column만 조회하고 Index와 정렬을 확인합니다.
- Mapper ID, Java Method와 DTO Type이 일치합니다.
- DDL과 운영 기준정보 원본 Script를 함께 갱신합니다.

### Frontend

- `ResultData.code`와 실패 경로를 처리합니다.
- 상태 변경 중 중복 제출과 화면 이탈을 막습니다.
- Hook 의존성, TypeScript와 접근성을 확인합니다.
- API 계약 변경 시 Type, Query Key와 화면 사용처를 함께 수정합니다.

## 우선 개선 순서

1. CI 전용 `application-test.yml`을 구성합니다.
2. MySQL과 Redis를 Testcontainers 또는 CI Service로 격리합니다.
3. Unit·Integration Test를 필수 PR Gate로 전환합니다.
4. API Contract Test와 주요 Browser Flow를 추가합니다.
5. 운영 Traffic 기준 평균·P95·P99와 Error Rate를 수집합니다.

## 구현 근거

- [Test Source](https://github.com/hwaiplay/sadari/tree/master/src/test)
- [배포와 품질 상세 문서](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/deployment-quality.md)
- [CI Workflow](https://github.com/hwaiplay/sadari/blob/master/.github/workflows/ci-cd.yml)
- [[로컬 개발 환경|Local-Development]]
