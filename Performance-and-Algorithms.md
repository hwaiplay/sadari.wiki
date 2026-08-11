# 성능과 알고리즘

## 마이페이지 독서 요약 SQL 최적화

### 문제

기간별 독서량 6회, 목표 상세 6회, 목표 달성 횟수 3회와 목록 4회로 한 화면에서 최대 19회의 SQL 왕복이 발생했습니다.

### 개선

- 완료 독후감 CTE를 기준으로 주·월·연 기간을 조건부 집계합니다.
- 목표와 완료 건수를 기간 Key로 묶어 달성 횟수를 계산합니다.
- 현재 읽는 책과 올해 완료 목록을 한 번 조회합니다.
- 애플리케이션이 결과를 한 번 순회해 주·월·연 목록으로 분류합니다.

| 구분 | 개선 전 | 개선 후 |
| --- | ---: | ---: |
| 집계 SQL | 15회 | 1회 |
| 목록 SQL | 4회 | 1회 |
| 전체 왕복 | 최대 19회 | 2회 |

### 실측 결과

비로컬 개발 DB의 작은 실제 데이터셋에서 JDBC 전체 중앙값은 215.241ms에서 26.436ms로 87.72% 감소했습니다. 네트워크 왕복 지연이 큰 환경이므로 운영 성능으로 일반화하지 않습니다.

격리 MySQL 8.4.10의 합성 데이터 측정은 다음과 같습니다.

| 독후감 | 개선 전 중앙값 | 개선 후 중앙값 | 감소율 |
| ---: | ---: | ---: | ---: |
| 100건 | 14.953ms | 5.664ms | 62.12% |
| 1,000건 | 34.558ms | 16.296ms | 52.85% |
| 10,000건 | 314.315ms | 175.091ms | 44.29% |

최근 5년 목표 329건, `DONE` 90%, `READ` 10%, 준비 5회와 본 측정 30회 조건입니다. API 계층과 동시 요청은 포함하지 않았습니다.

## Aho-Corasick 비속어 탐지

비속어 사전의 각 단어를 매번 `contains`로 검사하지 않고 Trie와 Failure Link를 구성해 입력을 한 번 순회합니다.

- 차단어와 예외어를 10분 캐시에 적재합니다.
- 일반 탐지와 숫자 우회 탐지 자동자를 구성합니다.
- Unicode Code Point 단위로 후보 구간을 찾습니다.
- 예외어가 실제 차단 구간을 완전히 감쌀 때만 허용합니다.
- 숫자·특수문자, 공백과 반복 문자 우회를 별도 정규화 흐름으로 검사합니다.
- 캐시 갱신에는 Double-check Locking을 사용합니다.

요청 탐색 복잡도는 입력 길이와 매칭 결과 수에 비례합니다. 자동자 구성 비용은 캐시 갱신 시점으로 이동합니다.

## CIELAB 표지 색상 매칭

표지 이미지를 축소 Sampling하고 투명·극단 밝기 픽셀을 제외한 뒤 대표 RGB를 계산합니다. RGB 직선거리 대신 CIELAB로 변환한 색차를 사용해 `BOOK_COLR` 공통코드 후보 중 가장 가까운 색을 선택합니다.

외부 표지는 허용된 HTTPS Host, 크기, Timeout과 이미지 해상도를 검증해 SSRF와 이미지 폭탄 위험을 제한합니다.

## 공통코드 일괄 조회와 캐시

백엔드는 필요한 코드 그룹을 최대 20개까지 한 번에 조회합니다. 프론트는 정규화된 그룹 Key로 10분 캐시를 사용해 화면마다 같은 코드를 반복 요청하지 않습니다.

## 트레이드오프

- SQL 왕복은 줄었지만 통합 SQL 복잡도와 애플리케이션 목록 메모리가 증가했습니다.
- 자동자는 요청 탐색을 줄이지만 캐시 갱신 시 구성 비용이 발생합니다.
- 공통코드 캐시는 DB 부하를 줄이지만 관리자 변경이 최대 캐시 TTL만큼 늦게 보일 수 있습니다.
- 합성 성능 결과는 운영 Traffic, 동시성, Cold Cache와 같은 조건을 대체하지 않습니다.

## 구현 근거

- [상세 성능 보고서](https://github.com/hwaiplay/sadari/blob/master/docs/performance/my-page-reading-summary-optimization.md)
- [성능과 알고리즘 문서](https://github.com/hwaiplay/sadari/blob/master/docs/portfolio/performance-algorithms.md)
- [독서 요약 Mapper](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/report/mapper/ReportMapper.xml)
- [비속어 탐지 Service](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/global/common/service/BadWordDetectionService.java)
- [표지 색상 Service](https://github.com/hwaiplay/sadari/blob/master/src/main/java/org/our/sadari/book/service/BookCoverColorService.java)
