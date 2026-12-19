---
icon: fas fa-briefcase
order: 2
---

> 프로젝트가 끝날 때마다 더해집니다.

## 데이터 인텔리전스

### 프로젝트 1 · 호텔 예약 취소 데이터 분석 프로젝트

예약 순간의 정보로 취소 위험을 줄 세우면, 일찍 잡은 예약부터 연락할 때보다 같은 연락 수로 실제 취소 예약을 호텔마다 연간 900건 이상 더 찾습니다. 취소될 가능성과 예약 금액을 함께 보고 고른 목록은, 금액만 보고 고른 목록보다 실제로 취소된 예약 금액을 6~11% 더 담습니다.

| 항목 | 내용 |
| --- | --- |
| 결과 | PR-AUC: City 0.382 → 0.504, Resort 0.353 → 0.577 |
| 내가 한 일 | PM, 단계별 검증(평가 데이터 분리·누수 차단), 탐색 분석, 통계 검정 제안, Resort 통합 모델(모델 E) 제안·최종 채택, 발표 자료 편집 |
| 사용 도구 | 파이썬, 판다스, 라이트지비엠(LightGBM), 캣부스트(CatBoost), 통계 검정 |
| 자료 | [글 읽기](/posts/hotel-cancellation/) · [저장소 보기](https://github.com/kxetra/ai-data-intelligence-works-public/tree/main/projects/project01-hotel-california) |

### 프로젝트 2 · Amazon 판매 데이터로 추천 시스템 설계하기 (SQL)

평점·인기 순위 대신 데이터에서 찾은 다섯 가지 사실에서 출발해, 고객 여정의 순간마다 다른 추천 5개를 SQL로 설계했습니다. 결과는 다른 도구로 처음부터 다시 계산해 맞췄습니다.

| 항목 | 내용 |
| --- | --- |
| 결과 | 추천 5개(모두 다른 SQL 구조), 독립 검증 23/23·숫자 감사 59/59 일치. '숨은 강자 찾기'는 38개 종류 중 23개에서 찾았고, 21개가 1위와 평점이 같거나 높으며 평점 수는 중앙값 49분의 1 |
| 내가 한 일 | 데이터 품질 점검과 사실 찾기, 추천 5개 설계와 SQL 작성(빅쿼리), 덕디비 실행과 판다스 독립 검증, 숫자 감사, 팀 발표에 '숨은 강자 찾기' 추천과 오프라인 지표 기여 |
| 사용 도구 | SQL(빅쿼리·덕디비), 윈도우 함수(PERCENT_RANK·FIRST_VALUE·QUALIFY), 파이썬, 판다스 |
| 자료 | [글 읽기](/posts/amazon-recsys-sql/) · [저장소 보기](https://github.com/kxetra/ai-data-intelligence-works-public/tree/main/projects/project02-sql-amazon-recsys) |
