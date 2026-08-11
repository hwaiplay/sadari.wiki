# 용어와 공통코드

## 핵심 용어

| 용어 | 의미 |
| --- | --- |
| 독후감 | 사용자의 도서 읽기 상태, 기간, 별점, 기록과 공개 범위를 담은 데이터 |
| 독서 목표 | ISO 주, Calendar 월과 연도 단위의 목표 권수 |
| 공개 프로필 | 다른 사용자가 공개 범위 안에서 조회하는 Profile과 독서 활동 |
| 알림 상황 | 어떤 업무 Event가 어떤 Template과 이동 경로를 사용하는지 구분하는 Code |
| 사용자 메뉴 | 관리자가 노출과 계층을 제어하는 최대 3단계 Navigation |
| Outbox | DB 변경 뒤 외부 Cache 반영 실패를 재시도하기 위한 Event Table |
| 임시 이미지 | 최종 Profile 저장 전 사용자 전용 비공개 저장소의 Preview 원본 |
| 삭제 유예 | `DELETE_PENDING` 상태에서 물리 삭제 전 취소 가능한 기간 |

## 독서 상태

| Code | 의미 | 주요 기준 |
| --- | --- | --- |
| `READ` | 읽는 중 | 목표 독서 기간 사용, 기록 선택 |
| `DONE` | 읽기 완료 | 종료일과 별점 저장 가능 |
| `STOP` | 읽기 중단 | 중단일을 종료일로 처리 |

실제 활성 Code와 표시명은 `READ_STAT` 공통코드 그룹을 조회합니다.

## 목표 유형

| Code | 저장 Key | 예시 |
| --- | --- | --- |
| `WEEK` | ISO Week-based Year와 주차 `YYYYWW` | `202633` |
| `MONT` | 연월 `YYYYMM` | `202608` |
| `YEAR` | 연도와 `00` `YYYY00` | `202600` |

주간은 연말·연초 경계에서 Calendar Year가 아니라 ISO Week-based Year를 사용합니다.

## 계정 상태

| Code | 의미 |
| --- | --- |
| `ACTIVE` | 정상 사용자 |
| `WITHDRAWN` | 비활성화 사용자 |
| `DELETE_PENDING` | 영구 삭제 유예 사용자 |
| `UNLINK_PENDING` | 외부 OAuth 연결 해제 재처리 이력 상태 |

계정 상태의 접근·보존·복구 기준은 [[계정 수명주기와 정책|Account-Lifecycle-and-Policies]]을 따릅니다.

## 주요 공통코드 그룹

| 그룹 | 소비 영역 |
| --- | --- |
| `READ_STAT` | 독후감 상태와 검증 |
| `BOOK_COLR` | 달력과 표지 색상 |
| `FOLW_STAT` | 팔로우 관계 |
| `ALIM_SITU` | 알림 상황과 화면 표시 |
| `SCHD_CODE` | 스케줄러 실행 제어 |
| `BADX_WORD` | 차단 단어 사전 |
| `EXCP_WORD` | 정상 표현 예외 사전 |
| `NICK_SUBJ` | Nickname 주어 후보 |
| `NICK_PRED` | Nickname 서술어 후보 |
| `NICK_ANML` | Nickname 동물 후보 |
| `CATE_CODE` | 관심분야와 독서 모임 Category |

## Table 접두사

| 접두사 | 의미 | 예시 |
| --- | --- | --- |
| `CT_` | 사용자에게 노출되는 운영 Content | `CT_NOTICE`, `CT_POPUPX` |
| `TM_` | Master | `TM_USERXM`, `TM_REPORT` |
| `TB_` | 파생·관계 Data | `TB_FOLLOW`, `TB_LIKEXX` |
| `TH_` | History | `TH_USWTHD`, `TH_USSPND` |
| `TL_` | Log | `TL_SCLOGX`, `TL_SCFAIL` |

## 공통코드 변경 주의

- Server 불변식까지 공통코드로 이동하지 않습니다.
- Code 삭제 전에 Backend, Frontend와 관리자 사용처를 검색합니다.
- 사용자 Frontend와 비속어 사전은 Cache TTL로 변경이 늦게 보일 수 있습니다.
- 운영 변경은 `scripts/db/mysql/output/02-admin-insert.sql` 원본에도 반영합니다.
- Table·Column 변경은 DDL과 Table 명세 Spreadsheet를 함께 갱신합니다.

## 구현 근거

- [공통코드 관리 Source](https://github.com/hwaiplay/sadari/tree/master/src/main/java/org/our/sadari/global/common/code)
- [정책 문서 목록과 주요 Code](https://github.com/hwaiplay/sadari/blob/master/docs/policies/README.md)
- [MySQL Schema](https://github.com/hwaiplay/sadari/blob/master/scripts/db/mysql/01-create.sql)
- [[백엔드와 데이터 설계|Backend-and-Data]]
