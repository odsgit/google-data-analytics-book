# 10. 코스 9: Capstone & GitHub 포트폴리오 배포

냉정하게 말해 Coursera 수료증 PDF 한 장만 이력서에 첨부해서는 서류 경쟁력을 만들기 어렵습니다. 채용 담당자가 보고 싶은 것은 "강의를 끝냈는가"가 아니라 **"직접 데이터를 정제하고 결론을 웹에 공개할 수 있는가"**입니다.

코스 9(*Google Data Analytics Capstone*)의 진짜 목표는 수료 버튼 클릭이 아닙니다. 캡스톤 과제를 **누구나 클릭 한 번으로 열어 볼 수 있는 GitHub 저장소·Tableau Public·GitHub Pages 포트폴리오**로 완성해 배포하는 것입니다. (2026년 기준, 코스 9 케이스 스터디 구성과 플랫폼 UI 명칭은 변동 가능)

---

## 1. 공식 케이스 스터디(Cyclistic 등) 차별화 전략

공식 캡스톤은 보통 가상 기업 케이스 스터디(**Cyclistic 공유 자전거**, **Bellabeat 스마트 기기** 등)와 자유 주제 공개 데이터 분석 중 하나를 선택합니다.

Cyclistic은 전 세계 수만 명의 수강생이 같은 데이터로 분석하는 주제입니다. "비회원이 주말에 오래 탄다 → 주말 할인권을 주자" 수준의 결론만 내면 지원자 무리에서 전혀 눈에 띄지 않습니다. 아래 5가지 축 중 최소 2가지를 추가해 차별화하세요.

| 차별화 전략 | 흔한 제출물 (차별화 실패) | 차별화된 실전 접근 |
| :--- | :--- | :--- |
| **1. 질문 재정의** | "회원과 비회원은 어떻게 다른가?" | "연간 회원권 전환 가능성이 가장 높은 **고빈도 비회원 구간과 거점**은 어디인가?"로 좁힘 |
| **2. 외부 데이터 결합** | 제공된 주행 로그 CSV 1종만 분석 | 같은 기간 **기온·강수량(날씨) 또는 공휴일 데이터**를 결합해 기상 조건별 수요 탄력성 비교 |
| **3. 정제 근거 투명화** | "이상치를 제거했다"고 한 줄 서술 | `0초 이하`·`24시간 초과` 주행 건수와 비율, 정류장 결측 처리 기준을 SQL·노트북에 수치로 공개 |
| **4. 실무 액션 구체화** | "SNS 마케팅을 강화하자"는 추상적 제언 | **상위 10개 정류장 QR 배너 배치 + 월 N회 이상 탑승자 앱 푸시**처럼 대상·위치·시점을 특정 |
| **5. 국내 데이터 확장** | 공식 케이스 스터디 1건으로 종료 | Cyclistic 완주 후 공공데이터포털(따릉이·상권·교통)로 두 번째 프로젝트를 추가 제작 |

---

## 2. 코스 9 핵심 용어 표

| 영어 용어 | 한국어 뜻 | 실무 핵심 개념 |
| :--- | :--- | :--- |
| **Repository** | 원격 저장소 | 프로젝트 코드, 쿼리, 리포트, 이미지를 버전 관리하며 웹에 공개하는 GitHub 공간 |
| **README.md** | 저장소 대문 문서 | 저장소 접속 시 가장 먼저 표시되는 요약 리포트 (채용 담당자의 30초 1차 심사 대상) |
| **GitHub Pages** | 무료 정적 웹 호스팅 | GitHub 저장소의 마크다운·HTML 문서를 별도 서버 비용 없이 웹 페이지 주소로 발행하는 기능 |
| **`.gitignore`** | Git 제외 설정 파일 | 대용량 원본 CSV, API 키, 임시 캐시 파일이 원격 저장소에 올라가지 않도록 차단하는 규칙 파일 |
| **Executive Summary** | 경영진 핵심 요약 | 문제, 핵심 수치 결론, 실행 제안을 상단 3~5줄 안에 압축해 보여주는 두괄식 요약 |
| **Actionable Insight** | 실행 가능한 인사이트 | 단순 사실 나열("주말이 많다")을 넘어 다음 행동과 기대 효과까지 연결된 분석 결론 |
| **Portfolio Hub** | 포트폴리오 허브 | 여러 GitHub 프로젝트와 Tableau Public 링크를 한곳에 모아 보여주는 대표 페이지(Notion·GitHub Pages) |
| **Commit Message** | 커밋 메시지 | 변경 작업의 목적을 한 줄로 남기는 이력 기록 (`docs:`, `feat:` 등 일관된 접두어 권장) |

---

## 3. GitHub 포트폴리오 저장소 권장 폴더 구조

루트 폴더에 수십 개의 CSV, 스크린샷, 임시 노트북이 뒤섞여 있으면 검토자는 코드를 열어보기도 전에 창을 닫습니다. 아래 트리 구조대로 역할별 폴더를 분리하세요.

```text
cyclistic-bike-share-analysis/
├── README.md                  # 30초 요약 리포트 (대시보드 링크·미리보기·결론·액션 플랜)
├── .gitignore                 # 대용량 원본 CSV 및 임시 파일 업로드 차단 규칙
├── data/
│   └── DATA_SOURCE.md         # 원본 데이터 출처, 수집 기간, 컬럼 정의 (원본 CSV 미포함)
├── sql/
│   ├── 01_data_cleaning.sql   # BigQuery Sandbox 이상치·결측 정제 쿼리
│   └── 02_segment_analysis.sql# 요일·시간대·거점 교차 집계 쿼리
├── notebooks/
│   └── cyclistic_eda.ipynb    # Google Colab Python(Pandas) 탐색·검산 노트북
├── images/
│   ├── dashboard_preview.png  # Tableau Public 대시보드 대표 캡처 이미지
│   └── key_insight_chart.png  # 핵심 결론 차트 1~2장
└── docs/
    └── presentation.pdf       # So What? 5장 두괄식 발표 슬라이드 PDF (선택)
```

---

## 4. 실습 코드 및 복사형 템플릿 4종

### 템플릿 1. 채용 담당자 30초 컷 `README.md` 작성 템플릿
채용 담당자는 코드보다 `README.md` 최상단을 먼저 읽습니다. 아래 템플릿을 복사해 `< >` 안의 내용만 본인 분석 수치로 채우세요.

````markdown
# <프로젝트 제목: 예) Cyclistic 비회원의 연간 회원 전환 전략 분석>

> **한 줄 요약:** 최근 12개월 주행 로그 <N>만 건을 분석해 비회원의 주말·관광 거점 집중 패턴을 도출하고, 정류장 타깃 마케팅 등 3가지 전환 실행안을 제안했습니다.

- **인터랙티브 대시보드:** [Tableau Public에서 보기](<Tableau Public 공유 링크>)
- **웹 리포트 (GitHub Pages):** [문서 형태로 보기](https://<본인아이디>.github.io/<저장소명>/)
- **분석 코드:** [BigQuery SQL](./sql/) | [Google Colab 노트북](./notebooks/cyclistic_eda.ipynb)

[![대시보드 미리보기](./images/dashboard_preview.png)](<Tableau Public 공유 링크>)

---

## 1. 비즈니스 문제 정의 (Ask)
- **배경:** 단건 이용자(비회원) 대비 연간 회원의 장기 수익성이 높으나, 비회원의 회원 전환율이 정체된 상태
- **SMART 질문:** 최근 12개월 주행 데이터에서 비회원과 연간 회원의 이용 패턴(요일·시간대·주행 시간·거점)은 어떻게 다르며, 전환 가능성이 가장 높은 비회원 타깃 구간은 어디인가?

## 2. 데이터 출처 및 정제 과정 (Prepare & Process)
- **데이터 출처:** <공개 데이터 출처명 및 수집 기간> (상세: [DATA_SOURCE.md](./data/DATA_SOURCE.md))
- **정제 요약:** 원본 `<A>`건 → 정제 후 `<B>`건 (제외율 `<C>%`)
  - 주행 시간 `0초 이하` 및 `24시간 초과` 이상치 `<D>`건 제거
  - 결측 정류장명 처리 기준 및 날짜 형식(`YYYY-MM-DD`) 통일

## 3. 핵심 분석 인사이트 (Analyze & Share)
1. **주행 시간 격차:** 비회원 평균 주행 시간이 연간 회원 대비 `<X>`배 길며 여가 목적 비중이 높음
2. **시간대 분리:** 연간 회원은 평일 출퇴근 시간(07~09시, 17~19시), 비회원은 주말 오후(12~17시)에 집중
3. **핵심 거점 편중:** 비회원 출발 건수의 상위 `<Y>%`가 공원·해변 인접 상위 10개 정류장에 집중됨

## 4. 비즈니스 실행 제안 (Act / So What?)
1. **계절·주말 전용 패스 도입:** 연간 구독 부담이 큰 비회원을 위한 성수기(5~9월) 체험 패스 신설
2. **상위 10개 거점 QR 배너 배치:** 비회원 집중 정류장 10곳에 연간권 절감액 안내 QR 오프라인 배치
3. **행동 기반 앱 푸시:** 월 `<N>`회 이상 이용한 비회원에게 예상 절감액과 즉시 전환 버튼 발송

## 5. 한계 및 후속 지표
- 개인정보 비식별화로 동일 비회원의 반복 이용(코호트) 추적이 불가능함
- 캠페인 집행 후 정류장별 QR 스캔 수와 30일 내 유료 전환율을 핵심 추적 지표로 제안

## 6. 사용 도구 (무료 티어)
- **SQL:** BigQuery Sandbox | **Python:** Google Colab (Pandas)
- **시각화:** Tableau Public | **배포:** GitHub, GitHub Pages
````

### 템플릿 2. `.gitignore` 및 `data/DATA_SOURCE.md` 설정 예시
대용량 원본 CSV가 GitHub에 올라가지 않도록 `.gitignore`에 차단 규칙을 먼저 넣습니다.

```text
# .gitignore 예시
data/*.csv
data/*.zip
.DS_Store
.ipynb_checkpoints/
```

### 템플릿 3. Cyclistic 차별화용 BigQuery Sandbox 정제·교차 집계 SQL
주행 시간 이상치를 제거한 뒤 회원 유형 × 요일 × 시간대별로 교차 집계하는 기본 캡스톤 SQL 패턴입니다. (BigQuery Sandbox에 그대로 복사해 실행 가능)

```sql
WITH trips AS (
  SELECT 't1' AS ride_id, 'casual' AS member_type, TIMESTAMP '2026-05-02 14:00:00' AS started_at, TIMESTAMP '2026-05-02 14:35:00' AS ended_at UNION ALL
  SELECT 't2', 'casual', TIMESTAMP '2026-05-02 15:10:00', TIMESTAMP '2026-05-02 15:05:00' UNION ALL -- 오류(음수)
  SELECT 't3', 'member', TIMESTAMP '2026-05-04 08:15:00', TIMESTAMP '2026-05-04 08:27:00' UNION ALL
  SELECT 't4', 'member', TIMESTAMP '2026-05-04 18:10:00', TIMESTAMP '2026-05-04 18:24:00' UNION ALL
  SELECT 't5', 'casual', TIMESTAMP '2026-05-03 13:20:00', TIMESTAMP '2026-05-03 14:05:00'
),
cleaned AS (
  SELECT
    ride_id,
    member_type,
    TIMESTAMP_DIFF(ended_at, started_at, MINUTE) AS ride_minutes,
    FORMAT_TIMESTAMP('%A', started_at) AS day_of_week,
    EXTRACT(HOUR FROM started_at) AS start_hour
  FROM trips
  WHERE TIMESTAMP_DIFF(ended_at, started_at, MINUTE) BETWEEN 1 AND 1440
)
SELECT
  member_type,
  day_of_week,
  COUNT(*) AS ride_count,
  ROUND(AVG(ride_minutes), 1) AS avg_minutes
FROM cleaned
GROUP BY member_type, day_of_week
ORDER BY member_type, ride_count DESC;
```

### 템플릿 4. GitHub 최초 업로드 및 배포 명령어
로컬 폴더 정리가 끝났다면 터미널에서 아래 순서로 원격 저장소에 올립니다.

```bash
git init
git add .
git commit -m "docs: add capstone analysis report and scripts"
git branch -M main
git remote add origin https://github.com/<본인아이디>/<저장소명>.git
git push -u origin main
```

---

## 5. Tableau Public · GitHub Pages 무료 배포 연결 절차

모든 배포는 유료 서버 없이 무료 기능만으로 끝냅니다. (2026년 기준, 플랫폼 설정 메뉴 명칭과 무료 정책은 변동 가능)

### ① Tableau Public 이미지 링크 연결
1. 7장에서 발행한 **Tableau Public** 대시보드 화면을 깔끔하게 캡처해 `images/dashboard_preview.png`로 저장합니다.
2. `README.md` 상단에 `[![대시보드 미리보기](./images/dashboard_preview.png)](공유 링크)` 형식으로 배치해, 캡처 이미지를 클릭하면 곧바로 인터랙티브 대시보드로 이동하게 만듭니다.

### ② GitHub Pages 무료 웹 페이지 활성화 5단계
1. GitHub 저장소 상단에서 **`Settings`** 탭을 클릭합니다.
2. 좌측 사이드바의 **`Pages`** 메뉴로 들어갑니다.
3. `Source`를 **`Deploy from a branch`**로 선택합니다.
4. Branch를 **`main`**, 폴더를 **`/ (root)`**로 지정하고 **`Save`**를 누릅니다.
5. 1~3분 뒤 상단에 생성된 `https://<본인아이디>.github.io/<저장소명>/` 주소를 시크릿 브라우저 창에서 열어 이미지와 링크가 모두 정상 표시되는지 확인합니다.

### ③ 이력서 및 Notion 포트폴리오 허브 연동
* 이력서 프로젝트 항목에는 수료증 링크만 적지 말고 **① 한 줄 핵심 성과, ② GitHub Pages(또는 저장소) 링크, ③ Tableau Public 대시보드 링크**를 함께 기재하세요.
* 프로젝트가 2개 이상 모이면 무료 **Notion** 페이지에 프로젝트 카드 목록을 만들어 한눈에 볼 수 있는 포트폴리오 허브로 연결하면 관리가 수월합니다.

---

## 6. 초보자 시행착오 (Pitfalls) 3가지

### ① 남들과 똑같은 교과서 결론만 복붙하는 실수
* **문제:** Cyclistic 과제에서 "주말 비회원이 길게 탄다 → 주말 할인 이벤트를 하자"처럼 검색 첫 페이지에 나오는 결론을 그대로 쓰면 면접관이 본인의 고민 흔적을 찾지 못합니다.
* **해결책:** 1절의 차별화 전략 중 최소 2가지(상위 거점 특정, 날씨·공휴일 결합, 손익분기 가설)를 직접 추가해 내 분석만의 근거를 만드세요.

### ② 수백 MB짜리 원본 CSV를 그대로 커밋해 푸시에 실패하는 실수
* **문제:** GitHub 단일 파일 용량 제한을 넘는 원본 CSV를 `git add .`로 올리면 `git push`가 거부되고 초보자가 Git 히스토리 복구에서 크게 막힙니다.
* **해결책:** 커밋 전 반드시 `.gitignore`에 `data/*.csv`를 추가하고, 원본 데이터는 `data/DATA_SOURCE.md`에 출처 링크만 남기세요.

### ③ `README.md`를 비워 두고 코드 파일만 올리는 실수
* **문제:** `.ipynb`와 `.sql` 파일만 저장소에 던져두면 비개발 직군 인사 담당자나 현업 팀장은 무엇을 분석한 프로젝트인지 5초 만에 파악하지 못하고 이탈합니다.
* **해결책:** 저장소의 핵심은 코드가 아니라 **`README.md` 상단 30초 요약과 대표 대시보드 캡처**입니다.

---

## 7. 코스 9 최종 제출 및 공개 전 점검 체크리스트

수료와 포트폴리오 공개를 완료하기 전 아래 6가지를 최종 확인하세요.

- [ ] 공식 케이스 스터디에 나만의 차별화 포인트(세그먼트 분해·외부 데이터·구체적 액션)를 최소 1가지 이상 반영했다.
- [ ] 저장소가 `README.md`, `.gitignore`, `data/`, `sql/`, `notebooks/`, `images/` 구조로 정리되어 있다.
- [ ] 대용량 원본 CSV와 개인식별정보(PII)가 저장소에 포함되지 않았음을 확인했다.
- [ ] `README.md` 최상단에 한 줄 요약, 대표 대시보드 캡처 이미지, Tableau Public 및 GitHub Pages 링크가 배치되어 있다.
- [ ] 브라우저 시크릿 창에서 GitHub 저장소, GitHub Pages, Tableau Public 링크를 직접 눌러 깨진 이미지나 404 오류가 없음을 검증했다.
- [ ] 이력서 또는 LinkedIn·Notion 포트폴리오에 수료증과 함께 프로젝트 링크를 연결했다.

축하합니다. 이제 수료증과 함께 세상에 공개된 첫 번째 데이터 분석 포트폴리오를 갖추었습니다. 마지막 장 `11. 수료 이후: 냉정한 현실 점검과 다음 단계 로드맵`에서는 이 수료증만으로 취업이 어려운 이유를 직시하고, 본인의 목표(취업·이직·현업 적용)에 맞는 3~6개월 다음 액션 플랜을 정리합니다.
