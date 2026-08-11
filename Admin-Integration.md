# 관리자 서비스 연동

## 연동 원칙

사용자 서비스와 관리자 서비스는 업무 API를 직접 호출하지 않습니다. 공유 MySQL 테이블을 사용하되 쓰기와 읽기 책임을 분리합니다.

```mermaid
flowchart LR
    ADMIN[관리자 서비스] -->|운영 설정 작성| TABLES[(공유 운영 테이블)]
    TABLES -->|설정 소비| USER[사용자 서비스]
    USER -->|실행 로그 작성| LOGS[(스케줄러 로그)]
    LOGS -->|조회| ADMIN
    ADMIN -->|회원 상태 Outbox| EVENT[(TB_EVTBOX)]
    EVENT --> USER
    USER --> REDIS[(Redis 상태 반영)]
```

## 테이블별 책임

| 데이터 | 관리자 서비스 | 사용자 서비스 |
| --- | --- | --- |
| `TM_CODEXM`, `TB_CODEXD` | 코드와 표시값 관리 | 상태 검증, 선택지, 알고리즘 입력 |
| `TB_ALTEMP` | 알림 템플릿 관리 | 템플릿 치환과 알림 생성 |
| `TM_URMENU` | 최대 3단계 사용자 메뉴 관리 | Header와 재귀 메뉴 Tree 조회 |
| `CT_NOTICE`, `CT_POPUPX` | 공지·팝업 등록과 배포 | 사용자 화면 노출 |
| `TL_SCLOGX`, `TL_SCFAIL` | 실행 결과 조회 | 스케줄러 결과 기록 |
| `TB_EVTBOX` | 사용자 상태 변경 Event 기록 | Redis 반영 후 성공 Event 삭제 |

## 공통코드 변경 전파

사용자 백엔드와 프론트 공통코드는 일부 영역에서 10분 캐시를 사용합니다. 관리자 변경이 모든 화면에 즉시 반영된다고 가정하지 않습니다. 상태·정책 변경은 캐시 TTL, 무효화 방식과 서버 재검증 위치를 함께 확인합니다.

## 회원 상태 Outbox

관리자가 회원 상태를 변경할 때 DB 변경과 Redis 갱신을 하나의 원격 트랜잭션으로 묶을 수 없습니다.

1. 관리자 서비스가 사용자 상태와 Event를 같은 DB 트랜잭션에 기록합니다.
2. 사용자 서비스 Scheduler가 처리 가능한 Event를 조회합니다.
3. Redis 사용자 상태를 반영합니다.
4. 성공한 Event만 삭제합니다.
5. 실패 Event는 다음 실행에서 재시도합니다.

이 방식은 관리자 요청 중 Redis 장애가 발생해 DB와 Cache 상태가 영구적으로 어긋나는 상황을 줄입니다.

## 관리자 인증과 권한

관리자 서비스는 사용자 OAuth와 분리된 인증 체계를 사용합니다. Redis Session과 메뉴별 조회·쓰기·삭제 권한을 조합합니다. 권한 그룹은 `TM_AUTHXM`, `TM_ADMENU`, `TB_AUTHMN`으로 구성합니다.

현재 개선 과제는 다음과 같습니다.

- 관리자 비밀번호 Hash를 BCrypt 또는 Argon2로 전환합니다.
- 권한 그룹 변경 시 기존 관리자 Session을 즉시 무효화합니다.
- 신규 관리 API가 Security와 메뉴 권한 검사에 모두 등록되었는지 자동 검증합니다.

## 구현 근거

- [관리자 연동 상세 문서](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/admin-user-integration.md)
- [사용자 서비스 저장소](https://github.com/hwaiplay/sadari)
- [관리자 서비스 저장소](https://github.com/vellahw/sadari-admin)
- [[알림과 스케줄러|Notifications-and-Schedulers]]
- [[용어와 공통코드|Glossary-and-Codes]]
