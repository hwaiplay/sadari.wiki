# 데이터베이스 초기 구축

## 기준 결과물

| 순서 | 파일 | 역할 |
| ---: | --- | --- |
| 1 | `scripts/db/mysql/01-create.sql` | Table, Key, Index와 제약조건 생성 |
| 2 | `scripts/db/mysql/output/02-admin-insert.sql` | 공통코드, 메뉴, 템플릿과 운영 기준정보 입력 |
| 3 | `scripts/db/mysql/routines.sql` | Function과 Procedure 생성 |

`03-reset-user-data.sql`은 사용자 데이터 초기화 용도이므로 신규 운영 구축의 기준정보 입력 파일로 사용하지 않습니다.

## 사전 조건

- MySQL 8.4
- `utf8mb4` 문자 집합
- 스키마 생성과 Routine 생성 권한
- Native Delimiter를 지원하는 실행 방식
- 운영 Secret과 분리된 Database 계정

## 실행 순서

1. 빈 `sadari` Database를 생성합니다.
2. 연결과 Client Encoding을 UTF-8로 확인합니다.
3. `01-create.sql` 전체를 실행합니다.
4. 생성된 Table, PK, FK와 Index를 확인합니다.
5. `02-admin-insert.sql` 전체를 실행합니다.
6. 공통코드, 메뉴, 템플릿과 한글 기준정보를 다시 조회합니다.
7. `routines.sql`을 Delimiter 포함 전체 Script로 실행합니다.
8. Function과 Procedure 목록과 호출 가능 여부를 확인합니다.

## PK 전략

- 사용자 서비스가 생성하는 주요 수치 Key는 MySQL `AUTO_INCREMENT`를 사용합니다.
- 관리자 서비스의 일부 Key는 애플리케이션 정책에 따라 발급합니다.
- 복합 업무 Key는 Table별 고유 제약조건으로 중복을 막습니다.
- 이력의 식별번호 보존이 필요한 경우 부모 물리 삭제가 값을 없애지 않도록 FK 정책을 구분합니다.

## 검증 항목

### 구조

- Table 수와 마지막 Table까지 생성되었는지 확인합니다.
- PK, FK, Unique Key와 업무 Index를 확인합니다.
- `TM_REPORT` 사용자·종료일 Index 등 주요 조회 경로를 확인합니다.

### 기준정보

- 공통코드 그룹과 세부코드 수를 확인합니다.
- 사용자·관리자 메뉴의 부모 Key와 정렬을 확인합니다.
- 알림 템플릿의 상황 코드, 사용 여부와 치환값을 확인합니다.
- 유니코드 대체 문자 또는 물음표로 한글이 깨지지 않았는지 확인합니다.

### Routine

- `DELIMITER` 변경과 복원이 포함된 전체 Script로 실행합니다.
- 팔로우 상태 Function과 사용자 삭제 Procedure 등 Routine을 확인합니다.
- Routine의 Definer와 실행 권한이 배포 환경에 맞는지 확인합니다.

## 변경 원칙

- 스키마 변경은 `01-create.sql`의 원본 `CREATE TABLE`에 반영합니다.
- 운영 기준정보 변경은 `02-admin-insert.sql`에 반영합니다.
- 임시 Migration 파일만 만들고 기준 Script 갱신을 생략하지 않습니다.
- Table이나 Column을 변경하면 Table 명세 Spreadsheet도 함께 동기화합니다.

## 구현 근거

- [MySQL 초기 구축 상세 절차](https://github.com/hwaiplay/sadari/blob/master/docs/operations/mysql-bootstrap.md)
- [Schema Script](https://github.com/hwaiplay/sadari/blob/master/scripts/db/mysql/01-create.sql)
- [Routine Script](https://github.com/hwaiplay/sadari/blob/master/scripts/db/mysql/routines.sql)
- [[백엔드와 데이터 설계|Backend-and-Data]]
