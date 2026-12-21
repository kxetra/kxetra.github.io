---
title: "[아이펠 데이터인텔리전스 부트캠프] 쿠폰 캠페인 효과 분석 프로젝트 회고"
date: 2026-12-20 00:00:00 +0900
categories: [데이터 인텔리전스, 캠페인 분석]
tags: [쿠폰캠페인, 캠페인효과분석, 마케팅분석, CRM, 이중차분, 홀드아웃, 무작위비교, AB테스트, 지표설계, 이슈트리, 데이터분석, 데이터분석가, 의사결정, 데이터인텔리전스, 경력확장, 아이펠, AIFFEL, 모두의연구소, 아이펠데이터인텔리전스, 데이터인텔리전스부트캠프, 부트캠프, 러닝로그, 프로젝트회고]
image:
  path: /assets/img/posts/2026-12-coupon-campaign-holdout/fig0-exec.png
  alt: 의사결정자용 한 장. 결론, 근거 세 가지, 처방과 비용
description: 쿠폰을 보낸 뒤 매출이 올랐다면 그것은 쿠폰 덕분일까. 공개 장보기 데이터로 지표 설계, 이슈 트리, 판정, 다음 캠페인의 실험 설계까지 따라간다. 바꿀 것은 예산이 아니라 캠페인을 보내는 방식이다.
---

<style>article .kw{color:#5B21B6;font-weight:500}[data-mode=dark] article .kw{color:#C4B5FD}article small{display:block;color:#6E6E7C;font-size:.86em;line-height:1.6;margin:.2em 0 .9em}article small b{color:#6E6E7C;font-weight:700}article img{margin:.6em 0}</style>


![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-domain.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-exec.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-opening.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-principles.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-role.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b1.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-question.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b2.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-metric-frames.svg)

<span class="kw">값을 채워 보니 이랬다.</span> 매출 합계를 산 가구 수, 가구당 장바구니 수, 장바구니당 매출 세 칸으로 나눠 매출이 늘어난 몫이 어디서 왔는지 본다. <span class="kw">늘어난 몫의 74.5%가 장바구니당 매출에서 왔다</span>.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig8-metric-tree.svg)
**그림 1. 지표 나무(Metric Tree)**: 매출이 늘어난 몫의 74.5%는 장바구니당 매출에서 왔다. 맨 왼쪽은 매출 합계이고, 오른쪽 칸은 그것을 <span class="kw">곱셈</span>으로 쪼갠 세 값과 측정할 수 없는 두 칸이다. 점선 칸은 값이 없어 비워 둔 칸이다. 단골 2,500가구 전체 기준으로 매출 합계는 두 기간 사이에 5.31% 늘었고, 산 가구 수(2,444 → 2,464)와 가구당 장바구니 수(49.40 → 49.65)는 거의 그대로였으며, <span class="kw">장바구니당 매출</span>이 28.87달러에서 30.01달러로 3.93% 늘었다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-blanks.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b3.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-issue.svg)

과거형 트리(왜)와 미래형 트리(어떻게)를 나란히 놓아, 이미 있는 기록으로 찾은 답이 다음 캠페인의 어느 결정에 쓰이는지 잇는다. 미래형 트리에서 가장 먼저 할 일은 <span class="kw">발송 전에 200~300가구를 무작위로 빼 두는 것</span>이다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig7-two-issue-trees.svg)
**그림 2. 이슈 트리(Issue Tree)**: 위는 과거형 트리(왜), 아래는 미래형 트리(어떻게)이다. 과거형 트리의 답이 미래형 트리의 어느 결정에 쓰이는지 먼저 정했다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b4.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-priority.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b5.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-design.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig9-ghost-charts.svg)
**그림 3. 고스트 차트(Ghost Chart)** 네 장: 숫자를 넣기 전에 결론의 빈칸부터 그렸다. 회색은 아직 값이 없다는 표시이고, □는 값이 들어갈 <span class="kw">빈칸</span>이다. 분석의 범위는 이 네 장의 빈칸을 채우는 일로 정했고, 뒤에 나오는 결과 그림은 이 빈 그림에 실제 값을 채운 것이다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig3-did-concept.svg)
**그림 4. 기울기 차트(Slope Chart)**: 기간 중 오른 양에서 모두에게 온 몫을 빼야 캠페인 몫이 남는다. 숫자는 설명을 위한 <span class="kw">예시</span>이다. 받은 가구가 6달러 올랐어도 받지 않은 가구도 같은 기간 5달러 올랐다면, 캠페인 몫은 1달러다.

지표마다 쿠폰 캠페인 효과를 가려낼 수 있는 가장 작은 크기(감지 한계)를 먼저 계산했다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig10-detection-limits.svg)
**그림 5. 가로 막대 차트(Horizontal Bar Chart)**: 이보다 작은 변화는 평소의 흔들림과 구별되지 않는다. 막대 하나가 지표 하나의 <span class="kw">감지 한계</span>(캠페인 25개의 중앙값)이다. 장바구니 지표는 흔들림이 더 커서, 품목 수는 ±16.10%보다 작은 변화를 가려낼 수 없다. 예를 들어 쿠폰이 매출을 5% 올렸더라도, 이 데이터로는 그 5%를 <span class="kw">0과 구별할 수 없다</span>는 뜻이다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b6.svg)

네 분야는 지표 다섯 개(매출, 방문, 장바구니 품목 수, 장바구니 종류 수, 이탈 상태로 지낸 날의 비율)로 측정했다. 지표 다섯 개마다 캠페인 25개의 판정을 한 줄로 모았다. <span class="kw">다섯 지표 모두 '효과 확인 못 함'이 대부분</span>이다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig1-verdicts.svg)
**그림 6. 100% 누적 가로 막대 차트(100% Stacked Bar Chart)**: 다섯 지표 모두 "효과 확인 못 함"이 대부분이다. 막대 하나가 지표 하나이고, 칸 하나가 판정한 캠페인 25개 가운데 그 판정을 받은 캠페인 수이다. 매출 지표에서 캠페인 25개는 효과 있음 1개, 확인 못 함 19개, 음의 효과 4개, 판정 보류 1개로 나뉘었다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-verdict.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig11-forest-sales.svg)
**그림 7. 포레스트 플롯(Forest Plot)**: 캠페인별 매출 효과와 95% 구간이다. 점은 쿠폰 캠페인 효과, 선은 95% 구간, 옅은 띠는 <span class="kw">평소의 흔들림</span>(감지 한계 ±8.93%)이다. 구간 전체가 0보다 위에 있는 캠페인은 23번 하나뿐이다.

캠페인 25개와 지표 5개, 125칸의 판정을 한 표에 놓으면 '효과 있음'이 <span class="kw">지표가 아니라 캠페인을 따라 몰리는지</span> 보인다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig12-verdict-heatmap.svg)
**그림 8. 하이라이트 테이블(Highlight Table)**: 캠페인 25개 × 지표 5개의 판정이다. 칸 안의 숫자는 쿠폰 캠페인 효과의 크기, 색은 판정이다. 125칸 가운데 짙은 보라(효과 있음)는 <span class="kw">캠페인 23</span>의 매출과 이탈일 비율 2칸이다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-robust.svg)

비교할 가구를 바꿔도 같은 판정이 나오는지 다시 측정했다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig15-robustness.svg)
**그림 9. 100% 누적 막대 차트 · 구간이 있는 점 차트(Dot Plot with Intervals)**: 비교 방법을 바꾸면 판정이 흔들린다. 왼쪽은 대상 범위를 바꾼 매출 판정의 구성, 오른쪽은 <span class="kw">캠페인 23</span>의 효과를 세 가지 비교로 다시 측정한 값이다. 추세가 비슷한 짝끼리 견주면 구간이 −29.30~+79.00%로 0을 지난다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-reasons.svg)

첫 번째 이유인 출발선 차이를 캠페인마다 확인했다. <span class="kw">25개 캠페인 모두 캠페인 대상 가구의 캠페인 전 매출이 비교 가구보다 높았다</span>.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig2-preperiod-gap.svg)
**그림 10. 덤벨 차트(Dumbbell Chart)**: 쿠폰은 원래 더 많이 사던 가구에 갔다. 한 줄이 캠페인 하나다. 받은 가구는 캠페인 전부터 주당 <span class="kw">58.04~91.62달러</span>를, 같은 기간 어떤 캠페인도 받지 않은 가구는 36.84~55.67달러를 썼다.

세 번째 이유를 캠페인 25개로 직접 확인했다. <span class="kw">쿠폰을 받은 가구가 적은 캠페인일수록 감지 한계가 컸다</span>. 다음 캠페인은 비교할 가구를 충분히 확보해야 한다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig13-size-vs-limit.svg)
**그림 11. 추세선이 있는 산점도(Scatter Plot with Trend Line)**: 받은 가구가 적을수록 측정할 수 있는 쿠폰 캠페인 효과의 크기가 커진다. 점 하나가 캠페인 하나다. 30가구에 보낸 캠페인 2는 <span class="kw">±28.67%</span>, 800가구가 넘는 캠페인들은 ±7.01~8.13%까지 측정할 수 있었다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-ml.svg)

쿠폰을 쓸 가구를 고르는 점수를 순서와 확률 두 면에서 확인했다. 시험 쌍 전체를 점수 순으로 한 줄로 세우면 상위 20%가 쿠폰 사용의 63.9%를 차지해 <span class="kw">순서는 잘 맞지만, 중간 점수대는 실제보다 높게 예측한다</span>.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig14-ml-gains-calibration.svg)
**그림 12. 누적 이득 차트 · 보정 차트(Cumulative Gains · Calibration Plot)**: 순서는 잘 고르지만, 점수를 확률로 그대로 읽으면 안 된다. 왼쪽은 <span class="kw">점수</span> 높은 순으로 고를수록 쿠폰 사용을 얼마나 잡는지, 오른쪽은 예측한 확률과 실제 사용 비율이다. 중간 점수대에서는 예측 13.0%에 실제 6.1%처럼 실제보다 높게 본다. 점수는 "누구부터 보낼까"의 순서로만 쓴다.

<small>AUC: 1이면 완벽하고 0.5면 무작위로 고른 것과 같다. 이 모델은 전체 0.833, 처음 받는 가구 0.747이다. 모델의 몫은 규칙보다 훨씬 낫다는 것이 아니라, 여러 신호를 한 점수로 모아 명단을 자동으로 만든다는 데 있다.</small>

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b7.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-findings.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-actions.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b8.svg)

발송 전에 몇 가구를 빼 두면 쿠폰 캠페인 효과를 얼마만큼 측정할 수 있는지 계산했다. <span class="kw">200가구면 9.86%, 300가구면 8.55%</span>까지 측정할 수 있다. 지난 규모로는 13.61%까지만 측정할 수 있었다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig5-holdout-mde.svg)
**그림 13. 라인 차트(Line Chart)**: 200~300가구만 빼 두어도 8.55~9.86%의 매출 변화를 믿을 수 있게 측정한다. 가로축은 <span class="kw">무작위로 빼 둔 가구</span> 수, 세로축은 그때 80% 확률로 잡아낼 수 있는 가장 작은 매출 변화다. 점선은 지난 캠페인 규모로 잡을 수 있던 13.61%이다.

다음 캠페인의 쿠폰 캠페인 효과를 측정할 수 있게 보내는 순서를 네 단계로 정리했다. <span class="kw">추가 집행비 없이 발송 명단을 정하는 방식만 바꾼다</span>.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig6-measurable-flow.svg)
**그림 14. 플로우차트(Flowchart)**: 쿠폰 캠페인 효과가 숫자로 남는 캠페인의 네 단계다. 측정할 것을 먼저 적고, 발송 전에 <span class="kw">무작위로 빼</span>고, 한 가구에 같은 기간 캠페인 하나만 보내고, 끝나는 날 보낸 가구와 빼 둔 가구를 비교한다.

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-experiment.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-b9.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-next.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-ask.svg)

![](/assets/img/posts/2026-12-coupon-campaign-holdout/fig0-oneline.svg)

이 분석을 우리 조직의 문제에 적용해 보고 싶거나 궁금한 점이 있으면 <span class="kw">댓글</span>로 남겨 주세요.

분석 방법과 숫자 검증 과정이 궁금하시면 [네이버 블로그 글](https://blog.naver.com/kxetra/224524165149)에 댓글로 남겨 주세요.

📂 [DATA] [dunnhumby, The Complete Journey](https://www.dunnhumby.com/source-files/) (공개 데이터, 사용자 가이드 2023년판), 이용 조건은 원문 페이지 안내를 따름

## 부록

### 부록 A. 방법 상세

- <span class="kw">쿠폰 캠페인 효과 = </span>(받은 가구의 캠페인 기간 주간 평균 − 캠페인 전 주간 평균) − (받지 않은 가구의 같은 차이). 받은 가구의 캠페인 전 평균에 대한 비율로 나타냈다. 받지 않은 가구는 그 캠페인 기간에 어떤 캠페인도 받지 않은 가구다.
- 구간: 가구를 다시 뽑아 <span class="kw">1만 번</span> 계산한 쿠폰 캠페인 효과의 2.5%와 97.5% 지점.
- 판정 다섯 가지: 효과 있음(구간이 0보다 위, <span class="kw">위약 검사</span> 통과), 확인 못 함(구간이 0을 포함), 음의 효과(구간이 0보다 아래), <span class="kw">판정 보류</span>(위약 검사에서 0을 벗어남), 판정 안 함(받은 가구 30가구 미만).
- 쿠폰 캠페인 효과가 없어도 표본 변동만으로 3개 이상 나올 확률: 캠페인 하나에서 "<span class="kw">효과 있음</span>"이 잘못 나올 확률을 2.5%로 두고 이항분포(n = 25)로 계산하면 약 2.4%다. 캠페인끼리 비교 가구를 나눠 쓰므로 25개가 완전히 독립은 아니어서, 이 값은 대략의 값이다.

### 부록 B. 코드

원리는 둘이다. 판정은 <span class="kw">표본 크기 → 비교의 공정성 → 효과 구간</span> 순서로 하고, 다음 캠페인의 규모는 <span class="kw">빼 둔 가구와 받는 가구가 많을수록 작은 쿠폰 캠페인 효과까지 잡힌다</span>는 식으로 정한다. 아래 코드는 공식 실행본의 규칙을 그대로 옮긴 것이고, 실행하면 주석에 적은 값이 그대로 나온다(파이썬 3, 표준 라이브러리만 씀).

```python
# =============================================================
# 쿠폰 캠페인 판정에 쓴 계산 네 가지 (공식 실행 af763fc의 규칙을 옮긴 것)
# 실행: python coupon_checks.py  → 아래 주석의 값이 그대로 나온다
# =============================================================
from math import comb, sqrt          # comb: 조합 수(n개 중 k개), sqrt: 제곱근
```
{: file="coupon_checks.py" }

**B-1. 판정 규칙: 캠페인 하나를 다섯 판정 가운데 하나로**

**무엇을 하나:** 쿠폰 캠페인 효과의 95% 구간과 <span class="kw">위약 검사</span> 구간을 받아 판정 이름을 돌려준다. **왜 이 순서인가:** 표본이 너무 작으면 판정하지 않고, 아무 일도 없던 기간에 이미 차이가 나면(비교가 기울었으면) 효과 구간을 보기 전에 멈춘다. 이 순서가 "음의 효과"를 성급히 믿지 않게 막는다.

```python
# ── 1. 판정 규칙 ────────────────────────────────────────────
# 캠페인 하나의 효과를 다섯 가지 판정 가운데 하나로 바꾼다.
# 순서가 중요하다: 표본 크기 → 비교의 공정성(위약 검사) → 효과 구간
def verdict(n_treated, effect_ci, placebo_ci, min_n=30):
    lo, hi = effect_ci               # 효과의 95% 구간 (아래 끝, 위 끝), 단위 %
    p_lo, p_hi = placebo_ci          # 캠페인이 없던 기간에 같은 계산을 한 95% 구간
    if n_treated < min_n:            # 받은 가구가 30가구 미만이면
        return "판정 안 함"           #   흔들림이 너무 커서 판정하지 않는다
    if p_lo > 0 or p_hi < 0:         # 아무 일도 없던 기간인데 0에서 벗어났다면
        return "판정 보류"           #   두 무리가 원래 다르게 움직인다: 비교가 공정하지 않다
    if lo > 0:                       # 구간 전체가 0보다 위
        return "효과 있음"
    if hi < 0:                       # 구간 전체가 0보다 아래
        return "음의 효과"
    return "효과 확인 못 함"          # 구간이 0을 지난다: 있다고도 없다고도 말할 수 없다


# 캠페인 23(받은 179가구): 효과 +13.6% [2.7, 25.6], 위약 +4.2% [-3.1, 12.2]
print(verdict(179, (2.7, 25.6), (-3.1, 12.2)))      # 효과 있음
# 캠페인 26(받은 223가구): 효과 -3.1% [-9.5, 3.5], 위약 -1.6% [-7.9, 5.4]
print(verdict(223, (-9.5, 3.5), (-7.9, 5.4)))       # 효과 확인 못 함
```
{: file="coupon_checks.py" }

**B-2. 감지 한계: 평소의 흔들림이 어느 크기까지였나**

**무엇을 하나:** <span class="kw">위약 검사</span> 구간 폭의 절반을 낸다. **어디에 쓰나:** 판정한 캠페인 25개 값의 가운데 값(±8.93%)이 "이 데이터로 가려낼 수 있는 가장 작은 매출 변화"다.

```python
# ── 2. 감지 한계 ────────────────────────────────────────────
# 위약 검사 구간 폭의 절반 = "평소의 흔들림"이 어느 크기까지였나.
# 이보다 작은 효과는 흔들림과 구별되지 않는다.
def detection_limit(placebo_ci):
    p_lo, p_hi = placebo_ci
    return (p_hi - p_lo) / 2

print(round(detection_limit((-7.93, 5.43)), 2))       # 6.68  (캠페인 26)
# 판정한 캠페인 25개의 감지 한계를 모아 가운데 값을 대표로 쓴다 → 글의 ±8.93%
```
{: file="coupon_checks.py" }

**B-3. 최소 검출 효과: 다음 캠페인을 몇 가구로 설계할까**

**무엇을 하나:** 빼 둘 가구 수(h)를 넣으면, 80% 확률로 잡아낼 수 있는 가장 작은 매출 변화를 낸다. **어디에 쓰나:** 다음 캠페인을 발송하기 전에 규모를 정한다. 받는 가구 수(sent)를 직접 넣으면 <span class="kw">302가구</span> 명단처럼 작은 발송에도 다시 계산된다.

```python
# ── 3. 최소 검출 효과: 다음 캠페인을 몇 가구로 설계할까 ──────────
# 빼 둔 가구(h)와 받는 가구가 많을수록 두 평균의 차이가 덜 흔들린다.
KP = 125.826      # 지난 캠페인의 매출 변동 × (1.96 + 0.84), 유의 수준 5%·검정력 80%
CORE = 1077       # 핵심 고객 가구 수

def mde(h, sent=None):
    sent = CORE - h if sent is None else sent      # 받는 가구: 기본은 나머지 전부
    return KP * sqrt(1 / h + 1 / sent)            # 잡아낼 수 있는 가장 작은 매출 변화(%)

for h in (200, 300):
    print(h, round(mde(h), 1))                    # 200 9.9 / 300 8.6
print(round(mde(171, sent=171), 1))               # 13.6  지난 규모(171 대 171)
```
{: file="coupon_checks.py" }

**B-4. "25개 중 3개 이상" 기준이 엄격한 이유**

**무엇을 하나:** 쿠폰 캠페인 효과가 전혀 없을 때 25개 중 3개 이상이 우연히 "효과 있음"이 될 확률을 이항분포로 계산한다. **왜 필요한가:** 캠페인을 많이 판정할수록 우연한 "효과 있음"이 늘어나므로, 기준을 개수로 정했다.

```python
# ── 4. "25개 중 3개 이상" 기준이 엄격한 이유 ───────────────────
# 효과가 전혀 없어도 캠페인 하나가 우연히 "효과 있음"이 될 확률을 2.5%로 두면,
# 25개 가운데 3개 이상이 우연히 나올 확률은 약 2.4%다.
p, n = 0.025, 25
p_3_or_more = 1 - sum(comb(n, k) * p**k * (1 - p)**(n - k) for k in range(3))
print(round(p_3_or_more, 4))                      # 0.0238
```
{: file="coupon_checks.py" }

### 부록 C. 검증

| 무엇을 | 어떻게 확인했나 |
| --- | --- |
| 원천 데이터 | 거래 행 수 2,595,732를 원천 표와 대조 |
| 지표 설계표 | 덕디비(DuckDB)와 판다스(pandas)로 따로 계산해 84칸을 대조, 불일치 0 |
| 판정 숫자 | 분야마다 다른 방법으로 같은 숫자를 다시 계산(장바구니 1,650칸 모두 일치) |
| 재실행 | 분석팀이 다른 난수 시드로 분석을 다시 돌려 판정이 같게 나오는지 확인했고, 같은 설정으로 다시 돌린 결과와 처음 결과의 숫자 차이가 0이었다 |
| 글의 숫자 | 숫자가 들어간 그림은 모두 공식 실행본 af763fc의 결과 파일에서 다시 계산하고, 그림을 그리는 코드 안에서 글의 숫자와 대조(assert)한 뒤 그렸다 |
| 숫자의 출처 | 모든 숫자는 공식 실행본 run-20261210_af763fc 한 곳과, 같은 실행에서 만든 지표 설계표·가설 표·검증 결과표에서 가져왔다 |

**이 글을 쓰며 다시 확인한 것(2026년 12월 20일):** 공식 실행본의 결과 파일(analysis1~5.json)을 읽어 글의 숫자를 따로 다시 계산했다.

| 확인한 것 | 방법 | 결과 |
| --- | --- | --- |
| 판정 다섯 가지 | 매출 30개 캠페인의 구간과 위약 구간에 판정 규칙을 다시 적용 | 30개 모두 일치. 효과 있음 1 · 확인 못 함 19 · 음의 효과 4 · 판정 보류 1 · 판정 안 함 5 |
| 감지 한계 | 위약 95% 구간 폭의 절반을 다시 계산해 중앙값 | 매출 8.93% · 방문 9.72% · 품목 수 16.10% · 종류 수 13.83% · 이탈일 비율 4.11%p, 모두 일치 |
| 가구 수 | 대상과 받은 가구, 판정 캠페인 수 | 1,077 · 1,037 · 25개(받은 가구 30 이상), 받은 가구 중앙값 171 |
| 3개 이상 기준 | 이항분포 n = 25, p = 0.025 | 0.0238(약 2.4%) |
| 최소 검출 효과 | 125.826 × √(1/h + 1/(1,077 − h)) | 200가구 9.86% · 300가구 8.55% · 지난 규모 13.61% |
| 머신러닝 누수 | 공식 실행의 점검 C-01~C-08 결과와 학습·시험 쌍 수, 명단 기준 주 | 8개 모두 통과. 4,890 + 2,318 = 7,208쌍. 변수 101주까지, 기준 102주 |
| 머신러닝 성능 | AUC와 구간, 상위 20% 포착률 | 0.833(0.806~0.859), 61%. 보정은 중간 점수대에서 높게 봄 |

**확인하지 못한 것:**

- 원천 거래 데이터(CSV)로 <span class="kw">처음부터 다시 돌리는 일</span>은 이번에 하지 못했다. 공식 실행본의 결과 파일과, 그 실행의 독립 재계산 기록(숫자 재현 통과)까지 확인했다.
- 공식 실행의 견고성 검증(verify1~4)은 숫자 재현은 모두 통과했지만, 비교 방법을 바꾼 재계산에서 판정이 달라져 "<span class="kw">전체 통과</span>"는 아니다. 이것이 6-6절과 결론의 "확정할 수 없음"의 근거다.
- 대상을 "2년 매출 상위 80%"로 고른 기간(17~101주)에 캠페인 기간이 섞여 있다. <span class="kw">캠페인 뒤 떠난 가구</span>가 대상에서 빠졌을 수 있어 쿠폰 캠페인 효과가 좋게 보일 수 있다. 단골 전체 2,500가구로 다시 계산해 영향을 보았지만, 이 편향을 없앤 것은 아니다.

### 부록 D. 용어

| 용어 | 뜻 |
| --- | --- |
| 이중차분(Difference-in-Differences) | 받은 무리의 변화에서 받지 않은 무리의 변화를 빼 캠페인 몫을 남기는 비교 |
| 위약 검사(Placebo Test) | 캠페인이 없던 기간에 같은 계산을 해 0 근처가 나오는지 보는 확인 |
| 감지 한계(Detection Limit) | 캠페인이 없던 기간의 위약 검사 95% 구간 폭의 절반. 지난 캠페인에서 평소의 흔들림이 어느 크기까지였나 |
| 최소 검출 효과(Minimum Detectable Effect) | 정한 규모의 실험에서 80% 확률로 잡아낼 수 있는 가장 작은 쿠폰 캠페인 효과. 다음 캠페인의 규모를 정할 때 쓴다 |
| 가드레일 지표(Guardrail Metric) | 성공 지표가 좋아지는 동안 나빠지면 안 되는 지표 |
| 사전 기록(Pre-registration) | 측정할 지표·성공 기준·기간을 결과를 보기 전에 적어 두는 일 |
| 무작위 비교군(Holdout) | 발송 전에 무작위로 빼 두어 받지 않게 한 고객 무리 |
| 평균으로의 회귀(Regression to the Mean) | 유난히 높던 값이 시간이 지나 평소 수준으로 돌아오는 현상 |
| 부트스트랩(Bootstrap) | 표본을 다시 뽑아 계산을 되풀이해 값의 흔들림 범위를 구하는 방법 |

---

_이 글은 미국 식료품 유통사의 공개 장보기 데이터(dunnhumby The Complete Journey, 단골 2,500가구 약 2년)를 함께한 프로젝트에서 분석한 결과를 바탕으로 했다. 원 데이터와 가구 단위 결과는 공개하지 않는다._

「프로젝트 팀장 기록 | 쿠폰 캠페인 효과 분석」 참조
