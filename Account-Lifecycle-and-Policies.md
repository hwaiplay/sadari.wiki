# 계정 수명주기와 정책

## 상태 모델

| 상태 | 의미 | 접근과 복구 |
| --- | --- | --- |
| `ACTIVE` | 정상 사용자 | 일반 기능 사용 가능 |
| `WITHDRAWN` | 계정 비활성화 | 재로그인으로 `ACTIVE` 전환 가능 |
| `DELETE_PENDING` | 영구 탈퇴 유예 | 기본 30일 안에 본인 재인증으로 취소 가능 |
| 물리 삭제 완료 | 회원과 삭제 대상 데이터 제거 | 복구 불가 |

비활성화 뒤 재로그인으로 계정 상태가 복구되어도 비공개·삭제·중지된 독후감, 댓글, 알림과 Push Subscription은 자동 복원하지 않습니다.

## 민감 작업 재인증

1. 사용자가 비활성화 또는 영구 탈퇴를 선택합니다.
2. 서버가 일회성 재인증 `state`를 Redis에 10분 TTL로 저장합니다.
3. Kakao OAuth Callback에서 같은 Kakao 계정인지 확인합니다.
4. `state`를 소비해 재사용을 막습니다.
5. 외부 연결 해제가 성공한 경우에만 내부 회원 상태를 변경합니다.

외부 연결 해제가 실패하면 `UNLINK_PENDING` 이력을 남기고 계정 제한 상태로 전환하지 않습니다.

## 비활성화 처리

- 사용자 상태를 `WITHDRAWN`으로 변경합니다.
- 독후감 공개 범위를 제한합니다.
- 댓글을 삭제 상태로 처리합니다.
- 사용자 알림과 Push Subscription을 중지 또는 정리합니다.
- 로그인 세션과 인증 Token을 무효화합니다.
- 재로그인 시 상태는 복구할 수 있지만 파생 데이터는 자동 복원하지 않습니다.

## 영구 탈퇴 처리

- 사용자 상태를 `DELETE_PENDING`으로 변경합니다.
- 기본 30일 유예기간을 적용합니다.
- 유예기간 안에는 본인 재인증으로 취소할 수 있습니다.
- 유예기간이 지난 사용자는 삭제 스케줄러가 제한 건수로 처리합니다.
- 파일과 사용자 데이터 정리의 성공·실패를 실행 이력에 남깁니다.
- 물리 삭제가 끝난 계정과 삭제 대상 데이터는 복구하지 않습니다.

## 데이터별 기준

| 데이터 | 비활성화 | 영구 삭제 완료 |
| --- | --- | --- |
| 독후감 | 비공개 처리, 자동 복원 없음 | 삭제 정책 적용 |
| 댓글·좋아요 | 공개 흐름에서 제외 | 삭제 또는 비식별 정책 적용 |
| 팔로우 | 소셜 노출 중지 | 관계 제거 |
| 알림·푸시 | 삭제·중지 | 구독과 사용자 알림 제거 |
| 독서 모임 | 공개·권한 제한 | 회원·권한 정책에 따라 정리 |
| 로그인 이력 | 감사 목적 보존 | 비식별 보존 기준 적용 |
| 탈퇴 이력 식별값 | 복구 불가 Hash | 재가입·감사 정책 범위에서 보존 |

## 정책 문서 지도

| 정책 | 내용 |
| --- | --- |
| 계정 인증 | OAuth, Token, Cookie와 상태 접근 |
| 사용자 정지 | 정지 사유, 기간과 제한 화면 |
| 계정 탈퇴 | 비활성화, 유예 삭제, 복구와 보존 |
| 독후감 | 상태, 기간, 공개, 별점과 기록 |
| 독서 목표 | 주·월·연 목표와 수정 제한 |
| 소셜·댓글 | 공개 범위, 팔로우, 좋아요와 댓글 |
| 알림·푸시 | 템플릿, 발송, 구독과 실패 처리 |
| 파일 | 업로드, 검증, 저장과 정리 |
| 독서 모임 | 공개, 가입, 권한, 정원과 탈퇴 영향 |

## 단일 기준 문서

계정 비활성화와 영구 탈퇴의 기준 문서는 `docs/policies/withdrawal-policy.md`입니다. 신규 기능이 사용자 데이터를 만들거나 공개 범위를 확장하면 이 정책과 해당 기능 정책을 함께 갱신해야 합니다.

## 구현 근거

- [계정 수명주기 기준 정책](https://github.com/hwaiplay/sadari/blob/master/docs/policies/withdrawal-policy.md)
- [정책 문서 목록](https://github.com/hwaiplay/sadari/blob/master/docs/policies/README.md)
- [탈퇴 Service](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/user/service/UserWithdrawalServiceImpl.java)
- [영구 삭제 Service](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/global/scheduler/service/UserHardDeleteServiceImpl.java)
