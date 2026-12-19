# 06. 코스 5: Analyze — 데이터 집계·결합과 인사이트 도출

정제까지 끝난 표는 아직 "깨끗한 재료"일 뿐입니다. 행이 수만 개 쌓여 있는 원천 테이블을 눈으로 훑어서는 어떤 채널이 성장하고 있고 어디서 매출이 새는지 알 수 없습니다.

코스 5(*Analyze Data to Answer Questions*)는 정제된 데이터를 **정렬·필터링·집계·결합**해 패턴과 원인을 숫자로 증명하는 핵심 분석 단계입니다. (2026년 기준, 코스 세부 구성과 메뉴 명칭은 변동 가능)

---

## 1. 정렬·필터링·피벗 테이블 기반 탐색 흐름

실무에서 데이터를 처음 분석할 때는 복잡한 쿼리부터 짜지 않습니다. 아래 **4단계 탐색 흐름**대로 좁혀 들어가면 이상 패턴을 빠르고 정확하게 찾을 수 있습니다.

1. **정렬(Sort)로 양 끝단 확인:** 매출액이나 이용 시간을 내림차순·오름차순으로 정렬해 상위 5건과 하위 5건의 극단 패턴을 먼저 살핍니다.
2. **필터링(Filter)으로 분석 범위 고정:** 테스트 계정, 취소·환불 건, 분석 기간 외 데이터를 제외해 순수 비교 대상을 확정합니다.
3. **피벗 테이블(Pivot Table)로 다차원 요약:** `월별 × 채널별`, `카테고리별 × 고객등급별` 교차표를 만들어 차이가 크게 벌어지는 셀을 찾습니다.
4. **이상 패턴 드릴다운(Drill-down):** 유독 급락하거나 급증한 구간을 발견하면 해당 조건만 필터링해 세부 원인을 추적합니다.

### Google Sheets 피벗 테이블 4영역 배치 가이드

| 영역 | 넣어야 할 컬럼 유형 | 실무 배치 예시 |
| :--- | :--- | :--- |
| **행 (Rows)** | 비교할 주 기준 (범주·기간) | `주문월`, `상품 카테고리` |
| **열 (Columns)** | 교차 비교할 보조 기준 (항목 수 적은 범주) | `채널(모바일/웹)`, `고객등급` |
| **값 (Values)** | 집계할 수치 지표 (`SUM`, `COUNTA`, `AVERAGE`) | `매출 합계`, `주문 건수` |
| **필터 (Filters)** | 전체 표에서 제외하거나 고정할 조건 | `주문상태 = 완료` |

* **실무 팁:** Google Sheets 메뉴 `삽입 > 피벗 테이블`에서 열(Columns)에 고유 항목이 20개 넘는 컬럼(예: 전국 시군구)을 넣으면 표가 가로로 지나치게 넓어집니다. 항목이 많은 기준은 항상 **행(Rows)**에 배치하세요.

---

## 2. 코스 5 핵심 용어 표

| 영어 용어 | 한국어 뜻 | 실무 핵심 개념 |
| :--- | :--- | :--- |
| **Aggregation** | 데이터 집계 | 여러 행의 값을 하나의 요약 수치(`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`)로 묶는 연산 |
| **Pivot Table** | 피벗 테이블 | 드래그만으로 행·열 기준을 바꿔가며 다차원 요약표를 생성하는 스프레드시트 기능 |
| **INNER JOIN / LEFT JOIN** | 내부 조인 / 왼쪽 조인 | 양쪽 테이블 공통 일치 행만 남기는 결합(`INNER`) vs 왼쪽 테이블을 모두 보존하는 결합(`LEFT`) |
| **Subquery** | 서브쿼리 | 메인 쿼리 내부(`WHERE`, `SELECT`, `FROM`)에 중첩해 동적 기준값을 계산하는 보조 쿼리 |
| **CTE (WITH)** | 공통 테이블 표현식 | 복잡한 서브쿼리를 단계별 임시 테이블 이름으로 쪼개 가독성과 재사용성을 높이는 SQL 구문 |
| **Cardinality** | 카디널리티(관계 비율) | 두 테이블을 조인할 때 키가 `1:1`, `1:N`, `N:M` 중 어떤 비율로 매칭되는지 나타내는 구조 |
| **Mean vs Median** | 평균 vs 중앙값 | 전체 합을 개수로 나눈 값(극단값에 민감) vs 크기순 정렬 시 한가운데 값(극단값에 강함) |
| **Data Validation** | 집계 검증 | 계산된 합계·행 수·비율이 원본 및 다른 도구 결과와 일치하는지 교차 확인하는 절차 |

---

## 3. Google Sheets 핵심 분석 함수 5개와 실무 예제

피벗 테이블 외에도 대시보드 요약 표를 만들 때는 조건부 집계와 조회 함수를 자주 씁니다. 아래 주문 시트(`A1:E5`)와 상품 기준표(`G1:H3`)를 기준으로 5개 함수를 익혀두세요.

```text
   A(주문ID) | B(상품코드) | C(채널) | D(금액) | E(상태)     |  G(상품코드) | H(카테고리)
2  101       | P01         | 모바일  | 45000   | 완료        |  P01         | 의류
3  102       | P02         | 웹      | 120000  | 완료        |  P02         | 가전
4  103       | P01         | 모바일  | 60000   | 완료        |
5  104       | P99         | 모바일  | 30000   | 취소        |
```

### 실습 1. 다른 표에서 기준값 가져오기 (`XLOOKUP`)
주문 시트의 `상품코드(B2)`로 상품 기준표에서 `카테고리`를 가져오고, 없는 코드(`P99`)는 `"미등록"`으로 안전하게 표시합니다.

```excel
=XLOOKUP(B2, G2:G3, H2:H3, "미등록")
```

### 실습 2. 기존 엑셀 호환용 조회 (`VLOOKUP`)
회사에서 내려받은 구형 엑셀 파일을 다룰 때는 `VLOOKUP`을 알아두어야 합니다. 마지막 인수 `FALSE`는 정확히 일치하는 값만 찾겠다는 뜻입니다.

```excel
=IFERROR(VLOOKUP(B2, G2:H3, 2, FALSE), "미등록")
```

### 실습 3. 다중 조건 매출 합계 (`SUMIFS`)
단일 조건은 `SUMIF`로 충분하지만, 실무에서는 대부분 복수 조건이 필요합니다. 아래 수식은 **모바일 채널이면서 완료된 주문**의 매출만 합산합니다.

```excel
=SUMIFS(D2:D5, C2:C5, "모바일", E2:E5, "완료")
```
* 결과 해석: `101`번(`45000`)과 `103`번(`60000`)만 합산되어 `105,000`이 반환됩니다.

### 실습 4. 다중 조건 건수 집계 (`COUNTIFS`)
**모바일 채널에서 50,000원 이상이면서 완료된 주문**이 몇 건인지 셉니다.

```excel
=COUNTIFS(C2:C5, "모바일", D2:D5, ">=50000", E2:E5, "완료")
```

### 실습 5. 다중 조건 평균 객단가 (`AVERAGEIFS`)
취소 건을 제외한 **완료 주문 중 모바일 채널의 평균 주문 금액**을 구합니다. 조건에 맞는 행이 없을 때를 대비해 `IFERROR`로 감싸세요.

```excel
=IFERROR(AVERAGEIFS(D2:D5, C2:C5, "모바일", E2:E5, "완료"), 0)
```

---

## 4. BigQuery Sandbox(무료) 바로 실행 SQL 분석 쿼리 5개

**BigQuery Sandbox(무료 티어)**에서 복사해 바로 `실행(Run)`할 수 있는 5가지 핵심 분석 쿼리입니다. (2026년 기준, 무료 쿼리 한도와 콘솔 UI 명칭은 변동 가능)

### 쿼리 1. 그룹 집계와 사후 조건 필터링 (`GROUP BY`, `HAVING`)
채널별 주문 수·총매출·평균 주문액을 계산한 뒤, 표본이 너무 적은 채널(2건 미만)을 `HAVING`으로 제외합니다.

```sql
WITH orders AS (
  SELECT 101 AS order_id, '모바일' AS channel, 45000 AS amount, '완료' AS status UNION ALL
  SELECT 102, '모바일', 60000, '완료' UNION ALL
  SELECT 103, '웹', 120000, '완료' UNION ALL
  SELECT 104, '웹', 80000, '완료' UNION ALL
  SELECT 105, '오프라인', 35000, '완료' UNION ALL
  SELECT 106, '모바일', 30000, '취소'
)
SELECT
  channel,
  COUNT(order_id) AS order_count,
  SUM(amount) AS total_sales,
  ROUND(AVG(amount), 0) AS avg_amount
FROM orders
WHERE status = '완료'
GROUP BY channel
HAVING COUNT(order_id) >= 2
ORDER BY total_sales DESC;
```

### 쿼리 2. `LEFT JOIN`으로 미구매 고객 찾아내기 (`INNER` vs `LEFT JOIN`)
회원 테이블과 주문 테이블을 `LEFT JOIN`으로 결합하면 **가입만 하고 아직 한 번도 주문하지 않은 고객**까지 놓치지 않고 추출할 수 있습니다.

```sql
WITH customers AS (
  SELECT 1 AS customer_id, '김민수' AS name UNION ALL
  SELECT 2, '이서연' UNION ALL
  SELECT 3, '박지훈'
),
orders AS (
  SELECT 101 AS order_id, 1 AS customer_id, 45000 AS amount UNION ALL
  SELECT 102, 2, 120000
)
SELECT
  c.customer_id,
  c.name,
  COALESCE(o.amount, 0) AS amount,
  CASE WHEN o.order_id IS NULL THEN '미구매' ELSE '구매완료' END AS buyer_status
FROM customers AS c
LEFT JOIN orders AS o
  ON c.customer_id = o.customer_id
ORDER BY c.customer_id;
```

### 쿼리 3. 조건부 세그먼트 집계 (`CASE WHEN` + `GROUP BY`)
주문 금액을 3개 티어로 묶어 구간별 주문 건수와 매출 기여도를 비교합니다.

```sql
WITH orders AS (
  SELECT 101 AS order_id, 25000 AS amount UNION ALL
  SELECT 102, 65000 UNION ALL
  SELECT 103, 140000 UNION ALL
  SELECT 104, 180000 UNION ALL
  SELECT 105, 42000
)
SELECT
  CASE
    WHEN amount >= 100000 THEN '고액(10만 이상)'
    WHEN amount >= 50000 THEN '중액(5만~10만)'
    ELSE '소액(5만 미만)'
  END AS price_tier,
  COUNT(*) AS order_count,
  SUM(amount) AS tier_sales
FROM orders
GROUP BY price_tier
ORDER BY tier_sales DESC;
```

### 쿼리 4. 서브쿼리로 전체 평균 이상 고액 주문 추출 (`Subquery`)
평균값을 수동으로 적어 넣지 않고 서브쿼리로 동적 계산해 비교합니다.

```sql
WITH orders AS (
  SELECT 101 AS order_id, 25000 AS amount UNION ALL
  SELECT 102, 45000 UNION ALL
  SELECT 103, 95000 UNION ALL
  SELECT 104, 150000
)
SELECT
  order_id,
  amount
FROM orders
WHERE amount > (
  SELECT AVG(amount)
  FROM orders
)
ORDER BY amount DESC;
```

### 쿼리 5. 다단계 CTE(`WITH`)로 고객 등급별 매출 요약
실무 분석은 한 번의 `GROUP BY`로 끝나지 않습니다. 먼저 고객별 누적 구매액을 만든 뒤(1단계), 등급을 부여하고(2단계), 최종 등급별 매출을 집계(3단계)하는 CTE 패턴을 익혀두세요.

```sql
WITH orders AS (
  SELECT 1 AS user_id, 80000 AS amount UNION ALL
  SELECT 1, 90000 UNION ALL
  SELECT 2, 45000 UNION ALL
  SELECT 3, 200000
),
user_totals AS (
  SELECT
    user_id,
    COUNT(*) AS order_cnt,
    SUM(amount) AS total_spent
  FROM orders
  GROUP BY user_id
),
user_grades AS (
  SELECT
    user_id,
    total_spent,
    CASE WHEN total_spent >= 150000 THEN 'VIP' ELSE '일반' END AS grade
  FROM user_totals
)
SELECT
  grade,
  COUNT(*) AS user_count,
  SUM(total_spent) AS grade_sales
FROM user_grades
GROUP BY grade
ORDER BY grade_sales DESC;
```

---

## 5. 집계 오류 점검 체크리스트 (Validation)

분석 수치를 보고서에 옮기기 전, 아래 5가지 함정에 걸리지 않았는지 반드시 검산하세요.

- [ ] **조인 전후 행 수·합계 대조:** `JOIN` 실행 전의 원본 주문 건수·총매출 합계가 `JOIN` 이후 부풀려지지 않았는지 확인했다.
- [ ] **평균과 중앙값 동시 확인:** 금액·소요 시간처럼 오른쪽 꼬리가 긴 데이터는 평균(`AVG`)과 중앙값(`MEDIAN` / `APPROX_QUANTILES`)을 함께 점검했다.
- [ ] **비율의 평균 금지:** 일별 전환율을 구한 뒤 이를 다시 단순 평균(`AVG`)하지 않고, `전체 전환 수 / 전체 방문자 수`로 가중 계산했다.
- [ ] **분모 0 및 결측 처리 확인:** `NULL` 행이 `COUNT(*)`와 `COUNT(컬럼명)`에서 다르게 집계된다는 점을 감안해 정확한 분모를 썼다.
- [ ] **단위·기간 일치 확인:** 원화/달러, 부가세 포함/제외, 비교 기간의 영업일 수(예: 2월 28일 vs 3월 31일)가 맞는지 확인했다.

---

## 6. 초보자 시행착오 (Pitfalls) 3가지

### ① `WHERE`와 `HAVING`을 혼동해 문법 오류를 내는 실수
* **문제:** `WHERE SUM(amount) > 100000`처럼 집계 함수를 `WHERE` 절에 적어 실행 에러를 겪는 경우가 매우 흔합니다.
* **해결책:** 개별 행을 먼저 거르는 조건은 **`WHERE`**(`GROUP BY` 이전), 묶어 놓은 그룹의 합계·개수를 거르는 조건은 **`HAVING`**(`GROUP BY` 이후)에 쓴다고 구분하세요.

### ② 다대다(N:M) 조인으로 매출 수치가 2~3배 부풀려지는 실수
* **문제:** 주문 테이블과 쿠폰·상품 상세 테이블처럼 키가 여러 번 등장하는 표를 그대로 `JOIN`하면 동일 주문 금액이 중복 합산되어 매출이 크게 부풀려집니다.
* **해결책:** 조인 전에 항상 조인 키의 유일성(`COUNT(*) = COUNT(DISTINCT key)`)을 먼저 확인하고, 필요하면 CTE에서 키 단위로 먼저 `GROUP BY` 집계한 뒤 `JOIN`하세요.

### ③ 극단값이 섞인 분포에서 평균(`AVG`)만 보고하는 실수
* **문제:** 일반 고객 99명이 3만 원을 쓰고 법인 고객 1명이 3,000만 원을 결제하면 평균 객단가가 약 33만 원으로 왜곡되어, 잘못된 가격 정책으로 이어집니다.
* **해결책:** 분포가 한쪽으로 치우친 금액·체류 시간 지표는 항상 **중앙값(Median)**과 사분위수(상위 25%·하위 25%)를 함께 확인하세요.

---

## 7. 코스 5 통과 체크리스트

다음 장으로 넘어가기 전 아래 5가지를 점검하세요.

- [ ] 정렬 → 필터링 → 피벗 테이블 → 드릴다운의 4단계 탐색 흐름을 Google Sheets에서 직접 수행해 보았다.
- [ ] Google Sheets에서 `XLOOKUP`/`VLOOKUP`, `SUMIFS`, `COUNTIFS`, `AVERAGEIFS` 수식을 목적에 맞게 작성할 수 있다.
- [ ] BigQuery Sandbox에서 `GROUP BY`/`HAVING`, `LEFT JOIN`, `CASE WHEN`, 서브쿼리, 다단계 CTE(`WITH`) 쿼리 5개를 직접 실행해 보았다.
- [ ] 중복 조인으로 인한 수치 뻥튀기, 평균의 함정, 비율의 단순 평균 오류를 스스로 검산해 걸러낼 수 있다.
- [ ] `WHERE`(집계 전)와 `HAVING`(집계 후)의 실행 순서 차이를 명확히 구분할 수 있다.

데이터 속에서 숫자로 증명된 핵심 원인을 찾아냈다면, 이제 의사결정권자가 5초 만에 이해하도록 눈으로 보여줄 차례입니다. 다음 장 `07. 코스 6: Share — Tableau Public 시각화와 스토리텔링`에서는 차트 선택 기준, Tableau Public 무료 발행 절차, 그리고 `So What?` 두괄식 발표 구성을 다룹니다.
