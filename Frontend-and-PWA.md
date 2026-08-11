# 프론트엔드와 PWA

## 기술 구성

| 역할 | 기술 |
| --- | --- |
| UI | React 19, React Router 7 |
| 언어 | TypeScript 5.9 |
| 빌드 | Vite 7 |
| 서버 상태 | TanStack Query 5 |
| 클라이언트 상태 | Zustand 5 |
| 스타일 | Vanilla Extract |
| HTTP | Axios |
| 푸시 | Firebase Web SDK, Service Worker |

## 상태 분리

서버에서 가져온 데이터는 React Query의 Query Key와 캐시를 사용하고, 인증·화면 제어처럼 앱 전역에서 공유하는 클라이언트 상태는 Zustand를 사용합니다. 계산 가능한 값은 중복 State로 저장하지 않습니다.

## API 성공 기준

공통 Client는 HTTP 상태만 보지 않고 `ResultData.code === 200`을 확인합니다. 실패 시 서버의 사용자 메시지를 공통 알림으로 전달하고, 원시 Axios 오류와 서버 Stack Trace는 화면에 노출하지 않습니다.

## 인증 복구 흐름

- Access Token 만료 시 진행 중인 Refresh Promise를 재사용합니다.
- Refresh 성공 뒤 원 요청을 한 번 재시도합니다.
- CSRF 불일치도 Token 재조회 후 한 번만 재시도합니다.
- 인증 갱신과 로그아웃 요청을 재발급 대상에서 제외해 무한 루프를 막습니다.

## 상태 변경 작업 보호

등록·수정·삭제·파일 업로드 중에는 공통 처리 중 모달과 화면 이동 가드를 적용합니다.

- 바깥 클릭과 Escape로 모달을 닫을 수 없습니다.
- 브라우저 뒤로가기와 PWA 스와이프를 History Guard로 제어합니다.
- 여러 요청이 겹치면 마지막 요청이 끝날 때까지 보호를 유지합니다.
- 성공·실패 알림보다 먼저 Guard를 해제합니다.
- 클라이언트 취소가 서버 저장 취소를 보장하지 않으므로 처리 취소 버튼은 제공하지 않습니다.

## 프로필 이미지 흐름

모바일 메모리 한도를 고려해 브라우저에서 고해상도 원본을 직접 디코딩하지 않습니다. 원본을 사용자 전용 비공개 임시 저장소에 올리고 서버가 방향 보정과 축소를 마친 Preview를 화면에 표시합니다.

- 임시 선택본은 사용자와 이미지 유형에 종속됩니다.
- 재선택, 취소, 최종 저장, 로그아웃과 계정 상태 변경 시 정리합니다.
- 30분이 지나면 만료합니다.
- 앱 재시작 뒤에도 같은 사용자의 유효한 임시 선택본은 복원할 수 있습니다.

## PWA와 Service Worker

Service Worker는 정적 자산, 앱 업데이트와 웹 푸시 처리에 참여합니다. 등록이나 Firebase 준비가 실패해도 기본 웹 화면을 사용할 수 있게 실패 경로를 분리하고 준비 대기에 Timeout을 둡니다.

## 메시지와 접근성

- 메시지 Key와 기본 언어 문구를 분리해 다국어 확장을 준비합니다.
- 아이콘 버튼에는 `aria-label`을 제공합니다.
- 화면 이동은 Link, 동작 실행은 Button을 사용합니다.
- 목록 Key는 배열 순서가 아닌 도메인 식별값을 사용합니다.
- 로딩, 빈 결과, 오류, 비활성과 권한 거부 상태를 별도로 다룹니다.

## 구현 근거

- [프론트엔드 경험 상세 문서](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/frontend-experience.md)
- [Axios 공통 Client](https://github.com/hwaiplay/sadari/blob/master/src/main/frontend/src/app/api/axios.ts)
- [상태 변경 Guard](https://github.com/hwaiplay/sadari/blob/master/src/main/frontend/src/app/navigation/blockingOperation.ts)
- [Service Worker 등록](https://github.com/hwaiplay/sadari/blob/master/src/main/frontend/src/app/pwa/registerServiceWorker.ts)
- [Firebase Messaging](https://github.com/hwaiplay/sadari/blob/master/src/main/frontend/src/app/pwa/firebaseMessaging.ts)
