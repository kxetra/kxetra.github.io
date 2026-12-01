---
title: "깔때기가 아니라 균형점 · 토스 이승건의 성장 공식을 SQL로 검증하기 (유입 ÷ 이탈률, AARRR를 뒤에서부터)"
date: 2026-12-01 11:45:00 +0900
categories: [인사이트, 성장 지표]
tags: [토스, 이승건, 성장 공식, 리텐션, AARRR, 한계 수용능력, 아하 모먼트, 액티베이션, 코호트 분석, 바이럴 계수, 그로스, SQL, 시스템 사고, PO, 데이터 분석가, 데이터 사이언티스트, 비즈니스 분석, AI 데이터 인텔리전스 과정]
image:
  path: /assets/img/posts/2026-12-toss-growth-retention-sql/cc-convergence.png
  alt: 광고는 속도를, 이탈률은 상한을 바꾼다. 사용자 수가 한계 수용능력으로 수렴하는 예시 모형.
description: 성장은 깔때기를 위에서 채우는 일이 아니라, 들어오는 사람과 떠나는 사람의 균형점을 옮기는 일이다. 토스 창업자 이승건의 토스 인사이트 강연에서 배운 성장 공식(C.C. → Plateau → 아하 모먼트 → 액티베이션)을 정리하고, 기존 이론과 무엇이 다른지, 그리고 SQL 9개로 어떻게 검증하는지까지 담았다.
---

> **전체 지도:** AI 데이터 인텔리전스 과정 › M07 · SQL 데이터 분석 (모듈 마지막 날) › 바깥 강연을 SQL로 옮겨 본 정리 · 출처: 이승건(토스 창업자) 강연, 유튜브 채널 "토스 인사이트(TOSS INSIGHT)"의 [재생목록 "토스 인사이트"](https://youtube.com/playlist?list=PL1DJtS1Hv1Piv_MQIHgA_CdNsXyDM9UDM)

## 광고비를 더 쓰면, 서비스는 계속 커질까?

아니다. 서비스는 들어오는 사람과 떠나는 사람이 같아지는 균형점에서 멈춘다. 광고는 그 점에 닿는 속도를 바꿀 뿐이고, 균형점 자체는 제품이 옮긴다. 이 글은 그 관점과 계산법을 정리한다.

**이 글이 필요한 순간**

- 앱·구독 서비스·회원제 조직에서 광고비를 늘릴지, 제품을 고칠지 정해야 할 때
- 리텐션과 이탈 숫자를 예산과 우선순위 판단의 근거로 바꿔야 할 때
- 그 근거를 SQL로 직접 계산해야 할 때 (데이터 분석가·데이터 사이언티스트)

**세 줄 요약**

1. 서비스 규모의 상한은 **한계 수용능력(Carrying Capacity, C.C.) = 하루 자연 유입 ÷ 하루 이탈률**로 정해지고, 광고는 그 상한에 닿는 속도만 바꾼다.
2. 그래서 고치는 순서는 광고가 아니라 **이탈 → 리텐션 → 액티베이션 → 신규 획득**이다. 아하 모먼트와 첫 번째 행복한 경험이 그 도구다.
3. 이 공식은 모두 SQL로 계산할 수 있다. 다만 숫자는 상관만 보여 주므로, 인과는 A/B 실험으로, 이유는 사용자 인터뷰로 확인한다.

---

## 결론 먼저

**깔때기를 위에서 채우지 말고, 들어오고 나가는 균형점을 옮긴다.** 광고를 늘리기 전에, 그 균형점부터 잰다.

월간 활성 사용자(MAU)는 시간이 지나면 C.C.로 수렴한다. 광고로 C.C.를 넘겨도 광고를 끄면 되돌아오고, C.C.보다 낮으면 광고 없이도 C.C.까지 자란다. 그러니 제품 책임자(PO)의 목표는 MAU가 아니라 **C.C.를 올리는 것**, 곧 이탈을 줄이고 더 많은 사람이 더 빨리 핵심 가치를 경험하게 만드는 것이다.

| 단계 | 묻는 질문 | 보는 숫자 | SQL |
| --- | --- | --- | --- |
| ① 한계 수용능력(C.C.) | 우리 서비스는 어디까지 클 수 있나 | 자연 유입 ÷ 이탈률 | 코드 2 |
| ② 정체 구간(Plateau) | 제품이 시장에 맞나(PMF) | 코호트 리텐션 곡선이 평평해지는 높이 | 코드 3 |
| ③ 아하 모먼트(Aha Moment) | 무엇을 하면 남는가 | "XX를 YY일 안에 ZZ번" | 코드 4 |
| ④ 액티베이션(Activation) | 더 많이, 더 빨리 경험하게 하려면 | 기간별 전환율, 버튼 단위 퍼널 | 코드 5, 6 |
| ⑤ 바이럴·광고 | 이제 속도를 낼 때인가 | 바이럴 계수 K, 잔존 사용자당 비용 | 코드 7, 8 |

![그림 1 · 성장 단계 흐름도 (Flow Diagram)](/assets/img/posts/2026-12-toss-growth-retention-sql/growth-flow.png){: .shadow }
_그림 1 · 성장 단계 흐름도 (Flow Diagram). 다섯 단계와 고치는 순서. 기존 해적 지표(AARRR)는 위에서부터 채우고, 토스식은 뒤에서부터 고친다._

---

> **쉽게 말하면**
>
> 순서는 이래요. 한계 수용능력(C.C.)으로 성장 한계를 파악하고, 리텐션 정체 구간으로 제품이 시장에 맞는지 확인하고, 아하 모먼트로 리텐션을 개선하고, 액티베이션으로 유입과 부활 사용자와 바이럴을 키우고, 광고는 맨 마지막에 해요.
>
> 핵심은 한 문장이에요. 서비스 규모는 광고가 아니라 들어오는 사람과 떠나는 사람의 균형으로 정해진다는 거예요.
{: .prompt-tip }

## 1. 한계 수용능력(Carrying Capacity, C.C.): 성장의 상한을 먼저 잰다

**공식:** C.C. = 하루 자연 유입 수(Inflow) ÷ 하루 이탈률(Churn Rate)

- 하루 7,500명이 들어오고 매일 1%가 떠나면 C.C.는 75만 명이다. 이탈률이 0.1%로 줄면 750만 명, 유입이 7,000명으로 줄면 70만 명이다.
- 이탈률을 줄이는 것이 유입을 늘리는 것보다 상한을 훨씬 크게 움직인다.
- 정확히 재려면 광고를 약 두 달 끈다. 유입은 출시 후 1주, 이탈률은 1~2개월이면 잴 수 있다.
- 스타트업은 성장 곡선(J커브)을 보여야 하므로, C.C. 근처까지만 광고로 키우고 이후는 제품 개선에 집중한다.
- 토스 사례(강연에서 소개): 간편송금의 C.C.를 약 300만 명으로 예측하고 광고를 끈 뒤, 신용조회 같은 서비스를 붙여 앱 전체의 C.C.를 키웠다. 토스에는 약 60개의 사일로(독립적으로 움직이는 작은 팀)가 있었고, 대부분 실패했다고 한다.
- MAU가 장애나 알림 고장으로 줄어도 유입과 이탈이 그대로면 회복된다. 푸시로 방문을 늘려도 이탈이 같이 늘면 C.C.는 그대로다.
- 유입 시장을 추정할 때는 핵심 행동을 하는 사람 수, 행동 빈도, 온라인 이용 비중, 경쟁 상황을 함께 본다.

![그림 2 · 수렴 곡선 (Convergence Curve · 선 그래프)](/assets/img/posts/2026-12-toss-growth-retention-sql/cc-convergence.png){: .shadow }
_그림 2 · 수렴 곡선 (Convergence Curve · 선 그래프). 광고는 속도를, 이탈률은 상한을 바꾼다 (예시 모형). 강연의 숫자(유입 7,500명, 이탈률 1%)로 "매일 MAU = 전날 MAU + 유입 − 이탈률 × 전날 MAU"를 계산했다. 광고로 끌어올린 주황 선은 광고를 끄면 75만 명으로 돌아오고, 이탈률을 절반으로 줄인 초록 선은 150만 명을 향한다._

> **쉽게 말하면**
>
> C.C.는 서비스가 본질적으로 붙잡을 수 있는 월간 활성 사용자의 최종 도착점이에요.
>
> 광고로 C.C.를 넘겨 올려놔도 광고를 끄면 도로 내려오고, 반대로 C.C.보다 낮으면 광고 없이도 C.C.까지 자연스럽게 올라가요. 그래서 광고는 도착 속도를 조절할 뿐이고, 한계 자체는 제품 개선으로만 바뀌어요.
{: .prompt-tip }

**주의:** 분자와 분모의 단위를 맞춘다(일 유입 ÷ 일 이탈률, 월 유입 ÷ 월 이탈률). C.C.는 유입과 이탈률이 일정하다고 가정한 단순 모형의 추정치이고, 실제 이탈률은 가입 후 시간이 지날수록 낮아진다.

## 2. 정체 구간(Plateau)과 제품-시장 적합성(PMF): 곡선이 평평해지는가

- 같은 시기에 가입한 사람들(코호트, Cohort)의 리텐션 곡선이 0으로 떨어지지 않고 평평해지면 PMF를 찾은 것이다.
- 평평해지는 높이가 회사 규모를 가늠하게 한다: 20%면 중견·중소 규모, 40%면 유니콘 가능, 70%면 산업을 바꾸는 수준. 초기 페이스북과 토스 간편송금이 약 68%였다고 소개한다. **강연의 경험칙이지 절대 기준은 아니다.**
- 고치는 순서는 이탈 → 리텐션 → 액티베이션 → 신규 획득이다. 광고부터 하면 "스타트업 지옥"에 빠진다.
> **쉽게 말하면**
>
> 같은 시기에 가입한 사람들의 리텐션 곡선이 0으로 떨어지지 않고 어느 지점에서 평평해지면 PMF를 찾은 거예요.
>
> 고치는 순서는 이탈, 리텐션, 액티베이션, 신규 획득이에요. AARRR를 뒤에서부터 고친다는 건데, 광고부터 하면 "스타트업 지옥"에 빠진다고 표현했어요.
{: .prompt-tip }

- **떠난 사람**은 사용성 테스트(UT)로 인터뷰한다. 약 20회는 해야 패턴이 보이고, "왜 안 쓰셨어요?" 대신 "지금 뭐 쓰세요?"처럼 묻는다. 여기서 다음 C.C.를 키울 아이템이 나온다.
- **남은 사람**은 데이터로 분석한다. 이것이 당장 할 일이다.

![그림 3 · 코호트 리텐션 곡선 (Cohort Retention Curve)](/assets/img/posts/2026-12-toss-growth-retention-sql/cohort-plateau.png){: .shadow }
_그림 3 · 코호트 리텐션 곡선 (Cohort Retention Curve). 같은 시기 가입자가 남는 곡선(예시). 0으로 떨어지는가, 어느 높이에서 평평해지는가가 PMF와 규모를 가늠하게 한다._

## 3. 아하 모먼트(Aha Moment): 남는 사람의 공통 행동을 한 문장으로

**형식:** "XX 행동을 YY일 안에 ZZ번 하면 대부분(95% 이상) 남는다."

| 서비스 | 아하 모먼트 (강연에서 소개) |
| --- | --- |
| 토스 | 4일 안에 송금 2회 이상 → 그래서 무료 송금 5회 제공 |
| 페이스북 | 10일 안에 친구 7명 |
| 트위터 | 30명 팔로우 |
| 슬랙 | 팀 메시지 2,000개 |
| 징가 | 가입 후 하루 안에 재방문 |
| 드롭박스 | 한 기기에서 폴더에 파일 1개 이상 |

- **단순함이 과학보다 앞선다(Simplicity, not Science).** 중학생도 이해할 한 문장이어야, 조직이 50~120명으로 커져 방향이 흩어질 때 모두가 한 숫자에 모인다.
- **한계:** 리텐션 개선 효과는 20~30% 수준이다. 조건이 비현실적으로 어렵게 나오면 핵심 가치(XX) 자체를 강화한다(예: 송금 한도·무료 횟수 확대).
- **후보 찾기:** 가설(가치 있는 행동이 리텐션을 만든다, 연역)과 데이터 비교(남은 사람의 공통 행동, 귀납)를 함께 쓴다. 후보는 직관이나 섀플리 값(SHAP value)으로 고른다.

> **쉽게 말하면**
>
> 형식은 "XX 행동을 YY일 안에 ZZ번 하면 대부분 남는다"는 한 문장이에요.
>
> 원칙은 "단순함이 과학보다 앞선다"예요. 중학생도 이해할 만큼 단순해야, 회사가 커져 방향이 흩어질 때 모두가 한 숫자에 집중할 수 있어요.
{: .prompt-tip }

**통계로 고르는 기준** (R = 남은 사람 집합, A = 그 행동을 한 사람 집합)

- RPV = (R∩A) ÷ R ≥ 95%: 남은 사람 대부분이 그 행동을 했는가
- 교차값 = (R∩A) ÷ (R∪A) → 최대: "행동했는데 떠난 사람"과 "행동 안 했는데 남은 사람"이 적을수록 높다. 형태로는 두 집합의 겹침을 재는 자카드 지수(Jaccard index)와 같다.
- RPV는 ZZ가 커질수록 낮아지고 교차값은 중간에서 최대가 된다. **RPV ≥ 95%를 만족하는 ZZ 가운데 교차값이 가장 큰 값**을 고른다.
- 표본이 작으면 두 값이 높아도 우연일 수 있다. RPV는 공통 학술 용어가 아니라 토스 안에서 쓰는 이름이고, 노트마다 풀이가 조금씩 다르다.

> **쉽게 말하면**
>
> RPV는 남은 사람 중 그 행동을 한 비율이라서 95% 이상이어야 해요. 교차값은 행동했는데 떠난 사람과 행동 안 했는데 남은 사람이 적을수록 커져요.
>
> 표본이 작으면 수치가 높아도 우연일 수 있어서, 조건을 못 맞추면 행동을 바꿔 다시 해요.
{: .prompt-tip }

![그림 4 · 기준 비교 꺾은선 그래프 (Line Chart · RPV와 교차값)](/assets/img/posts/2026-12-toss-growth-retention-sql/aha-selection.png){: .shadow }
_그림 4 · 기준 비교 꺾은선 그래프 (Line Chart · RPV와 교차값). 아하 모먼트 고르기(가상 데이터). RPV는 횟수가 늘수록 내려가고, 교차값은 중간에서 가장 크다. 95%를 넘으면서 교차값이 가장 큰 횟수를 고른다._

## 4. 액티베이션(Activation): 첫 번째 행복한 경험까지의 길

- 액티베이션은 회원가입 퍼널이 아니라, 아하 모먼트의 행동(XX)을 **처음 하기까지의 여정**(First Happy Experience)이다.
- 목표: 더 많은 사람이 더 빨리, 더 쉽게 XX를 경험하게 한다(예: 토스 무료 송금 5회).
- **전환율은 기간과 함께 본다.** 토스 계좌 등록률은 한 세션 기준 35%, 한 달 기준 65%였다.
> **쉽게 말하면**
>
> 액티베이션은 회원가입 퍼널이 아니라 첫 번째 행복한 경험까지의 여정이에요.
>
> 퍼널에서는 전환율보다 기간이 중요해요. 토스 계좌 등록률이 한 세션 기준으론 35%였는데, 한 달을 기다리니 65%였어요.
{: .prompt-tip }

- 퍼널은 화면이 아니라 **버튼 단위**로 쪼개고, 전환한 사람과 이탈한 사람을 채널·연령·기기별로 비교해 가설을 세운다.
- 통과율이 30%에서 60%가 되면 같은 유입으로 활성 사용자가 2배, C.C.도 2배가 된다. 신규 유입, 앱을 지웠다 돌아오는 부활(Resurrection) 사용자, 바이럴이 모두 이 관문을 지난다.
- 가입 장벽이 낮아야 수천만 MAU가 가능하다(유튜브·네이버·카카오).

![그림 5 · 누적 전환 곡선과 막대그래프 (Cumulative Conversion Curve · Bar Chart)](/assets/img/posts/2026-12-toss-growth-retention-sql/activation-time.png){: .shadow }
_그림 5 · 누적 전환 곡선과 막대그래프 (Cumulative Conversion Curve · Bar Chart). 왼쪽: 같은 관문도 언제까지 보느냐에 따라 35%에서 65%가 된다(양 끝은 강연 수치, 곡선 모양은 예시). 오른쪽: 통과율이 2배면 상한도 2배._

## 5. 바이럴 계수와 광고: 속도는 맨 마지막에

- **바이럴 계수 K** = 1인당 평균 초대 수 × 초대받은 사람의 활성화 전환율. K > 1이면 고객이 고객을 데려온다.
- K가 0.4면 한 명이 결국 약 1.67명이 된다(1 ÷ (1 − K)). 초대받은 사람도 액티베이션을 통과해야 하므로, 전환율이 10%면 K ≥ 1은 거의 불가능하다.
> **쉽게 말하면**
>
> K가 1보다 크면 고객이 고객을 데려오는 구조가 돼요.
>
> 그런데 초대받은 사람도 액티베이션을 통과해야 하니까, 전환율이 10% 정도면 K를 1 이상으로 만들기는 거의 불가능해요.
{: .prompt-tip }

- 광고는 유입된 사람 기준 비용(고객 획득 비용, CAC)과 **실제 남은 사람 기준 비용**이 다르다. 채널별로 잔존 사용자당 비용을 본다. 고객 생애 가치(LTV)가 CAC보다 커야 획득 확대가 의미 있다.
- 추천은 몇 명을 데려오는지와 초대부터 첫 사용까지 걸리는 시간을 함께 기록한다.

![그림 6 · 누적 효과 곡선 (1 ÷ (1 − K) 증가 곡선)](/assets/img/posts/2026-12-toss-growth-retention-sql/viral-k.png){: .shadow }
_그림 6 · 누적 효과 곡선 (1 ÷ (1 − K) 증가 곡선). 바이럴 계수 K와 누적 효과 1 ÷ (1 − K). K가 1에 가까워질수록 한 사람이 데려오는 사람이 급격히 늘어난다._

## 6. 지속 성장과 가설 검증

- 제품을 셋으로 진단한다: 노출 규모(Top Funnel), 처음 경험할 때 알리고 싶은 매력(Wow Factor), 다시 찾게 하는 가치(Recurring Value). 화제가 되어도 돌아올 이유가 약하면 성장은 이어지지 않는다.
- 알림·캠페인 뒤에는 신규 유입만이 아니라 재방문과 이탈 변화도 본다. 알림 해제율 같은 **가드레일 지표**로 메인 지표를 올리다 사용자를 잃지 않는지 감시한다.
- 리텐션은 "정해진 시점에 다시 썼는가", 이탈은 "사용 주기에 비춰 떠났다고 볼 기준"이다. 사용 주기가 긴 서비스는 재방문 간격 분포로 이탈 기준을 정한다.
- 토스는 제품 완성 전에 소개 페이지로 사전 신청을 받고, 이후 재사용을 추적했다. **사전 신청은 관심을, 재사용은 가치를 보여 준다.** 만들기 전에 "누가, 어떤 상황에서, 무엇을 할 것인가"를 한 문장으로 쓴다.

> **쉽게 말하면**
>
> 토스는 제품을 만들기 전에 소개 페이지로 사전 신청을 받고, 이후 재사용을 추적했어요.
>
> 사전 신청은 관심을, 재사용은 진짜 가치를 보여 줘요.
{: .prompt-tip }

---

## 7. 기존 이론과 무엇이 다른가

토스식 공식의 부품은 대부분 이미 있던 개념이다. 다른 점은 **순서, 판단 기준, 검증 방식**이다.

| 기존 관점 | 기존 이론이 보는 것 | 토스식 공식이 다르게 보는 것 |
| --- | --- | --- |
| 해적 지표 AARRR (데이브 매클루어, 2007) | 획득 → 활성화 → 리텐션 → 수익 → 추천, 위에서 아래로 깔때기를 채운다 | **뒤에서부터 고친다.** 리텐션이 먼저이고 획득은 마지막. 리텐션 우선 관점(RARRA)과 같은 방향 |
| 마케팅 깔때기·획득 비용 중심 | 더 많이 데려오면 더 커진다 | 규모는 **유입과 이탈의 균형점**에서 멈춘다. 광고는 상한이 아니라 속도를 바꾼다 |
| 숀 엘리스의 PMF 설문 ("못 쓰게 되면 매우 실망" 40%) | 사용자의 **말(설문)**로 PMF를 판단 | 사용자의 **행동(코호트 곡선이 평평해지는가와 그 높이)**으로 판단 |
| 실리콘밸리의 "매직 넘버" (페이스북 10일 7명 등) | 성공 기업의 숫자를 사례로 전한다 | RPV 95% + 교차값 최대라는 **두 기준으로 고르는 절차**, 그리고 효과 한계(20~30%)와 **인과 검증 의무**까지 붙인다 |
| 퍼널 전환율 | 단계별 전환율 한 숫자 | 전환율은 **기간의 함수**다(한 세션 35% vs 한 달 65%). 버튼 단위로 본다 |
| 생태학의 수용력(로지스틱 성장) | 자원이 모자라 성장률이 줄어들며 상한에 닿는다 | 이름은 빌렸지만 원리가 다르다. **이탈이 규모에 비례해 늘어** 유입과 같아지는 점에서 멈춘다 |

**내가 덧붙이는 관점: 시스템 사고로 보면 C.C.는 저량과 유량의 평형점이다.**

![그림 7 · 저량·유량 다이어그램 (Stock and Flow Diagram)](/assets/img/posts/2026-12-toss-growth-retention-sql/stock-flow.png){: .shadow }
_그림 7 · 저량·유량 다이어그램 (Stock and Flow Diagram). 사용자 수를 저량, 유입과 이탈을 유량으로 보면, 변화가 멈추는 곳이 한계 수용능력이다._

MAU를 저량(Stock), 유입을 들어오는 유량(Inflow), 이탈을 나가는 유량(Outflow = 이탈률 × MAU)으로 두면, MAU의 변화량은 "유입 − 이탈률 × MAU"이다. 변화가 멈추는 곳이 유입 ÷ 이탈률, 곧 C.C.다. MIT 시스템 다이내믹스의 가장 단순한 1차 모형과 같은 구조다. 그래서 C.C.는 앱만의 공식이 아니라, 회원제 조직, 교육 과정 재수강, 공공 디지털 서비스처럼 **사람이 들고 나는 모든 시스템**에 쓸 수 있다. 반대로, 이탈률이 가입 기간에 따라 달라지거나 유입이 규모에 따라 늘어나면(입소문) 이 단순 모형은 맞지 않으므로 코호트별로 나눠 봐야 한다.

---

## 8. 개념을 SQL로: 무엇을 무엇으로 계산하나

| 개념 | 주로 쓰는 SQL 요소 | 코드 |
| --- | --- | --- |
| 일간·월간 활성 사용자(DAU·MAU), 고착도(DAU ÷ MAU) | COUNT(DISTINCT), 날짜 범위 조건 | 1 |
| 한계 수용능력(C.C.) | 자연 유입 평균, 일 이탈률, 나눗셈 | 2 |
| 코호트 리텐션, 정체 구간 | DATE_TRUNC, 날짜 차이, LAG | 3 |
| 아하 모먼트(RPV, 교차값) | FILTER, CROSS JOIN, 집합 계산 | 4 |
| 액티베이션 전환율과 기간 | LEFT JOIN, 기간별 누적 전환, PERCENTILE_CONT | 5 |
| 버튼 단위 퍼널, 채널·기기 비교 | MIN(...) FILTER, 순서 조건, GROUP BY | 6 |
| 바이럴 계수 K | 서브쿼리, EXISTS, 비율 계산 | 7 |
| 채널별 잔존 사용자당 비용 | JOIN, EXISTS | 8 |
| 이탈 기준 | LAG, PERCENTILE_CONT | 9 |

> **쉽게 말하면**
>
> 활성 사용자는 중복 제거 카운트와 날짜 범위 조건으로, 코호트 리텐션은 날짜를 주 단위로 자르고 앞 행 값을 가져오는 LAG로 계산해요.
>
> 아하 모먼트의 RPV와 교차값은 조건부 카운트와 교차 조인으로 집합 계산을 하고, 이탈 기준은 재방문 간격을 LAG로 구해서 퍼센타일로 분포를 보고 정해요.
{: .prompt-tip }

**가정한 테이블** (구글 애널리틱스 4(GA4)를 빅쿼리(BigQuery)로 내보내면 비슷한 형태로 만들 수 있다). 코드는 **PostgreSQL 문법**이며 가상 테이블 기준이다. 빅쿼리에서는 `FILTER` 대신 `COUNTIF`, `generate_series` 대신 `GENERATE_DATE_ARRAY`, 날짜 차이는 `DATE_DIFF`로 바꾼다. 덕디비(DuckDB)에서는 `/`가 실수 나눗셈이므로 주차 계산에 `//`를 쓴다.

```sql
-- users(user_id, signup_at, channel, device, age_group, invited_by)
--   channel 예: 'organic', 'paid', 'referral' / invited_by: 초대한 user_id (없으면 NULL)
-- events(user_id, event_name, event_at)
--   event_name 예: 'sign_up', 'app_open', 'tap_register_account', 'select_bank',
--                  'account_registered', 'send_money', 'invite_sent'
-- ad_spend(spend_date, channel, cost)
```

### 코드 1 · DAU, MAU(최근 30일), 고착도

```sql
WITH act AS (
  SELECT DISTINCT user_id, event_at::date AS d
  FROM events
  WHERE event_name = 'app_open'   -- 느슨한 기준. 핵심 행동 이벤트로 바꾸면 더 엄격한 정의
),
dates AS (
  SELECT g::date AS d
  FROM generate_series(DATE '2026-10-01', DATE '2026-11-30', INTERVAL '1 day') AS g
),
m AS (
  SELECT dt.d,
         (SELECT COUNT(*) FROM act WHERE act.d = dt.d) AS dau,
         (SELECT COUNT(DISTINCT user_id) FROM act
           WHERE act.d BETWEEN dt.d - 29 AND dt.d) AS mau
  FROM dates dt
)
SELECT d, dau, mau, ROUND(100.0 * dau / NULLIF(mau, 0), 1) AS stickiness_pct
FROM m
ORDER BY d;
```

### 코드 2 · 한계 수용능력(C.C.) 추정

광고를 끈 기간을 분석 구간으로 잡는다. 이탈은 "마지막 활동 후 30일 미접속"으로 정의했고, 서비스 사용 주기에 맞게 바꾼다(코드 9).

```sql
WITH p AS (SELECT DATE '2026-10-01' AS s, DATE '2026-11-30' AS e),
act AS (
  SELECT DISTINCT user_id, event_at::date AS d
  FROM events WHERE event_name = 'app_open'
),
inflow AS (   -- 일 평균 자연 유입 (광고 유입 제외)
  SELECT COUNT(*)::numeric / (p.e - p.s + 1) AS daily_inflow
  FROM users u, p
  WHERE u.channel <> 'paid'
    AND u.signup_at::date BETWEEN p.s AND p.e
  GROUP BY p.s, p.e
),
last_act AS (SELECT user_id, MAX(d) AS last_d FROM act GROUP BY user_id),
churned AS (  -- 마지막 활동 30일 뒤를 이탈일로 간주
  SELECT last_d + 30 AS d, COUNT(*) AS n
  FROM last_act GROUP BY 1
),
mau AS (      -- 분석 기간의 날짜마다 최근 30일 활동자 수
  SELECT g::date AS d, COUNT(DISTINCT a.user_id) AS mau
  FROM p
  CROSS JOIN generate_series(p.s, p.e, INTERVAL '1 day') AS g
  JOIN act a ON a.d BETWEEN g::date - 29 AND g::date
  GROUP BY g
),
churn AS (    -- 일 이탈률 = 그날 이탈자 ÷ MAU
  SELECT AVG(COALESCE(c.n, 0)::numeric / m.mau) AS daily_churn
  FROM mau m LEFT JOIN churned c ON c.d = m.d
)
SELECT ROUND(i.daily_inflow, 1)  AS daily_inflow,
       ROUND(c.daily_churn, 4)   AS daily_churn,
       ROUND(i.daily_inflow / NULLIF(c.daily_churn, 0)) AS carrying_capacity
FROM inflow i, churn c;
```

### 코드 3 · 주간 코호트 리텐션과 정체 구간 확인

```sql
WITH cohort AS (
  SELECT user_id,
         signup_at::date AS signup_d,
         DATE_TRUNC('week', signup_at)::date AS cohort_week
  FROM users
),
act AS (
  SELECT DISTINCT user_id, event_at::date AS d
  FROM events WHERE event_name = 'app_open'   -- 핵심 행동 기준으로 바꿔 측정 권장
),
joined AS (
  SELECT c.cohort_week,
         (a.d - c.signup_d) / 7 AS week_n,          -- 가입 후 몇 주차인지 (DuckDB는 //)
         COUNT(DISTINCT c.user_id) AS active_users
  FROM cohort c
  JOIN act a ON a.user_id = c.user_id AND a.d >= c.signup_d
  GROUP BY 1, 2
),
size AS (SELECT cohort_week, COUNT(*) AS cohort_size FROM cohort GROUP BY 1),
ret AS (
  SELECT j.cohort_week, j.week_n, s.cohort_size,
         ROUND(100.0 * j.active_users / s.cohort_size, 1) AS retention_pct
  FROM joined j JOIN size s USING (cohort_week)
)
-- (a) 코호트 × 주차 표
SELECT * FROM ret ORDER BY cohort_week, week_n;

-- (b) 정체 구간 찾기: ret까지 그대로 두고 마지막 SELECT만 아래로 바꾼다
-- SELECT week_n,
--        ROUND(AVG(retention_pct), 1) AS avg_ret,
--        ROUND(AVG(retention_pct) - LAG(AVG(retention_pct)) OVER (ORDER BY week_n), 1) AS delta
-- FROM ret GROUP BY week_n ORDER BY week_n;
-- delta가 0에 가까워지는 주차가 정체 구간의 시작, 그때의 avg_ret이 정체 구간의 높이
```

최근 가입 코호트는 관찰 기간이 짧아 뒤쪽 주차가 비어 있다. 평균을 낼 때는 그 주차까지 관찰된 코호트만 넣는다.

### 코드 4 · 아하 모먼트 후보 찾기 (XX = 송금, YY = 4일, ZZ = 1~5)

```sql
WITH base AS (   -- 충분히 관찰된 코호트만
  SELECT user_id, signup_at
  FROM users
  WHERE signup_at < DATE '2026-09-30'
),
retained AS (    -- R: 가입 후 30~60일 사이에 활동한 사람 (정의는 서비스에 맞게)
  SELECT DISTINCT b.user_id
  FROM base b
  JOIN events e ON e.user_id = b.user_id AND e.event_name = 'app_open'
   AND e.event_at >= b.signup_at + INTERVAL '30 days'
   AND e.event_at <  b.signup_at + INTERVAL '60 days'
),
early AS (       -- 가입 후 4일 안에 XX 행동을 한 횟수
  SELECT b.user_id, COUNT(*) AS cnt
  FROM base b
  JOIN events e ON e.user_id = b.user_id AND e.event_name = 'send_money'
   AND e.event_at < b.signup_at + INTERVAL '4 days'
  GROUP BY b.user_id
),
z AS (SELECT generate_series(1, 5) AS zz),
calc AS (
  SELECT z.zz,
         COUNT(*) FILTER (WHERE r.user_id IS NOT NULL)                                AS r_cnt,
         COUNT(*) FILTER (WHERE COALESCE(ea.cnt, 0) >= z.zz)                           AS a_cnt,
         COUNT(*) FILTER (WHERE r.user_id IS NOT NULL AND COALESCE(ea.cnt, 0) >= z.zz) AS r_and_a,
         COUNT(*) FILTER (WHERE r.user_id IS NOT NULL OR  COALESCE(ea.cnt, 0) >= z.zz) AS r_or_a
  FROM base b
  CROSS JOIN z
  LEFT JOIN retained r  ON r.user_id  = b.user_id
  LEFT JOIN early    ea ON ea.user_id = b.user_id
  GROUP BY z.zz
)
SELECT zz,
       ROUND(r_and_a::numeric / NULLIF(r_cnt, 0), 3)  AS rpv,           -- (R∩A) / R
       ROUND(r_and_a::numeric / NULLIF(r_or_a, 0), 3) AS intersection,  -- (R∩A) / (R∪A)
       a_cnt AS acted_users,                                            -- 표본 크기 확인용
       r_cnt AS retained_users
FROM calc
ORDER BY zz;
```

이 결과는 상관관계다. 인과는 "무료 송금 5회 제공" 같은 개입을 일부 사람에게만 하는 A/B 실험으로 확인한다.

### 코드 5 · 액티베이션 전환율을 기간과 함께 보기

```sql
WITH f AS (
  SELECT u.user_id, u.signup_at,
         MIN(e.event_at) AS reg_at     -- 첫 번째 행복한 경험 이벤트(예: 계좌 등록)
  FROM users u
  LEFT JOIN events e
    ON e.user_id = u.user_id
   AND e.event_name = 'account_registered'
   AND e.event_at >= u.signup_at
  GROUP BY u.user_id, u.signup_at
)
SELECT COUNT(*) AS signups,
       ROUND(100.0 * COUNT(*) FILTER (WHERE reg_at < signup_at + INTERVAL '1 day')   / COUNT(*), 1) AS conv_1d,
       ROUND(100.0 * COUNT(*) FILTER (WHERE reg_at < signup_at + INTERVAL '7 days')  / COUNT(*), 1) AS conv_7d,
       ROUND(100.0 * COUNT(*) FILTER (WHERE reg_at < signup_at + INTERVAL '30 days') / COUNT(*), 1) AS conv_30d,
       ROUND(PERCENTILE_CONT(0.5) WITHIN GROUP
             (ORDER BY EXTRACT(EPOCH FROM (reg_at - signup_at)) / 3600)::numeric, 1) AS median_hours_to_convert  -- 전환한 사람 기준
FROM f;
```

### 코드 6 · 버튼 단위 퍼널과 채널·기기별 비교

```sql
WITH f AS (
  SELECT u.user_id, u.channel, u.device,
         MIN(e.event_at) FILTER (WHERE e.event_name = 'sign_up')              AS t1,
         MIN(e.event_at) FILTER (WHERE e.event_name = 'tap_register_account') AS t2,
         MIN(e.event_at) FILTER (WHERE e.event_name = 'select_bank')          AS t3,
         MIN(e.event_at) FILTER (WHERE e.event_name = 'account_registered')   AS t4
  FROM users u
  LEFT JOIN events e ON e.user_id = u.user_id
  GROUP BY u.user_id, u.channel, u.device
)
SELECT channel, device,
       COUNT(t1)                                                  AS step1_signup,
       COUNT(*) FILTER (WHERE t2 >= t1)                           AS step2_tap_register,
       COUNT(*) FILTER (WHERE t3 >= t2 AND t2 >= t1)              AS step3_select_bank,
       COUNT(*) FILTER (WHERE t4 >= t3 AND t3 >= t2 AND t2 >= t1) AS step4_registered
FROM f
GROUP BY channel, device
ORDER BY channel, device;
-- 단계별 낙차가 큰 구간, 그리고 채널·기기별로 낙차가 다른 구간이 개선 가설의 출발점
```

### 코드 7 · 바이럴 계수 K

```sql
WITH base AS (
  SELECT
    (SELECT COUNT(*) FROM users) AS users_n,
    (SELECT COUNT(*) FROM events WHERE event_name = 'invite_sent') AS invites_n,
    (SELECT COUNT(*)
       FROM users u
      WHERE u.invited_by IS NOT NULL
        AND EXISTS (SELECT 1 FROM events e
                     WHERE e.user_id = u.user_id AND e.event_name = 'send_money')
    ) AS activated_invitees
),
k AS (
  SELECT invites_n::numeric / users_n                       AS invites_per_user,
         activated_invitees::numeric / NULLIF(invites_n, 0) AS invite_activation_rate,
         activated_invitees::numeric / users_n              AS k_factor
  FROM base
)
SELECT ROUND(invites_per_user, 3)       AS invites_per_user,
       ROUND(invite_activation_rate, 3) AS invite_activation_rate,
       ROUND(k_factor, 3)               AS k_factor,
       CASE WHEN k_factor < 1 THEN ROUND(1 / (1 - k_factor), 2) END AS cumulative_effect  -- K=0.4 → 1.67
FROM k;
```

### 코드 8 · 채널별 잔존 사용자당 비용 (가입자당 비용과 비교)

```sql
WITH win AS (SELECT DATE '2026-09-01' AS s, DATE '2026-09-30' AS e),
signups AS (
  SELECT u.channel, COUNT(*) AS n
  FROM users u, win
  WHERE u.signup_at::date BETWEEN win.s AND win.e
  GROUP BY u.channel
),
retained AS (
  SELECT u.channel, COUNT(*) AS n
  FROM users u, win
  WHERE u.signup_at::date BETWEEN win.s AND win.e
    AND EXISTS (
      SELECT 1 FROM events e
      WHERE e.user_id = u.user_id AND e.event_name = 'app_open'
        AND e.event_at >= u.signup_at + INTERVAL '30 days'
        AND e.event_at <  u.signup_at + INTERVAL '60 days')
  GROUP BY u.channel
),
spend AS (
  SELECT a.channel, SUM(a.cost) AS cost
  FROM ad_spend a, win
  WHERE a.spend_date BETWEEN win.s AND win.e
  GROUP BY a.channel
)
SELECT s.channel,
       sp.cost,
       s.n AS signups,
       r.n AS retained_users,
       ROUND(sp.cost / NULLIF(s.n, 0)) AS cost_per_signup,
       ROUND(sp.cost / NULLIF(r.n, 0)) AS cost_per_retained_user
FROM signups s
LEFT JOIN retained r ON r.channel = s.channel
LEFT JOIN spend sp   ON sp.channel = s.channel
ORDER BY cost_per_retained_user;
```

### 코드 9 · 이탈 기준 정하기: 재방문 간격 분포

```sql
WITH act AS (
  SELECT DISTINCT user_id, event_at::date AS d
  FROM events WHERE event_name = 'app_open'
),
gaps AS (
  SELECT user_id,
         d - LAG(d) OVER (PARTITION BY user_id ORDER BY d) AS gap_days
  FROM act
)
SELECT PERCENTILE_CONT(ARRAY[0.5, 0.8, 0.9, 0.95])
         WITHIN GROUP (ORDER BY gap_days) AS gap_percentiles
FROM gaps
WHERE gap_days IS NOT NULL;
-- 예: 90%가 45일 안에 돌아온다면 "45일 미접속 = 이탈"처럼 사용 주기에 맞춰 정한다
```

### 실무 순서

1. 이탈·활성 정의를 정한다. 활성은 핵심 행동 기준, 이탈은 재방문 간격 분포로 → 코드 9, 1
2. 광고를 끄고 자연 유입과 이탈률을 재서 C.C.를 계산한다 → 코드 2
3. 코호트 리텐션 곡선으로 정체 구간의 유무·높이·시점을 본다(PMF 판단) → 코드 3
4. 아하 모먼트 후보를 찾는다(RPV 95%, 교차값 최대, 표본 확인) → 코드 4
5. 액티베이션을 고친다: 기간별 전환율, 버튼 단위 퍼널, 채널·기기 비교 → 코드 5, 6
6. 바이럴 K와 채널별 잔존 사용자당 비용을 점검한다 → 코드 7, 8
7. 개선 뒤 코호트를 비교하고 A/B 실험으로 인과를, 사용성 테스트 인터뷰로 이탈 이유와 다음 C.C. 확장 아이템을 찾는다.
8. 알림·캠페인을 할 때는 가드레일 지표(알림 해제율, 재방문·이탈 변화)를 함께 본다.

---

## 비즈니스 관점에서 보면

- **예산 배분:** "광고비를 늘릴까"라는 질문은 "지금 MAU가 C.C.보다 아래인가 위인가"로 바뀐다. 위라면 광고비는 일시적인 숫자를 사는 것이다.
- **우선순위:** 이탈률 1%p를 줄이는 일과 유입 10%를 늘리는 일 가운데 어느 쪽이 상한을 더 움직이는지 같은 표 위에서 비교할 수 있다.
- **앱 밖으로 넓히기:** 회원제 조직, 교육 과정의 재수강, 공공 디지털 서비스, 사내 도구 도입처럼 사람이 들고 나는 곳이면 같은 질문을 쓸 수 있다. "우리에게 아하 모먼트는 무엇이고, 첫 번째 행복한 경험까지 몇 단계인가?"
- **검증의 몫:** SQL이 주는 것은 상관과 후보다. 무엇을 바꿀지는 실험으로, 왜 떠나는지는 인터뷰로 확인한다. 숫자와 사람의 말을 함께 봐야 판단이 선다.

## 다시, 결론

**서비스의 크기는 광고가 아니라 들어오는 사람과 떠나는 사람의 균형으로 정해진다.** C.C.로 상한을 알고, 정체 구간으로 제품이 시장에 맞는지 보고, 아하 모먼트와 액티베이션으로 고치고, 광고는 마지막에 한다. 그리고 모든 단계를 SQL로 계산하되, 인과는 실험으로, 이유는 인터뷰로 확인한다.

> **쉽게 말하면**
>
> 한 줄로 다시 묶으면, C.C.로 한계를 알고, 정체 구간으로 제품이 시장에 맞는지 보고, 아하 모먼트와 액티베이션으로 고치고, 광고는 마지막에 하되, 모든 걸 SQL로 계산하고 인터뷰로 이유를 확인한다는 거예요.
{: .prompt-tip }

## 핵심 정리와 다음 연결

- C.C. = 하루 자연 유입 ÷ 하루 이탈률. 광고는 속도, 제품은 상한.
- 정체 구간(Plateau)의 유무와 높이가 PMF와 규모를 가늠하게 한다.
- 아하 모먼트는 RPV ≥ 95% 가운데 교차값 최대로 고르고, 실험으로 검증한다.
- 액티베이션은 첫 번째 행복한 경험까지의 길이고, 전환율은 기간과 함께 본다.
- 기존 이론과의 차이는 부품이 아니라 **순서(뒤에서부터), 기준(행동 데이터), 검증(실험과 인터뷰)**에 있다.
- **다음 연결:** M07 · SQL 데이터 분석을 마치고, 다음은 M08 · Vibe하게 데이터 분석하기(클로드 코드로 분석)다. 이 아홉 개의 쿼리를 공개 데이터셋에 실제로 돌려 C.C.와 코호트 곡선을 그려 보는 것을 다음 실습 후보로 둔다.

---

출처: 이승건(토스 창업자) 강연, 유튜브 채널 "토스 인사이트(TOSS INSIGHT)"의 [재생목록 "토스 인사이트"](https://youtube.com/playlist?list=PL1DJtS1Hv1Piv_MQIHgA_CdNsXyDM9UDM). 강연 내용을 내 말로 정리했고, 사례 수치는 강연에서 소개한 것이다. SQL은 가상 테이블 기준의 예시이며 PostgreSQL 문법이다.

---

**우리 서비스(조직)의 균형점은 어디이고, 그 점을 옮기려면 무엇부터 고쳐야 할까?**
