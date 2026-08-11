# 백엔드와 데이터 설계

## 계층 구조

```text
Controller
  └─ Service / ServiceImpl
       ├─ Mapper interface
       ├─ Mapper XML
       └─ 외부 연동 또는 저장소 추상화
```

- Controller는 인증 사용자와 요청값을 검증해 Service에 전달합니다.
- Service는 도메인 정책과 트랜잭션 경계를 관리합니다.
- Mapper XML은 조회 컬럼, 조인, 집계와 잠금을 명시합니다.
- 공통 응답은 `ResultData`, 업무 코드는 `ResultEnum`으로 통일합니다.

## 트랜잭션 원칙

Service 구현체는 조회 전용을 기본으로 하고 데이터 변경 메서드에 쓰기 트랜잭션을 선언합니다. 일부 단계가 실패하면 업무 변경 전체가 롤백되도록 경계를 Service에 둡니다.

### 도서와 독후감의 원자적 등록

1. 외부 도서 정보를 정규화합니다.
2. ISBN으로 `TM_BKINFO`를 조회합니다.
3. 도서가 없으면 도서 마스터를 등록합니다.
4. 기존 또는 신규 `BOOK_NUMB`를 독후감에 설정합니다.
5. `TM_REPORT`에 독후감을 등록합니다.
6. 예상 건수가 아니면 트랜잭션을 롤백합니다.

이 구조는 외부 검색 결과만 존재하고 내부 도서 마스터가 없는 상황에서도 고아 독후감과 중복 도서를 줄입니다.

## 주요 데이터 영역

| 영역 | 대표 테이블 | 역할 |
| --- | --- | --- |
| 사용자 | `TM_USERXM`, `TB_USINTR`, `TH_USWTHD`, `TH_USSPND` | 회원, 관심분야, 탈퇴·정지 이력 |
| 도서·독서 | `TM_BKINFO`, `TM_REPORT`, `TM_GOALXM` | 도서 마스터, 독후감, 기간 목표 |
| 소셜 | `TB_FOLLOW`, `TB_LIKEXX`, `TB_REPLXX` | 팔로우, 범용 좋아요, 댓글 |
| 알림·푸시 | `TB_ALTEMP`, `TB_ALIMXX`, `TB_PSHSUB` | 템플릿, 사용자 알림, 구독 |
| 운영 | `TM_CODEXM`, `TB_CODEXD`, `TM_URMENU`, `CT_NOTICE`, `CT_POPUPX` | 공통코드, 메뉴, 공지와 팝업 |
| 스케줄러 | `TL_SCLOGX`, `TL_SCFAIL` | 실행 결과와 실패 상세 |
| 독서 모임 | `TM_CLUBXM`, `TB_CLMEMX`, `TB_CLJOIN`, `TM_CLRNDX` 등 | 모임, 회원, 가입 신청, 회차 |

전체 스키마는 `scripts/db/mysql/01-create.sql`의 38개 `CREATE TABLE`을 기준으로 합니다.

## 공통코드의 역할

공통코드는 단순 SelectBox 값이 아니라 서버 검증과 알고리즘 입력에도 사용됩니다.

| 코드 그룹 | 활용 |
| --- | --- |
| `READ_STAT` | 독서 상태와 기간·평점 검증 |
| `BOOK_COLR` | 달력 색상과 표지 대표색 후보 |
| `FOLW_STAT` | 팔로우 관계 표시 |
| `ALIM_SITU` | 알림 상황과 아이콘 |
| `SCHD_CODE` | 스케줄러 실행 여부 |
| `BADX_WORD`, `EXCP_WORD` | 비속어와 예외 사전 |
| `NICK_SUBJ`, `NICK_PRED`, `NICK_ANML` | 신규 회원 닉네임 조합 |

운영자가 변경할 값은 공통코드로 관리하고, 데이터 무결성에 필요한 불변식은 Java 검증과 DB 제약조건에 둡니다.

## 소셜 모델

`TB_LIKEXX`는 `TAGT_TYPE`과 `TAGT_NUMB`로 독후감과 댓글 좋아요를 함께 표현합니다. Service는 허용된 대상 유형과 대상의 공개·삭제 상태를 확인하므로 범용 테이블이 임의 문자열 저장소가 되지 않게 제한합니다.

팔로우 버튼 상태는 양방향 관계를 고려해 MySQL 함수 `FN_GET_FOLW_STAT`에서 결정합니다. 화면마다 관계 판단을 반복하지 않습니다.

## 닉네임 동시성

신규 회원 닉네임은 공통코드 조합과 연월 순번을 사용합니다. `TB_NKSEQX`가 조합별 마지막 번호를 관리하고 최초 동시 등록 충돌은 `DuplicateKeyException` 뒤 갱신 재시도로 처리합니다.

## 구현 근거

- [백엔드와 데이터 상세 문서](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/backend-data.md)
- [MySQL 스키마](https://github.com/hwaiplay/sadari/blob/master/scripts/db/mysql/01-create.sql)
- [독후감 Service](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/report/service/ReportServiceImpl.java)
- [[용어와 공통코드|Glossary-and-Codes]]
