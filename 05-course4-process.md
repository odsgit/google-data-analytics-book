# 05. 코스 4: Process — 더러운 데이터 클렌징 실전

현업 데이터 분석에서 가장 많은 시간이 들어가는 구간은 화려한 차트를 그리는 단계가 아닙니다. 전체 업무 시간의 70~80%는 비어 있거나, 중복되었거나, 형식이 제각각인 **더러운 데이터(Dirty Data)를 치우는 작업**에 쓰입니다.

코스 4(*Process Data from Dirty to Clean*)는 Google Sheets와 BigQuery Sandbox(무료 티어)를 사용해 정제 파이프라인을 체계적으로 수행하고, 정제 전후의 정합성을 검증하는 실전 루틴을 다룹니다. (2026년 기준, 코스 세부 구성과 메뉴 명칭은 변동 가능)

---

## 1. 더러운 데이터(Dirty Data) 5가지 유형과 처리 순서

데이터를 정제할 때는 눈에 보이는 셀부터 즉흥적으로 고치면 오류가 남습니다. 아래 5가지 유형을 구분하고 **고정된 순서**대로 처리해야 누락을 막을 수 있습니다.

| 유형 | 현업에서 흔한 증상 | 기본 처리 원칙 |
| :--- | :--- | :--- |
| **1. 중복 데이터 (Duplicate)** | 동일 주문 ID나 회원 레코드가 2회 이상 적재 | 고유 키(`order_id` 등) 기준으로 중복 건수 확인 후 최신 행 1건만 유지 |
| **2. 결측치 (Missing / NULL)** | 빈 셀, `NULL`, `N/A`, `-`가 뒤섞여 존재 | 발생 원인을 먼저 파악한 뒤 제거·대체·별도 분류 중 하나를 선택하고 기록 |
| **3. 오탈자·공백 (Inconsistent Text)** | `" 서울"`, `"seoul"`, `"SEOUL"`, `"서울시"` 혼재 | 앞뒤 공백 제거(`TRIM`), 대소문자 통일, 표준 매핑 규칙 적용 |
| **4. 형식 불일치 (Type Mismatch)** | 숫자가 텍스트(`"45,000원"`)로 저장, 날짜 포맷 혼용 | 숫자는 정수·실수형, 날짜는 국제 표준(`YYYY-MM-DD`)으로 일괄 변환 |
| **5. 이상치 (Outlier)** | 나이 `999`, 주행 시간 `-120초`, 결제액 `0`원 | 입력 오류인지 특수 실제 사례(환불·대량 구매)인지 확인 후 분리 처리 |

### 실무 권장 정제 순서 5단계
1. **원본 백업:** `01_raw/` 원본 파일은 그대로 두고 사본에서 작업 시작
2. **중복 제거:** 중복 행이 남으면 이후 평균·합계가 모두 왜곡되므로 가장 먼저 정리
3. **형식·타입 통일:** 날짜(`YYYY-MM-DD`)와 숫자 타입을 먼저 맞춰야 비교·집계가 가능
4. **공백·오탈자 정규화:** 문자열 표기를 통일해 `GROUP BY`나 피벗에서 항목이 쪼개지지 않게 정리
5. **결측치·이상치 의사결정:** 도메인 맥락을 확인해 제거·대체·플래그 분리 여부를 결정하고 기록

---

## 2. 코스 4 핵심 용어 표

| 영어 용어 | 한국어 뜻 | 실무 핵심 개념 |
| :--- | :--- | :--- |
| **Data Integrity** | 데이터 정합성(무결성) | 분석 전 기간 동안 데이터가 정확하고 일관되며 완전하게 유지되는 상태 |
| **Data Cleaning** | 데이터 클렌징 | 부정확·중복·누락·비표준 데이터를 탐지하고 수정 또는 분리하는 전체 과정 |
| **Null / Missing Value** | 결측치 | 값이 비어 있거나 수집되지 않은 상태 (`0`이나 빈 문자열 `""`과 구분해야 함) |
| **Duplicate Record** | 중복 레코드 | 동일한 사건이나 개체가 2개 이상의 행으로 반복 저장된 오류 |
| **Outlier** | 이상치 | 전체 분포에서 비정상적으로 크게 벗어나 평균과 해석을 왜곡하는 극단값 |
| **Type Casting** | 데이터 형변환 | 문자열을 숫자나 날짜처럼 연산 가능한 데이터 타입으로 변환하는 작업(`CAST`) |
| **Verification / Validation** | 정제 검증 | 정제 후에도 원본의 핵심 의미가 손상되지 않았는지 행 수·합계로 대조하는 절차 |
| **Changelog** | 변경 이력 | 정제 과정에서 삭제·수정한 항목, 건수, 사유, 작업 일자를 남긴 기록 문서 |

---

## 3. Google Sheets 실전 클렌징 함수·기능 5개

수만 행 이하의 CSV 파일은 **Google Sheets(무료)**에서 빠르게 눈으로 보며 정제할 수 있습니다. 아래 오염된 샘플 시트(`A1:D5`)를 입력해 5가지 기능을 직접 테스트해 보세요.

```text
   A(주문ID) | B(지역명)     | C(금액원본) | D(카테고리_코드)
2  101       | " seoul "     | 45,000원    | 의류-상의
3  101       | " seoul "     | 45,000원    | 의류-상의
4  102       | "BUSAN"       | 오류값      | 가전-주방
5  103       | "incheon"     | 89,000원    | (빈 셀)
```

### 실습 1. 공백 제거와 대소문자 통일 (`TRIM`, `UPPER` / `PROPER`)
`" seoul "`, `"BUSAN"`, `"incheon"`처럼 들쭉날쭉한 텍스트를 한 번에 정규화합니다.

```excel
=UPPER(TRIM(B2))
=PROPER(TRIM(B2))
```
* 결과 해석: `UPPER(TRIM(B2))`는 `SEOUL`, `PROPER(TRIM(B2))`는 첫 글자만 대문자인 `Seoul`로 통일됩니다.

### 실습 2. 문자열 숫자 변환과 오류 방어 (`IFERROR`, `VALUE`, `SUBSTITUTE`)
`"45,000원"`처럼 단위·쉼표가 붙어 합산이 안 되는 텍스트를 숫자로 바꾸고, 변환 불가 값(`오류값`)은 빈 값 대신 `0`이나 `"검토필요"`로 처리합니다.

```excel
=IFERROR(VALUE(SUBSTITUTE(SUBSTITUTE(C2, ",", ""), "원", "")), "검토필요")
```
* 결과 해석: `45,000원`은 연산 가능한 숫자 `45000`으로 바뀌고, `오류값`은 `#VALUE!` 에러 대신 `"검토필요"`로 안전하게 표시됩니다.

### 실습 3. 구분자 기준으로 컬럼 분리 (`SPLIT`)
`"의류-상의"`처럼 두 정보가 한 셀에 붙어 있을 때 하이픈(`-`)을 기준으로 대분류·소분류 열을 나눕니다.

```excel
=IF(D2="", "", SPLIT(D2, "-"))
```

### 실습 4. 중복 행 일괄 제거 (`Remove Duplicates`)
* 메뉴 경로: 전체 범위 선택 → **`데이터 > 데이터 정리 > 중복 항목 삭제`** (2026년 기준, UI 명칭 변동 가능)
* `데이터에 헤더 행 포함`을 체크한 뒤 고유 기준 열(`주문ID`)을 선택하면 중복된 `101`번 행이 정리되고 삭제 건수가 팝업으로 안내됩니다.

### 실습 5. 조건부 서식으로 결측치·이상치 시각화
* 메뉴 경로: 대상 열 선택 → **`서식 > 조건부 서식`** → 규칙을 **`셀이 비어 있음`** 또는 **`보다 작음: 0`**으로 지정해 붉은 계열 배경색을 입힙니다.
* 수천 행 속에서 빈 셀과 음수 오류를 스크롤만으로 즉시 찾아낼 수 있습니다.

---

## 4. BigQuery Sandbox(무료) 바로 실행 SQL 클렌징 쿼리 5개

데이터가 수십만 건 이상이거나 반복 정제가 필요하면 **BigQuery Sandbox(무료 티어)** SQL이 훨씬 빠르고 재현성이 높습니다. 아래 5개 쿼리는 별도 테이블 없이 쿼리 편집기에 그대로 붙여넣고 `실행(Run)`만 누르면 동작합니다.

### 쿼리 1. 공백·대소문자·오탈자 표준화 (`TRIM`, `UPPER`, `CASE WHEN`)
`" seoul "`, `"서울시"`, `"SEOUL"`처럼 표기가 다른 지역명을 하나의 표준 이름으로 묶습니다.

```sql
WITH raw_orders AS (
  SELECT 101 AS order_id, ' seoul ' AS city UNION ALL
  SELECT 102, '서울시' UNION ALL
  SELECT 103, 'SEOUL' UNION ALL
  SELECT 104, ' busan'
)
SELECT
  order_id,
  CASE
    WHEN UPPER(TRIM(city)) IN ('SEOUL', '서울', '서울시') THEN '서울'
    WHEN UPPER(TRIM(city)) IN ('BUSAN', '부산', '부산시') THEN '부산'
    ELSE UPPER(TRIM(city))
  END AS clean_city
FROM raw_orders;
```

### 쿼리 2. 문자열 금액·날짜 안전 형변환 (`SAFE_CAST`, `REPLACE`, `PARSE_DATE`)
잘못된 값이 섞여 있어도 쿼리 전체가 중단되지 않도록 `CAST` 대신 **`SAFE_CAST`**를 사용합니다. 변환 실패 값은 `NULL`로 반환되어 오류 행만 골라내기 쉽습니다.

```sql
WITH raw_sales AS (
  SELECT 101 AS order_id, '2026/03/05' AS raw_date, '45,000' AS raw_amount UNION ALL
  SELECT 102, '2026/03/06', 'ERROR' UNION ALL
  SELECT 103, '2026/03/07', '120,000'
)
SELECT
  order_id,
  PARSE_DATE('%Y/%m/%d', raw_date) AS clean_date,
  SAFE_CAST(REPLACE(raw_amount, ',', '') AS INT64) AS clean_amount
FROM raw_sales;
```

### 쿼리 3. 결측치 대체와 상태 플래그 분리 (`COALESCE`, `CASE WHEN`)
결측치를 임의로 삭제하기 전에 기본값(`'미분류'`, `0`)으로 대체하되, 추후 필터링할 수 있도록 상태 플래그 컬럼을 함께 만듭니다.

```sql
WITH raw_users AS (
  SELECT 'u01' AS user_id, '서울' AS region, 45000 AS amount UNION ALL
  SELECT 'u02', NULL, 80000 UNION ALL
  SELECT 'u03', '부산', NULL
)
SELECT
  user_id,
  COALESCE(region, '미분류') AS clean_region,
  COALESCE(amount, 0) AS clean_amount,
  CASE
    WHEN amount IS NULL THEN '결측_대체됨'
    ELSE '정상'
  END AS amount_flag
FROM raw_users;
```

### 쿼리 4. 중복 행 탐지 및 최신 1건만 남기기 (`DISTINCT`, `ROW_NUMBER`)
단순 완전 중복은 `SELECT DISTINCT`로 제거하고, 같은 `order_id`에 수정 시점(`updated_at`)이 다른 행이 있다면 `ROW_NUMBER()`로 최신 1건만 남깁니다.

```sql
WITH raw_orders AS (
  SELECT 101 AS order_id, 45000 AS amount, TIMESTAMP '2026-03-01 10:00:00' AS updated_at UNION ALL
  SELECT 101, 50000, TIMESTAMP '2026-03-01 12:00:00' UNION ALL
  SELECT 102, 89000, TIMESTAMP '2026-03-02 09:00:00'
),
ranked AS (
  SELECT
    *,
    ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY updated_at DESC) AS rn
  FROM raw_orders
)
SELECT order_id, amount, updated_at
FROM ranked
WHERE rn = 1;
```

### 쿼리 5. 이상치(Outlier) 구간 분류 및 건수 확인 (`CASE WHEN`, `GROUP BY`)
음수 결제액이나 비정상 초고액 주문을 바로 지우지 않고 구간별로 건수와 합계를 집계해 이해관계자에게 보고할 근거를 만듭니다.

```sql
WITH orders AS (
  SELECT 101 AS order_id, -15000 AS amount UNION ALL
  SELECT 102, 45000 UNION ALL
  SELECT 103, 98000 UNION ALL
  SELECT 104, 99000000
)
SELECT
  CASE
    WHEN amount <= 0 THEN '오류_0이하'
    WHEN amount > 1000000 THEN '검토_고액이상치'
    ELSE '정상'
  END AS quality_status,
  COUNT(*) AS row_count,
  SUM(amount) AS total_amount
FROM orders
GROUP BY quality_status;
```

---

## 5. 정제 검증(Validation) 및 변경 이력(Changelog) 체크리스트

정제를 마쳤다고 바로 차트로 넘어가면 안 됩니다. **정제 전후의 숫자가 논리적으로 맞는지 검증**하고, 무엇을 고쳤는지 짧은 변경 이력을 남겨야 재현성과 신뢰가 확보됩니다.

### 변경 이력(`changelog.md`) 간단 작성 예시

```text
# Data Cleaning Changelog — orders_2026_q1
- 작업일: 2026-04-02 | 작업자: 홍길동
- 원본 파일: 01_raw/20260401_orders_raw_v1.csv (총 12,450행)
- 정제 파일: 02_cleaned/20260402_orders_clean_v1.csv (총 12,180행, 270행 제외 / 2.17%)
  1. order_id 중복 140행 제거 (최신 updated_at 기준 유지)
  2. amount <= 0 테스트·취소 오류 95행 별도 파일(orders_excluded.csv)로 분리
  3. amount 결측치 35행 제외 (원인: 결제창 이탈 미완료 로그 확인)
  4. city 컬럼 공백 제거 및 5개 표준 지역명으로 정규화 완료
```

### 정제 전후 검증 체크리스트
- [ ] **행 수(Row Count) 대조:** `원본 행 수 - 제외 행 수 = 정제 후 행 수`가 정확히 일치한다.
- [ ] **총합(Checksum) 검증:** 정상 주문 기준 총매출 합계가 원본과 정제본 사이에 의도치 않게 변하지 않았다.
- [ ] **고유 키(PK) 유일성 확인:** 정제 완료 테이블에서 `COUNT(*) = COUNT(DISTINCT order_id)`가 성립한다.
- [ ] **데이터 타입 재확인:** 날짜는 날짜형, 금액은 숫자형으로 인식되어 정렬·합산이 정상 동작한다.
- [ ] **Changelog 기록 완료:** 제외 건수, 제외 비율, 대체 기준을 문서나 GitHub `README.md`에 기록했다.

---

## 6. 초보자 시행착오 (Pitfalls) 3가지

### ① 결측치를 원인 확인 없이 일괄 삭제해 표본을 왜곡하는 실수
* **문제:** 빈 값이 보이면 습관적으로 행 전체를 삭제하다가, 실제로는 특정 모바일 OS에서만 누락된 결제 데이터를 통째로 날려버리는 경우가 흔합니다.
* **해결책:** 삭제 전 반드시 `GROUP BY`로 "결측치가 특정 채널·날짜·고객군에 몰려 있는지" 먼저 확인하세요.

### ② 쉼표·단위가 붙은 숫자 텍스트를 숫자로 착각하는 실수
* **문제:** Google Sheets나 CSV에서 `"45,000원"` 또는 `"120,000 "`처럼 텍스트로 저장된 금액은 `SUM()` 계산에서 조용히 `0`으로 빠지거나 정렬이 `"100" < "20"` 순으로 꼬입니다.
* **해결책:** 정제 단계에서 Google Sheets의 `VALUE(SUBSTITUTE(...))`나 BigQuery의 `SAFE_CAST(REPLACE(...))`로 숫자형 변환을 끝낸 뒤 분석으로 넘어가세요.

### ③ 정제 전후 행 수와 합계를 대조하지 않는 실수
* **문제:** 필터를 잘못 걸어 전체 데이터의 40%가 사라졌는데도 눈치채지 못한 채 보고서를 완성하는 치명적 실수가 발생합니다.
* **해결책:** 정제 직전과 직후의 `COUNT(*)`와 `SUM(amount)`를 항상 한 화면에 나란히 출력해 차이의 원인을 100% 설명할 수 있을 때만 다음 단계로 넘어가세요.

---

## 7. 코스 4 통과 체크리스트

다음 장으로 넘어가기 전 아래 5가지를 점검하세요.

- [ ] 더러운 데이터 5가지 유형(중복, 결측치, 오탈자, 형식 불일치, 이상치)의 차이와 권장 처리 순서를 설명할 수 있다.
- [ ] Google Sheets에서 `TRIM`, `UPPER`/`PROPER`, `IFERROR`, `SPLIT`, 중복 제거, 조건부 서식을 직접 실습해 보았다.
- [ ] BigQuery Sandbox에서 `SAFE_CAST`, `COALESCE`, `TRIM`, `CASE WHEN`, `ROW_NUMBER()` 클렌징 쿼리 5개를 실행해 보았다.
- [ ] 정제 전후 행 수·총합 검증과 `changelog.md` 기록 습관을 이해했다.
- [ ] 결측치와 이상치를 무작정 삭제하지 않고 원인을 먼저 확인하는 기준을 세웠다.

깨끗하게 정제된 데이터를 손에 넣었다면, 이제 진짜 분석으로 패턴과 원인을 끌어낼 차례입니다. 다음 장 `06. 코스 5: Analyze — 데이터 집계·결합과 인사이트 도출`에서는 Google Sheets 조회·피벗 함수와 BigQuery SQL의 `GROUP BY`, `JOIN`, `Subquery` 실전 분석 패턴을 집중적으로 다룹니다.
