# Policy Economist & Regional Data Scientist
**Evidence-Based Policy Research | Regional Macroeconomic & I-O Modeling | Geospatial & Python Analytics**

지자체·공공기관·국제기구를 대상으로 **데이터 기반 정책 설계, 경제적 타당성 분석, 지역 거시·산업연관모형 구축**을 수행하는 정책경제 연구자입니다. 경제학 이론과 계량·공간 분석, Python 기반 자동화 파이프라인을 결합해 실행 가능한 정책 대안을 도출합니다.

---

## Core Competencies

| 영역 | 핵심 방법론 및 수행 역량 |
| :--- | :--- |
| **지역거시 · 산업연관분석** | 지역 산업연관표(I-O) 작성 및 세분화(FLQ, RAS 수렴), 정책·공약별 생산·부가가치·고용·지방세 파급효과 추정, 지역 경기종합지수(동행·선행) 및 조기경보지표 개발 |
| **정책평가 · 계량경제** | 준실험적 인과추론(DID, PSM, RDD) 기반 정책 효과성 검증, 사업 경제적 타당성(B/C, NPV, IRR) 분석, 가구 소득분위별 후생 시뮬레이션 |
| **공간분석 · 상권진단** | QGIS 기반 공간 계량·입지 분석, 허프(Huff) 모형 및 헤도닉(Hedonic) 가격모형, 입지계수(LQ) 및 소상공인·골목상권 생태계 정밀 진단 |
| **데이터 파이프라인 · AI** | 공공 OpenAPI(공공데이터포털·통계청 MDIS 등) 자동 수집·정제, SPSS(`.sav`)·대용량 마이크로데이터 처리, LLM/AI 에이전트 기반 정책 리서치 자동화 |

---

## Featured Projects

> *대외비 및 기관 내부 데이터가 포함된 연구 과제는 공개 통계(KOSIS·공공데이터포털) 또는 합성 데이터(Synthetic Data)로 재현 가능한 파이프라인 형태로 구성했습니다.*

### 1. Regional Input-Output Table Disaggregation & Fiscal Impact Model
- **Objective:** 광역 단위 산업연관표를 기초지자체(33개 부문) 수준으로 세분화하고, 주요 정책 사업 및 공약의 경제적·지방세수 파급효과를 정량 추정
- **Methodology:** Flegg's Location Quotient (FLQ), Iterative RAS Balancing, Leontief Inverse Matrix
- **Tech Stack:** `Python` `pandas` `numpy` `scipy` `openpyxl`
- **Deliverables:** [Methodology Note](#) · [Simulation Code](#)

### 2. Regional Composite Economic Index & Early Warning System
- **Objective:** 지역 실물경제 흐름을 실시간 모니터링하기 위한 동행·선행 경기종합지수 및 소상공인 생태계 조기경보 프레임워크 구축
- **Methodology:** 계절조정 및 추세분해, 순환변동치 산출, 입지계수(LQ) 및 사업체 동태 추적
- **Tech Stack:** `Python` `statsmodels` `matplotlib` `Public OpenAPI`
- **Deliverables:** [Index Architecture](#) · [Dashboard Sample](#)

### 3. Causal Inference Framework for Local Policy Evaluation
- **Objective:** 소상공인 특례보증 및 지역 재정지원 사업의 순효과(Net Impact)를 검증하는 계량경제학 인과추론 파이프라인
- **Methodology:** Difference-in-Differences (DID), Propensity Score Matching (PSM), Regression Discontinuity Design (RDD)
- **Tech Stack:** `Python` `statsmodels` `scikit-learn` `LightGBM`
- **Deliverables:** [Evaluation Report](#) · [Jupyter Notebook](#)

### 4. Spatial & Commercial District Impact Analysis (MICE & Urban Redevelopment)
- **Objective:** 대규모 도시개발 및 MICE 복합단지 조성에 따른 배후 상권 변화와 부동산 가치 파급효과 공간 분석
- **Methodology:** Huff Gravity Model, Hedonic Pricing Model, GIS Spatial Join & Buffer Analysis
- **Tech Stack:** `QGIS` `Python` `GeoPandas` `건축물대장·상권 OpenAPI`
- **Deliverables:** [Spatial Maps (PNG/PDF)](#) · [ETL Script](#)

---

## Technical Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white)
![Excel VBA](https://img.shields.io/badge/Excel_VBA-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Statsmodels](https://img.shields.io/badge/statsmodels-3F4F75?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

- **Data & Econometrics:** `pandas`, `numpy`, `scipy`, `statsmodels`, `lightgbm`, `matplotlib`, `seaborn`
- **Geospatial & BI:** `QGIS`, `GeoPandas`, `Excel VBA` (모형 자동화 및 보고서 출력)
- **AI & Automation:** `LangChain`, `LangGraph`, `FAISS`, `FastAPI`, `Gradio`, 공공 OpenAPI 연동

---

## Advisory & Collaboration

- **Research & Consulting:** 지자체 중장기 발전계획, 신규 국비사업 기획·타당성 분석, UN SDGs 예산 매핑 및 지속가능성 진단
- **Email:** `your.email@domain.com`
- **Portfolio / Blog:** `[Quarto 또는 GitHub Pages 링크]`
- **LinkedIn / Google Scholar:** `[프로필 링크]`
