# 독서 모임

## 구현 상태

현재 Controller와 Service에서 확인되는 구현 범위는 다음과 같습니다.

- 내 모임과 공개 모임 목록 조회
- 모임 상세 조회와 모임 개설
- 공개 모임 즉시 가입 또는 승인 신청
- 모임장 초대 후보 조회와 초대 발송
- 받은 초대 수락·거절
- 보낸 초대 취소
- 가입 신청 목록과 승인·거절
- 관심분야 기반 공개 모임 추천 정렬

회차 독서, 목표 판정, 모임장 선거, 투표, 채팅과 고급 운영 화면은 상세 설계 문서에 포함되어 있으나 현재 API 구현 여부를 개별 확인한 뒤 확장해야 합니다.

## 주요 데이터

| 테이블 | 역할 |
| --- | --- |
| `TM_CLUBXM` | 모임 기본 정보와 공개·가입·정원 정책 |
| `TB_CLCATE` | 모임 관심분야 |
| `TB_CLMEMX` | 모임 회원, 역할과 가입 상태 |
| `TB_CLQUES` | 승인 가입 질문 |
| `TB_CLJOIN` | 가입 신청과 답변 |
| `TM_CLRNDX` | 모임 독서 회차 |
| `TB_CLPART` | 회차 참여와 독후감 연결 |

## 가입 방식

### 즉시 가입

공개 모임이 즉시 가입 방식이고 좌석이 남아 있으면 회원 행을 `ACTIVE`로 등록합니다.

### 승인 가입

가입 질문과 답변을 확인하고 `PENDING` 신청을 생성합니다. 모임장이 승인 또는 거절할 때 최신 신청 상태를 잠그고 결과를 한 트랜잭션으로 처리합니다.

### 초대 가입

모임장은 허용된 후보를 초대합니다. 만료되지 않은 `INVITED` 회원 행은 예약 좌석으로 계산하고, 수락하면 같은 행을 `ACTIVE`로 전환합니다.

## 정원 동시성

화면에서 본 잔여 좌석만 신뢰하지 않습니다.

```mermaid
flowchart TD
    REQUEST[가입·초대·승인 요청] --> LOCK[모임 행 SELECT FOR UPDATE]
    LOCK --> COUNT[ACTIVE와 유효 INVITED 좌석 재계산]
    COUNT -->|여석 있음| CHANGE[회원 또는 신청 상태 변경]
    COUNT -->|정원 초과| REJECT[업무 실패 응답]
    CHANGE --> COMMIT[트랜잭션 커밋]
```

초대 수락은 새 행을 추가하지 않고 예약 행을 전환하므로 좌석이 이중 차감되지 않습니다.

## 권한

- 모임장만 모임 수정, 초대, 신청 승인·거절을 실행합니다.
- Service가 로그인 사용자와 모임 소유권을 다시 확인합니다.
- 모임 회원 상태와 공개 범위는 화면 전달값만 신뢰하지 않습니다.

## 추천 정렬

사용자 관심분야와 모임 카테고리의 정확 일치 수를 집계해 공개 모임 추천 우선순위를 구성합니다. 관심분야가 없거나 일치 항목이 없을 때도 안정적인 보조 정렬을 유지해야 합니다.

## 계정 수명주기

비활성화 또는 탈퇴 사용자의 모임 공개 범위, 회원 상태, 초대와 모임장 권한은 계정 정책과 함께 처리합니다. 상세 기준은 [[계정 수명주기와 정책|Account-Lifecycle-and-Policies]]을 따릅니다.

## 구현 근거

- [독서 모임 Controller](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/readingClub/controller/ReadingClubController.java)
- [독서 모임 Service](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/readingClub/service/ReadingClubServiceImpl.java)
- [독서 모임 Mapper](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/readingClub/mapper/ReadingClubMapper.xml)
- [전체 설계 문서](https://github.com/hwaiplay/sadari/blob/master/docs/architecture/reading-club-design.md)
- [정책 결정 문서](https://github.com/hwaiplay/sadari/blob/master/docs/policies/reading-club-policy-decisions.md)
