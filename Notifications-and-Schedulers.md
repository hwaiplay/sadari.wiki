# 알림과 스케줄러

## 알림 구성

```mermaid
flowchart LR
    ADMIN[관리자] --> TEMPLATE[(알림 템플릿)]
    DOMAIN[도메인 Service] --> ALIM[알림 Service]
    TEMPLATE --> ALIM
    ALIM --> DB[(사용자 알림)]
    DB --> COMMIT[트랜잭션 커밋]
    COMMIT --> FCM[FCM 푸시]
    FCM --> SW[PWA Service Worker]
    SW --> CENTER[알림센터]
```

## 템플릿 알림

관리자 서비스가 `TB_ALTEMP`에서 상황별 제목, 본문, 이동 경로와 사용 여부를 관리합니다. 사용자 서비스는 템플릿을 조회하고 업무 치환값을 적용해 `TB_ALIMXX`에 사용자 알림을 생성합니다.

템플릿이 없거나 비활성인 상황은 정책에 따라 알림 생성을 건너뜁니다. 운영자가 문구를 바꿀 수 있지만 치환 Key와 업무 상황 코드는 코드 계약과 일치해야 합니다.

## 중복 방지

동일 이벤트에서 알림이 반복 생성되지 않도록 수신자, 상황, 대상과 업무 식별값을 기준으로 중복을 제한합니다. 재시도 가능한 작업은 저장 여부를 먼저 확인한 뒤 후속 처리를 수행합니다.

## 커밋 후 푸시

FCM 발송은 DB 트랜잭션 성공을 대체하지 않습니다.

1. 알림 데이터를 DB에 저장합니다.
2. 트랜잭션 커밋을 확인합니다.
3. 활성 Push Subscription을 조회합니다.
4. FCM을 발송합니다.
5. 실패한 Subscription은 정책에 따라 정리합니다.

푸시 실패로 이미 커밋된 알림을 롤백하지 않습니다. 사용자는 알림센터에서 저장된 알림을 확인할 수 있습니다.

## 알림센터

- 목록 조회
- 미확인 알림 건수 조회
- 개별 또는 조건별 읽음 처리
- 전체 알림 삭제
- 알림 이동 경로 처리

Service Worker에서 알림을 클릭하거나 읽음 처리할 때도 Cookie와 CSRF 규칙을 따릅니다.

## 스케줄러 실행 제어

스케줄러는 `SCHD_CODE` 공통코드의 사용 여부를 확인해 운영자가 실행을 제어할 수 있습니다. 한 번에 처리할 최대 건수를 제한하고 성공·실패 건수를 분리합니다.

| 로그 | 내용 |
| --- | --- |
| `TL_SCLOGX` | 시작·종료 시각, 조회·성공·실패 건수, 처리 시간 |
| `TL_SCFAIL` | 실패 대상과 최소 원인 정보 |

관리자 서비스는 실행 로그 목록과 상세를 읽고 사용자 서비스는 실행 결과를 기록합니다.

## 현재 한계와 개선 방향

- 다중 인스턴스에서는 분산 락과 실행 소유권이 필요합니다.
- 대량 푸시는 비동기 Queue와 재시도·Dead Letter 정책이 필요합니다.
- 실패 로그의 개인정보와 보존 기간을 지속 점검해야 합니다.
- Outbox와 알림 재시도는 멱등 Key를 명시적으로 관리해야 합니다.

## 구현 근거

- [알림과 스케줄러 상세 문서](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/notification-scheduler.md)
- [알림 Service](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/alim/service/AlimServiceImpl.java)
- [Scheduler 패키지](https://github.com/hwaiplay/sadari/tree/master/src/main/java/org/our/sadari/global/scheduler)
- [[관리자 서비스 연동|Admin-Integration]]
