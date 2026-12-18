# 03. 코스 3~4: 데이터 수집과 클렌징 (SQL & 스프레드시트)

데이터 분석 실무에서는 분석 모델을 돌리는 시간보다 **더러운 데이터를 치우는 시간**이 훨씬 깁니다. 현장에서는 전체 작업 시간의 70~80%가 데이터 준비와 정제에 쓰인다고 흔히 이야기합니다.

코스 3~4부터는 영상을 배속으로 보기만 해서는 남는 것이 없습니다. 지금부터는 무료 도구인 **Google Sheets**와 **BigQuery Sandbox**를 직접 열어 손을 움직이며 익혀야 합니다.

---

## 1. Google Sheets 핵심 함수 및 실무 기능 압축

실무에서 스프레드시트의 모든 함수를 외울 필요는 없습니다. 아래 8가지 함수와 기능만 손에 익혀도 입문 단계의 집계와 정제 작업 대부분을 처리할 수 있습니다.

| 함수 / 기능 | 핵심 역할 | Google Sheets 실무 예시 | 주요 활용 상황 |
| :--- | :--- | :--- | :--- |
| **`XLOOKUP`** | 기준값으로 다른 표의 값 가져오기 | `=XLOOKUP(A2, 상품표!A:A, 상품표!B:B, "미등록")` | 상품 코드로 상품명·단가 매칭 (`VLOOKUP`보다 유연함) |
| **`VLOOKUP`** | 왼쪽 첫 열 기준으로 값 찾기 | `=VLOOKUP(A2, 상품표!A:C, 2, FALSE)` | 기존 엑셀 파일이나 구형 시트 호환 작업 |
| **`IF`** | 조건에 따라 다른 값 반환 | `=IF(C2>=100000, "VIP", "일반")` | 매출 구간 분류, 목표 달성 여부(`달성`/`미달`) 표시 |
| **`COUNTIF`** | 특정 조건을 만족하는 셀 개수 세기 | `=COUNTIF(D2:D500, "환불")` | 환불 건수, 결측치(`""`) 개수, 상태별 빈도 파악 |
| **`SUMIF`** | 특정 조건을 만족하는 값만 합산 | `=SUMIF(B2:B500, "모바일", C2:C500)` | 채널별·카테고리별 매출 합계 계산 |
| **`TRIM` / `CLEAN`** | 앞뒤 공백·보이지 않는 제어문자 제거 | `=TRIM(A2)` | `" 서울"`과 `"서울"`이 다르게 집계되는 오류 해결 |
| **피벗 테이블** | 드래그만으로 다차원 요약표 생성 | 메뉴: `삽입 > 피벗 테이블` (2026년 기준, UI 변동 가능) | 월별·지역별 매출 교차 분석, 빠른 EDA |
| **조건부 서식** | 값의 조건에 따라 셀 색상 자동 강조 | 메뉴: `서식 > 조건부 서식` (`셀이 비어 있음` 등) | 결측치, 음수 매출, 이상치(Outlier) 육안 탐지 |

* **실전 팁:** Google Sheets는 행 수가 수십만 건을 넘어가면 급격히 느려집니다. 데이터 크기가 커지거나 여러 표를 반복 결합해야 한다면 바로 SQL(BigQuery Sandbox)로 넘어가는 편이 효율적입니다.

---

## 2. SQL 입문 핵심 문법 정리

SQL은 데이터베이스에서 원하는 데이터만 꺼내 집계하는 언어입니다. 아래 7가지 핵심 키워드의 역할을 먼저 구분하세요.

| 키워드 | 역할 | 실무 주의사항 |
| :--- | :--- | :--- |
| **`SELECT` / `FROM`** | 조회할 컬럼과 대상 테이블 지정 | 테스트 시 `SELECT *`보다 필요한 컬럼만 명시하는 습관이 좋음 |
| **`WHERE`** | 집계 **전** 개별 행(Row) 필터링 | `NULL` 비교는 `= NULL`이 아니라 `IS NULL` 사용 |
| **`GROUP BY`** | 특정 컬럼 기준으로 행 묶기 | `SELECT`에 쓴 비집계 컬럼은 반드시 `GROUP BY`에 포함 |
| **`HAVING`** | `GROUP BY` 집계 **후** 그룹 필터링 | `WHERE`에서는 `SUM()`, `COUNT()` 조건을 쓸 수 없음 |
| **`INNER JOIN`** | 두 테이블 모두에 일치하는 행만 결합 | 일치하지 않는 고객·주문 행은 결과에서 제외됨 |
| **`LEFT JOIN`** | 왼쪽 테이블은 모두 유지하고 오른쪽을 결합 | 주문 이력이 없는 고객처럼 누락 대상을 찾을 때 필수 |
| **서브쿼리 (Subquery)** | 쿼리 안에 중첩해 쓰는 보조 쿼리 | 전체 평균 이상 매출처럼 동적 기준값을 비교할 때 유용 |

---

## 3. BigQuery Sandbox 바로 실행 SQL 템플릿 5개

**BigQuery Sandbox**는 신용카드 등록 없이 Google 계정만으로 사용할 수 있는 무료 티어 환경입니다. (2026년 기준, 무료 저장·쿼리 한도 및 메뉴 명칭은 변동 가능)

아래 5개 쿼리는 별도 CSV 업로드 없이 **BigQuery 콘솔 쿼리 편집기에 그대로 복사해 `실행(Run)`만 누르면 동작**하도록 `WITH` 임시 테이블로 구성했습니다. 실제 데이터를 분석할 때는 `WITH ...` 구간만 본인 테이블명으로 바꿔 쓰세요.

### 템플릿 1. 기본 조회·필터링·정렬 (`SELECT`, `WHERE`, `ORDER BY`)
특정 조건(완료 상태, 일정 금액 이상)에 해당하는 주문만 금액 내림차순으로 확인합니다.

```sql
WITH orders AS (
  SELECT 101 AS order_id, '모바일' AS channel, 45000 AS amount, '완료' AS status UNION ALL
  SELECT 102, '웹', 120000, '완료' UNION ALL
  SELECT 103, '모바일', 30000, '취소' UNION ALL
  SELECT 104, '모바일', 89000, '완료'
)
SELECT
  order_id,
  channel,
  amount
FROM orders
WHERE status = '완료'
  AND amount >= 40000
ORDER BY amount DESC
LIMIT 10;
```

### 템플릿 2. 채널별 매출 집계와 조건 필터링 (`GROUP BY`, `HAVING`)
채널별 주문 수, 총매출, 평균 주문 금액을 계산한 뒤 주문 2건 이상인 채널만 남깁니다.

```sql
WITH orders AS (
  SELECT 101 AS order_id, '모바일' AS channel, 45000 AS amount UNION ALL
  SELECT 102, '모바일', 89000 UNION ALL
  SELECT 103, '웹', 120000 UNION ALL
  SELECT 104, '웹', 60000 UNION ALL
  SELECT 105, '오프라인', 35000
)
SELECT
  channel,
  COUNT(order_id) AS order_count,
  SUM(amount) AS total_sales,
  ROUND(AVG(amount), 0) AS avg_amount
FROM orders
GROUP BY channel
HAVING COUNT(order_id) >= 2
ORDER BY total_sales DESC;
```

### 템플릿 3. 테이블 결합으로 미구매 고객 찾기 (`LEFT JOIN`)
`INNER JOIN`을 쓰면 주문이 있는 고객만 남지만, `LEFT JOIN`을 쓰면 **주문 기록이 없는 고객**까지 확인할 수 있습니다.

```sql
WITH customers AS (
  SELECT 1 AS customer_id, '김민수' AS name UNION ALL
  SELECT 2, '이서연' UNION ALL
  SELECT 3, '박지훈'
),
orders AS (
  SELECT 101 AS order_id, 1 AS customer_id, 50000 AS amount UNION ALL
  SELECT 102, 2, 80000
)
SELECT
  c.customer_id,
  c.name,
  o.order_id,
  COALESCE(o.amount, 0) AS amount
FROM customers AS c
LEFT JOIN orders AS o
  ON c.customer_id = o.customer_id
ORDER BY c.customer_id;
```

### 템플릿 4. 공백·대소문자·결측치 정제 및 중복 점검 (Data Cleaning)
문자열 공백과 대소문자를 통일하고, 결측치를 기본값으로 채운 뒤 중복 여부를 점검하는 기본 패턴입니다.

```sql
WITH raw_users AS (
  SELECT ' u01 ' AS user_id, 'seoul' AS city, CAST(NULL AS INT64) AS age UNION ALL
  SELECT 'U01', ' Seoul ', 29 UNION ALL
  SELECT 'u02', 'BUSAN', 34
),
cleaned AS (
  SELECT
    UPPER(TRIM(user_id)) AS clean_user_id,
    UPPER(TRIM(city)) AS clean_city,
    COALESCE(age, -1) AS clean_age
  FROM raw_users
)
SELECT
  clean_user_id,
  COUNT(*) AS duplicate_count
FROM cleaned
GROUP BY clean_user_id
HAVING COUNT(*) > 1;
```

### 템플릿 5. 서브쿼리로 전체 평균 이상 주문 추출 (`Subquery`)
전체 주문의 평균 금액을 먼저 계산하고, 그 평균보다 높은 고액 주문만 뽑아냅니다.

```sql
WITH orders AS (
  SELECT 101 AS order_id, 25000 AS amount UNION ALL
  SELECT 102, 40000 UNION ALL
  SELECT 103, 95000 UNION ALL
  SELECT 104, 130000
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

---

## 4. 데이터 정합성 점검(Data Cleaning) 루틴과 체크리스트

분석 결과가 틀어지는 원인 대부분은 정제 누락에서 나옵니다. 아래 4가지 오류 유형을 순서대로 점검하세요.

| 오류 유형 | 대표적인 증상 | 기본 처리 원칙 |
| :--- | :--- | :--- |
| **결측치 (Missing / NULL)** | 빈 셀, `NULL`, `N/A` 혼재 | 무작정 삭제하지 말고 발생 원인을 먼저 확인 (대체값 입력 vs 분석 제외 결정 후 기록) |
| **중복값 (Duplicate)** | 동일 주문 ID나 사용자 행이 2번 이상 기록 | 고유 키(`order_id` 등) 기준으로 중복 건수 확인 후 제거 |
| **데이터 타입 불일치** | 숫자가 텍스트(`"50,000"`)로 저장, 날짜 형식 혼용 | 숫자는 `INT64`/`FLOAT64`, 날짜는 국제 표준(`YYYY-MM-DD`)으로 통일 |
| **이상치 (Outlier)** | 나이 `999`, 결제 금액 `-50000` 등 비정상 값 | 단순 입력 오류인지 실제 특수 사례(환불·대량 구매)인지 확인 후 분리 처리 |

### [체크리스트] 데이터 클렌징 & 원본 보존 습관

원본 데이터(Raw Data)를 직접 수정했다가 실수하면 처음으로 되돌릴 수 없습니다. 작업 전후로 아래 항목을 반드시 확인하세요.

- [ ] **원본 파일 절대 보존:** 원본 파일은 읽기 전용으로 보관하고, 사본(`sales_raw.csv` → `sales_clean_v1.csv`)에서만 작업한다.
- [ ] **변경 이력(Changelog) 기록:** 어떤 행을 몇 건 삭제했고, 결측치를 어떤 기준으로 대체했는지 간단한 텍스트나 시트 탭에 남긴다.
- [ ] **행 수(Row Count) 전후 대조:** 정제 전후의 전체 행 수와 합계 금액을 비교해 의도치 않은 데이터 손실이 없는지 검증한다.
- [ ] **문자열·날짜 통일:** 앞뒤 공백(`TRIM`), 대소문자, 날짜 형식(`YYYY-MM-DD`)을 한 가지 기준으로 맞췄다.
- [ ] **개인식별정보(PII) 점검:** 이름, 이메일, 전화번호, 주민등록번호 등 민감 정보는 분석에 필요하지 않으면 제거하거나 익명화했다.

---

## 5. 윤리와 편향(Bias): ROCCC 데이터 신뢰도 검증

아무리 정제를 깔끔하게 해도, **애초에 믿을 수 없는 데이터**로 분석하면 잘못된 결론만 빠르게 도출됩니다. 데이터를 수집할 때는 **ROCCC 기준**으로 출처와 품질을 먼저 거르세요.

| 기준 | 의미 | 실무 점검 질문 | 부적합한 데이터 예시 |
| :--- | :--- | :--- | :--- |
| **R (Reliable)** | 신뢰성 | 편향 없이 일관된 방식으로 수집되었는가? | 특정 시간대·특정 기기 사용자만 뽑힌 설문 |
| **O (Original)** | 원본성 | 2차 가공본이 아니라 최초 수집 출처가 확인되는가? | 출처 없이 블로그에 떠도는 요약 표 |
| **C (Comprehensive)** | 포괄성 | 질문에 답하는 데 필요한 핵심 변수가 빠짐없이 들어있는가? | 환불·취소 기록이 통째로 빠진 매출 로그 |
| **C (Current)** | 최신성 | 현재 의사결정에 쓸 만큼 최신 데이터인가? | 5년 전 소비자 조사 결과로 올해 전략 수립 |
| **C (Cited)** | 출처 명시 | 수집 기관, 시점, 수집 방법이 투명하게 기록되어 있는가? | 누가 언제 집계했는지 알 수 없는 파일 |

* **편향(Bias) 경계:** 이미 머릿속에 정해둔 결론을 뒷받침하는 행만 골라 보는 **확증 편향(Confirmation Bias)**과, 전체 고객이 아닌 일부 응답자만 대표로 착각하는 **표본 편향(Sampling Bias)**을 늘 점검해야 합니다.

데이터 수집과 클렌징 루틴을 익혔다면, 이제 정제된 숫자에서 인사이트를 꺼내 눈으로 보여줄 차례입니다. 다음 장 `04. 코스 5~6: 분석과 시각화 스토리텔링 (Tableau)`에서는 Tableau Public(무료)으로 5초 안에 이해되는 대시보드를 만드는 원칙을 다룹니다.
