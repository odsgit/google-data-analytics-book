# 08. 코스 7: Data Analysis with Python — Google Colab과 Pandas 실전

2026년 개편판의 가장 큰 전환점은 프로그래밍 코스가 R 언어에서 **Python**으로 바뀌었다는 사실입니다. (2026년 기준, 코스 세부 강의 순서와 실습 환경 구성은 변동 가능)

Google Sheets와 SQL만으로도 많은 문제를 풀 수 있지만, 파일이 수십 개로 쪼개져 있거나 반복 전처리를 자동화해야 할 때는 Python이 압도적으로 빠릅니다. 이 장에서는 로컬 설치 스트레스 없이 무료 **Google Colab**에서 **Pandas** 핵심 패턴으로 데이터를 다루는 실전 코드를 익힙니다.

---

## 1. 왜 구버전(R) 대신 Python인가 (실무 확장성 비교)

시중 블로그의 상당수는 아직 구버전(RStudio) 기준으로 정리되어 있습니다. 지금 처음 언어를 배운다면 아래 실무 확장성 차이를 냉정하게 비교해 보세요.

| 비교 항목 | 구버전 (R 언어) | 최신 개편판 (Python) |
| :--- | :--- | :--- |
| **주요 채용 시장** | 통계학, 학계, 바이오·사회과학 연구직 중심 | IT, 이커머스, 금융, 마케팅, 스타트업 등 산업 전반 |
| **실무 확장 범위** | 통계 검정과 탐색적 시각화에 특화 | 데이터 수집(크롤링), 업무 자동화, 웹·AI API 연동까지 확장 |
| **AI 코드 보조 품질** | 기본 수준 코드 생성 지원 | 압도적인 공개 예제와 라이브러리 생태계로 AI 코드 생성 정확도 우수 |
| **비전공자 투자 효율** | 직무 확장 시 Python을 다시 배워야 하는 경우 빈번 | 입문 분석부터 자동화·머신러닝까지 한 언어로 이어짐 |

* **실무 기준:** 통계 연구직을 목표로 하는 경우가 아니라면, 첫 분석 언어로 **Python**을 선택하는 편이 시간 대비 활용 범위가 훨씬 넓습니다.

---

## 2. 코스 7 핵심 용어 표

| 영어 용어 | 한국어 뜻 | 실무 핵심 개념 |
| :--- | :--- | :--- |
| **DataFrame** | 데이터프레임 | Pandas에서 행과 열로 구성된 2차원 표 객체 (스프레드시트 시트 1장과 동일 개념) |
| **Series** | 시리즈 | DataFrame에서 열(컬럼) 하나만 떼어낸 1차원 데이터 배열 |
| **Index** | 인덱스 | 각 행을 식별하는 행 번호 또는 고유 라벨 (파이썬은 `0`번부터 시작) |
| **NaN** | 결측값 (Not a Number) | Pandas에서 비어 있거나 계산 불가능한 값을 표시하는 표준 기호 |
| **Method Chaining** | 메서드 체이닝 | `.dropna().drop_duplicates().sort_values()`처럼 연산을 점(`.`)으로 이어 쓰는 패턴 |
| **Vectorization** | 벡터화 연산 | `for` 반복문 대신 컬럼 전체에 한 번에 연산을 적용해 속도를 높이는 방식 |
| **Runtime / Session** | 런타임 / 세션 | Google Colab이 무료로 할당하는 임시 가상 머신 (일정 시간 미사용 시 초기화) |
| **Encoding** | 문자 인코딩 | 한글 텍스트를 저장하는 규칙 (`UTF-8`, 국내 엑셀 CSV의 `CP949` / `EUC-KR`) |

---

## 3. Google Colab(무료) 세팅 및 CSV 실행 5단계

입문자가 Python을 시작할 때 가장 많이 막히는 구간은 문법이 아니라 로컬 설치와 경로 충돌입니다. **Google Colab**을 쓰면 Google 계정만으로 브라우저에서 무료로 즉시 실행할 수 있습니다. (2026년 기준, 무료 런타임 사용량 제한 및 UI 명칭은 변동 가능)

1. **노트북 생성:** Google 계정으로 Google Colab에 접속해 상단 메뉴에서 **`파일 > 새 노트`**를 만듭니다.
2. **첫 셀 실행:** 코드 셀에 `import pandas as pd`를 입력하고 **`Shift + Enter`**를 눌러 정상 실행되는지 확인합니다.
3. **CSV 파일 업로드 (2가지 방식 중 선택):**
   - **간편 업로드:** 좌측 폴더 아이콘(파일 탭)에 로컬 CSV 파일을 끌어다 놓습니다. 빠르지만 런타임이 끊기면 파일이 사라집니다.
   - **Google Drive 연동 (권장):** 반복 실습이나 캡스톤 파일은 Google Drive에 올려두고 마운트하면 세션이 초기화되어도 다시 올리지 않아도 됩니다.
4. **Google Drive 마운트 실행:** 아래 코드를 실행해 권한을 승인하면 `/content/drive/MyDrive/` 경로로 내 드라이브 CSV를 읽을 수 있습니다.

```python
from google.colab import drive
drive.mount('/content/drive')

# 드라이브에 올린 CSV 읽기 예시
# df = pd.read_csv('/content/drive/MyDrive/data/orders.csv')
```

5. **작업 파일 백업:** 실습이 끝난 노트북(`.ipynb`)은 **`파일 > GitHub에 사본 저장`** 또는 로컬 `.ipynb` 다운로드로 보관해 10장 포트폴리오에 연결합니다.

---

## 4. Pandas 필수 패턴 6가지 (Colab 순차 실행 코드)

아래 6개 코드 블록은 별도 CSV 파일이 없어도 **Google Colab 새 노트에 순서대로 붙여넣고 `Shift + Enter`만 누르면 바로 실행**되도록 구성했습니다.

### 패턴 1. 데이터 불러오기 및 기본 상태 확인 (`read_csv`, `head`, `info`, `describe`)
데이터를 열자마자 상위 5행, 크기, 컬럼 타입, 결측치 수, 기초 통계를 한 번에 확인하는 EDA 기본 루틴입니다.

```python
import pandas as pd

# 실제 CSV 파일을 읽을 때는 아래 한 줄을 사용하세요.
# orders = pd.read_csv('orders.csv', encoding='utf-8-sig')

orders = pd.DataFrame({
    'order_id': [101, 102, 102, 103, 104, 105, 106],
    'customer_id': [1, 2, 2, 3, 1, 4, 2],
    'order_date': ['2026-03-01', '2026-03-02', '2026-03-02', '2026-03-05', '2026-04-01', '2026-04-03', '2026-04-10'],
    'channel': [' Mobile ', 'Web', 'Web', 'Mobile', 'Web', 'Mobile', 'Mobile'],
    'amount': [45000, 120000, 120000, None, 89000, 30000, 75000],
    'status': ['completed', 'completed', 'completed', 'completed', 'completed', 'canceled', 'completed']
})

print(orders.head())
print("\n크기(행, 열):", orders.shape)
print("\n결측치 개수:\n", orders.isna().sum())
print("\n기초 통계:\n", orders.describe())
orders.info()
```

### 패턴 2. 결측치·중복·공백 정제 (`dropna`, `drop_duplicates`, `str.strip`)
필터링이나 삭제 후에는 반드시 `.copy()`를 붙여 원본과 분리해야 경고를 피할 수 있습니다.

```python
# 금액 결측치 제거 후 사본 생성 (대체 시 fillna 사용 가능)
df = orders.dropna(subset=['amount']).copy()

# order_id 기준 중복 행 제거 및 채널 앞뒤 공백 제거
df = df.drop_duplicates(subset=['order_id'])
df['channel'] = df['channel'].str.strip()

print("정제 후 크기:", df.shape)
print(df[['order_id', 'channel', 'amount']])
```

### 패턴 3. 조건 필터링 및 날짜 파생 컬럼 생성 (`&`, `pd.to_datetime`)
완료된 주문 중 4만 원 이상인 건만 남기고, 문자열 날짜를 날짜형으로 바꿔 연월(`year_month`) 컬럼을 만듭니다.

```python
# Pandas에서 여러 조건을 묶을 때는 각 조건을 반드시 소괄호 ()로 감쌉니다.
completed = df[(df['status'] == 'completed') & (df['amount'] >= 40000)].copy()

completed['order_date'] = pd.to_datetime(completed['order_date'])
completed['year_month'] = completed['order_date'].dt.strftime('%Y-%m')

print(completed[['order_id', 'year_month', 'channel', 'amount']])
```

### 패턴 4. 그룹별 집계와 내림차순 정렬 (`groupby`, `agg`, `sort_values`)
SQL의 `GROUP BY`와 `ORDER BY`를 Pandas에서 가장 깔끔하게 구현하는 패턴입니다.

```python
summary = completed.groupby('channel', as_index=False).agg(
    order_count=('order_id', 'count'),
    total_sales=('amount', 'sum'),
    avg_amount=('amount', 'mean')
)

summary = summary.sort_values(by='total_sales', ascending=False)
print(summary)
```

### 패턴 5. 두 테이블 결합 (`pd.merge` — SQL `LEFT JOIN`과 동일)
고객 등급 테이블을 `customer_id` 기준으로 왼쪽 결합해 등급별 구매 현황을 확인합니다.

```python
customers = pd.DataFrame({
    'customer_id': [1, 2, 3, 4],
    'grade': ['VIP', 'Standard', 'Standard', 'New']
})

merged = pd.merge(completed, customers, on='customer_id', how='left')
print(merged[['order_id', 'customer_id', 'grade', 'amount']])
```

### 패턴 6. 간단한 막대 차트 시각화 및 PNG 저장 (`matplotlib`)
탐색 단계에서 숫자를 빠르게 눈으로 확인하고, 필요하면 포트폴리오용 PNG 이미지로 저장합니다.

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(6, 4))
plt.bar(summary['channel'], summary['total_sales'], color=['#1f77b4', '#b0b0b0'])
plt.title('Total Sales by Channel (Completed Orders)')
plt.xlabel('Channel')
plt.ylabel('Total Sales (KRW)')
plt.tight_layout()
plt.savefig('channel_sales.png', dpi=150)
plt.show()
```

---

## 5. Google Colab 자주 만나는 에러 해결 팁

Colab 실습 중 입문자가 반복적으로 부딪히는 5가지 에러와 즉시 해결법입니다.

| 에러·증상 | 발생 원인 | 즉시 해결 코드 / 방법 |
| :--- | :--- | :--- |
| **`UnicodeDecodeError`** (한글 CSV 깨짐) | 국내 공공데이터·엑셀 CSV가 `UTF-8`이 아닌 `CP949`로 저장됨 | `pd.read_csv('파일.csv', encoding='cp949')` 또는 `'utf-8-sig'` 지정 |
| **`FileNotFoundError`** (파일을 찾을 수 없음) | 파일명 오타, 경로 불일치, 또는 Colab 세션 종료로 업로드 파일 삭제 | 좌측 파일 탭에서 파일 우클릭 → **`경로 복사`** 후 그대로 붙여넣기 |
| **`SettingWithCopyWarning`** | 원본 DataFrame의 일부를 잘라낸 슬라이스에 직접 값을 덮어씀 | 필터링·슬라이싱 끝에 **`.copy()`** 추가 (`sub = df[조건].copy()`) |
| **`ValueError` (`merge` 실패)** | 두 표의 조인 키 타입이 다름 (한쪽은 `int64`, 다른 쪽은 `object`) | 결합 전 양쪽 키 타입 통일 (`df['id'] = df['id'].astype(str)`) |
| **차트 한글 깨짐 (`□□□`)** | Colab 기본 리눅스 환경에 한글 폰트가 설치되어 있지 않음 | 빠른 EDA에서는 영문 라벨 사용, 최종 발표 차트는 Tableau Public에서 제작 |

---

## 6. 초보자 시행착오 (Pitfalls) 3가지

### ① 로컬 PC에 Python·Anaconda 설치부터 하다가 시간을 다 쓰는 실수
* **문제:** 환경 변수 충돌이나 패키지 버전 오류를 해결하느라 며칠을 쓰고 정작 Pandas 코드를 한 줄도 못 치고 지치는 경우가 흔합니다.
* **해결책:** 입문 과정과 캡스톤 프로젝트는 **Google Colab 무료 환경**만으로 충분합니다. 로컬 개발 환경은 취업 준비 후반기나 현업 배포가 필요할 때 세팅해도 늦지 않습니다.

### ② Colab 세션이 끊긴 뒤 중간 셀만 다시 실행해 `NameError`를 겪는 실수
* **문제:** Colab 무료 런타임은 일정 시간 자리를 비우면 메모리가 초기화됩니다. 이때 위쪽 `import`와 데이터 로드 셀을 건너뛰고 아래 셀만 누르면 `df is not defined` 에러가 납니다.
* **해결책:** 세션이 재연결되면 상단 메뉴의 **`런타임 > 모두 실행`**(또는 `이전 셀 실행`)을 눌러 위에서부터 순서대로 다시 실행하세요.

### ③ `df.head()`만 보고 정제가 끝났다고 착각하는 실수
* **문제:** 상위 5행이 멀쩡해 보여도 5,000번째 행에 `NaN`이나 문자열 오타가 숨어 있어 집계 결과가 틀어집니다.
* **해결책:** 항상 `df.info()`, `df.isna().sum()`, `df['컬럼'].value_counts(dropna=False)` 세 가지를 습관적으로 함께 실행해 전체 행을 검증하세요.

---

## 7. 코스 7 통과 체크리스트

다음 장으로 넘어가기 전 아래 5가지를 점검하세요.

- [ ] 구버전(R) 대신 Python을 선택해야 하는 이유를 채용 시장과 실무 확장성 기준으로 설명할 수 있다.
- [ ] Google Colab 무료 환경에서 새 노트를 만들고 CSV 업로드 또는 Google Drive 마운트를 실행해 보았다.
- [ ] 4절의 Pandas 필수 패턴 6개(탐색, 정제, 필터링, `groupby`, `merge`, `matplotlib` 저장)를 Colab에서 오류 없이 실행했다.
- [ ] 한글 CSV 인코딩 오류(`cp949`), 경로 오류, `SettingWithCopyWarning`을 만났을 때 스스로 수정할 수 있다.
- [ ] 실습 노트북(`.ipynb`)을 Google Drive나 GitHub에 백업하는 습관을 들였다.

Python과 Pandas의 기본 흐름을 손에 익혔다면, 이제 이 코드의 작성 속도와 분석 완성도를 한 단계 끌어올릴 차례입니다. 다음 장 `09. 코스 8: AI Tools & Capstone 준비`에서는 무료 AI 도구를 안전하게 분석 보조로 쓰는 프롬프트 전략, 개인정보 마스킹 원칙, 그리고 캡스톤 사전 설계법을 다룹니다.
