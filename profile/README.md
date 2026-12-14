# 🏭 WAFERS

> **반도체 이온밀 식각 장비 냉각 고장 조기경보** — 고장 3시간·12시간 전에 알리고 원인 부품까지 짚어 주는 예지보전 프로젝트

POSCO K-뉴딜 설비 고장을 예측하는 AI 데이터 분석 **3기** 1조 통합 프로젝트 · 2026.11.25 ~ 2026.12.15

**🔗 [운영 사이트 wafers.site](https://wafers.site)** · **[온라인 체험판 (48시간 실측 구간 재생)](https://posco-knda-da3-wafers.github.io/wafers-dashboard/login.html)** · **[발표자료](<발표자료 링크>)**

## 풀려는 문제

이온밀 식각 장비의 **FlowCool 냉각 시스템 고장**(저압 `pressure_low`, 누출 `leak`)은 갑자기 멈춰 웨이퍼 손실과 비계획 정지로 이어집니다.
WAFERS는 장비 센서와 운전 이력을 기반으로 고장을 미리 알리고, 현장이 **언제·어디를** 점검해야 하는지 알려 줍니다.

| 경보 | 시점 | 의미 |
|---|---|---|
| **P1 긴급** | 고장 3시간 전 | 즉시 점검 |
| **P2 예방** | 고장 12시간 전 | 다음 정비 창에 점검 계획 |

> 과압(`pressure_high`)은 모델 대신 결정론적 규칙으로 처리

## 무엇을 만들었나

- **고장 예측 모델** — LightGBM · XGBoost · CatBoost를 시간순 3-fold로 학습한 18개 모델의 앙상블 (피처 18개)
- **원인 진단** — TreeSHAP 기여도를 6개 설비 부위로 묶어 경보마다 **"어느 부위를 점검할지"** 권장 조치 제시
- **MLOps** — 월 1회 자동 재학습 → 5조건 승격 게이트 → 릴리스 → EC2 적재, 오경보·센서 분포 변화(PSI) 감시
- **운영 대시보드** — 장비별 위험도, 알람 확인, 조치 기록, 모델 버전 전환·롤백

## 데이터

[**PHM 2018 Data Challenge**](https://phmsociety.org/conference/annual-conference-of-the-phm-society/annual-conference-of-the-prognostics-and-health-management-society-2018-b/phm-data-challenge-6/) 이온밀 식각 장비 데이터 — 전체 데이터 **82,189,440**건, 장비 20대, 장비당 338~489일, 약 **4초 주기** 센서 기록

- 10분 단위 체크포인트로 집계, 고장 이벤트는 중복 알람을 정제해 1,091건 → **968건**


## 핵심 성과

시험 구간(70~100%) · 운영 기준 **오경보 2회/주 이하**에서 측정한 결과입니다.

| 지표 | 20대 전체 | 03M02 제외 19대 |
|---|---|---|
| 재현율 (고장을 미리 잡은 비율) | **73.1%** (125/171) | 63.3% |
| F2 | **0.562** | 0.468 |
| 오경보 / 주 | **1.68** | 1.58 |
| 경보 적중률 | 29.2% | 22.8% |
| 리드타임 중앙값 | **5.65시간** | — |

- 시험 구간 고장의 약 30%가 03M02 한 대에 몰려 있어, 이 장비를 뺀 19대 지표를 항상 함께 봅니다.
- 95% 신뢰구간은 장비 단위 cluster bootstrap(B=2000)으로 계산했습니다 — [모델 검토 보고서](https://github.com/posco-knda-da3-wafers/wafers-core/blob/main/ml/docs/model_review_report.md)

<details>
<summary><b>검토했지만 채택하지 않은 방법</b></summary>

| 시도 | 결과 (19대 PR-AUC 기준) | 결정 |
|---|---|---|
| 지도 시퀀스 딥러닝 (Res1DCNN, GRU·LSTM + Attention) | 0.160~0.172 — GBDT(0.239~0.246)보다 크게 낮고, 앙상블에 더해도 하락 | 폐기 |
| 비지도 이상탐지 5종 (PCA, IF, AE, GMM, KMeans) | 0.042~0.052 — 단독으로 실용 불가, 결합 시에도 하락 | 폐기 |
| 4초 고주파 피처 · 236개 대형 피처셋 | 18피처(D0)가 236피처와 동등 이상 | 18피처 채택 |
| SMOTE · class weight | 확률이 왜곡돼 고장 커버율 급락 | 무가중 채택 |
| 자기지도 오토인코더 피처 | 커버율 변화 없음, PR-AUC 유의 하락 | 폐기 |

비교 실험은 설계 단계(6h·24h 예측 구간)에서 수행했고, 확정된 구조를 3h·12h로 재학습했습니다.

</details>

## 시스템 아키텍처

![WAFERS System Architecture](https://github.com/posco-knda-da3-wafers/.github/raw/main/profile/assets/architecture.png)

1. 개발자가 `develop → main` PR로 코드를 올리면 GitHub Actions가 CI(빌드·pytest)를 돌리고, main 머지 시 EC2에 배포합니다 (실패 시 자동 롤백).
2. EC2 cron이 **매월 1일 00:00(KST)** 재학습 워크플로를 호출합니다.
3. 재학습은 GitHub-hosted Runner에서 실행되고, 게이트를 통과한 모델만 GitHub Releases에 올라갑니다.
4. 릴리스는 SHA256 검증 후 EC2로 옮겨져 PostgreSQL(모델 레지스트리)에 적재됩니다.
5. 사용자는 Nginx → FastAPI → PostgreSQL 경로로 예측을 조회하고, 대시보드에서 모델을 전환합니다.

> 학습은 Runner가 맡고 EC2(t3.micro)는 적재·서빙만 합니다 — 작은 인스턴스로도 운영 가능한 구조.

## MLOps 운영 결과

실시간 수집 한계로 인해 기록된 데이터를 시간순으로 공개하는 **재생(replay) 시뮬레이션**으로 운영을 재현했습니다.
데이터 시간 10%씩(장비당 약 6주) **2회** 재학습했습니다.

**승격 게이트 (5개 모두 통과해야 승격)**
1. 오경보 예산 주 2.0회 이하 (20대·19대 모두)
2. 20대 재현율·F2 퇴행 없음
3. 19대 재현율·F2 퇴행 없음
4. 릴리스 무결성 검증
5. 평가 구간 고장 30건 이상

| 후보 | 학습 / 평가 구간 | 20대 재현율 | 20대 F2 | 오경보/주 | 판정 |
|---|---|---|---|---|---|
| v1.1 | 80% / 80~90% | 64.0% → 64.0% | 0.489 → 0.492 | 2.12 → 1.95 | ❌ 19대 F2 퇴행 (0.347 → 0.346) |
| v1.2 | 90% / 90~100% | 65.8% → 63.4% | 0.533 → 0.526 | 1.07 → 0.90 | ❌ 20대·19대 재현율·F2 퇴행 |

**→ 두 번 모두 거절되어 운영 모델 v1.0을 유지했습니다.** 오경보는 줄었지만 재현율·F2가 근소하게 떨어졌고, 게이트는 0.001의 퇴행도 막아 **나빠진 모델이 운영에 나가지 않도록** 했습니다.

## 레포지토리

|  | 설명 | 주요 문서 |
|---|---|---|
| [wafers-core](https://github.com/posco-knda-da3-wafers/wafers-core) | 모델 학습·MLOps 파이프라인, FastAPI 서버, PostgreSQL 스키마, CI/CD | [설치](https://github.com/posco-knda-da3-wafers/wafers-core/blob/main/docs/SETUP.md) · [모델](https://github.com/posco-knda-da3-wafers/wafers-core/blob/main/ml/README.md) · [MLOps](https://github.com/posco-knda-da3-wafers/wafers-core/blob/main/ml/mlops/README.md) · [CI/CD](https://github.com/posco-knda-da3-wafers/wafers-core/blob/main/docs/CICD.md) |
| [wafers-dashboard](https://github.com/posco-knda-da3-wafers/wafers-dashboard) | 현장 운영 대시보드 (위험도·알람·조치 기록·모델 전환) | [README](https://github.com/posco-knda-da3-wafers/wafers-dashboard/blob/main/README.md) |

## 기술 스택
| 영역 | 기술 |
|---|---|
| **ML** | ![Python](https://img.shields.io/badge/python-%233670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54)  ![Pandas](https://img.shields.io/badge/Pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-%23ffffff?style=for-the-badge) ![XGBoost](https://img.shields.io/badge/XGBoost-4285F4?style=for-the-badge) ![CatBoost](https://img.shields.io/badge/CatBoost-FF9900?style=for-the-badge) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/fastapi-%23009688.svg?style=for-the-badge&logo=fastapi&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/sqlalchemy-%23D71F00.svg?style=for-the-badge&logo=sqlalchemy&logoColor=white) ![Pytest](https://img.shields.io/badge/pytest-%23ffffff.svg?style=for-the-badge&logo=pytest&logoColor=2f9fe3)|
| **Frontend** | ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=CSS&logoColor=white)  ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white) |
| **Infra · MLOps** | ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) ![EC2](https://img.shields.io/badge/Amazon%20EC2-FF9900?style=for-the-badge&logo=data:image/svg+xml;base64,PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0iVVRGLTgiPz4KPHN2ZyB3aWR0aD0iMjRweCIgaGVpZ2h0PSIyNHB4IiB2aWV3Qm94PSIwIDAgMjQgMjQiIHZlcnNpb249IjEuMSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIiB4bWxuczp4bGluaz0iaHR0cDovL3d3dy53My5vcmcvMTk5OS94bGluayI+CiAgICA8IS0tIEdlbmVyYXRvcjogU2tldGNoIDY0ICg5MzUzNykgLSBodHRwczovL3NrZXRjaC5jb20gLS0+CiAgICA8dGl0bGU+SWNvbi1BcmNoaXRlY3R1cmUvMTYvQXJjaF9BbWF6b24tRUMyXzE2PC90aXRsZT4KICAgIDxkZXNjPkNyZWF0ZWQgd2l0aCBTa2V0Y2guPC9kZXNjPgogICAgPGRlZnM+CiAgICAgICAgPGxpbmVhckdyYWRpZW50IHgxPSIwJSIgeTE9IjEwMCUiIHgyPSIxMDAlIiB5Mj0iMCUiIGlkPSJsaW5lYXJHcmFkaWVudC0xIj4KICAgICAgICAgICAgPHN0b3Agc3RvcC1jb2xvcj0iI0M4NTExQiIgb2Zmc2V0PSIwJSI+PC9zdG9wPgogICAgICAgICAgICA8c3RvcCBzdG9wLWNvbG9yPSIjRkY5OTAwIiBvZmZzZXQ9IjEwMCUiPjwvc3RvcD4KICAgICAgICA8L2xpbmVhckdyYWRpZW50PgogICAgPC9kZWZzPgogICAgPGcgaWQ9Ikljb24tQXJjaGl0ZWN0dXJlLzE2L0FyY2hfQW1hem9uLUVDMl8xNiIgc3Ryb2tlPSJub25lIiBzdHJva2Utd2lkdGg9IjEiIGZpbGw9Im5vbmUiIGZpbGwtcnVsZT0iZXZlbm9kZCI+CiAgICAgICAgPGcgaWQ9Ikljb24tQXJjaGl0ZWN0dXJlLUJHLzE2L0NvbXB1dGUiIGZpbGw9InVybCgjbGluZWFyR3JhZGllbnQtMSkiPgogICAgICAgICAgICA8cmVjdCBpZD0iUmVjdGFuZ2xlIiB4PSIwIiB5PSIwIiB3aWR0aD0iMjQiIGhlaWdodD0iMjQiPjwvcmVjdD4KICAgICAgICA8L2c+CiAgICAgICAgPHBhdGggZD0iTTE1LDkgTDE0LDkgTDEzLDkgTDEyLDkgTDExLDkgTDEwLDkgTDEwLDEwIEwxMCwxMSBMMTAsMTIgTDEwLDEzIEwxMCwxNCBMMTEsMTQgTDEyLDE0IEwxMywxNCBMMTQsMTQgTDE1LDE0IEwxNSwxMyBMMTUsMTIgTDE1LDExIEwxNSwxMCBMMTUsOSBaIE0xNiw5IEwxNyw5IEwxNywxMCBMMTYsMTAgTDE2LDExIEwxNywxMSBMMTcsMTIgTDE2LDEyIEwxNiwxMyBMMTcsMTMgTDE3LDE0IEwxNiwxNCBMMTYsMTQuMzA4IEMxNiwxNC42ODkgMTUuNjg5LDE1IDE1LjMwOCwxNSBMMTUsMTUgTDE1LDE2IEwxNCwxNiBMMTQsMTUgTDEzLDE1IEwxMywxNiBMMTIsMTYgTDEyLDE1IEwxMSwxNSBMMTEsMTYgTDEwLDE2IEwxMCwxNSBMOS42OTIsMTUgQzkuMzExLDE1IDksMTQuNjg5IDksMTQuMzA4IEw5LDE0IEw4LDE0IEw4LDEzIEw5LDEzIEw5LDEyIEw4LDEyIEw4LDExIEw5LDExIEw5LDEwIEw4LDEwIEw4LDkgTDksOSBMOSw4LjY5MiBDOSw4LjMxMSA5LjMxMSw4IDkuNjkyLDggTDEwLDggTDEwLDcgTDExLDcgTDExLDggTDEyLDggTDEyLDcgTDEzLDcgTDEzLDggTDE0LDggTDE0LDcgTDE1LDcgTDE1LDggTDE1LjMwOCw4IEMxNS42ODksOCAxNiw4LjMxMSAxNiw4LjY5MiBMMTYsOSBaIE0xMiwxOSBMNSwxOSBMNSwxMyBMNywxMyBMNywxMiBMNC44LDEyIEM0LjM1OCwxMiA0LDEyLjM0MiA0LDEyLjc2MiBMNCwxOS4yMTkgQzQsMTkuNjUgNC4zNTEsMjAgNC43ODEsMjAgTDEyLjIsMjAgQzEyLjY0MiwyMCAxMywxOS42NTggMTMsMTkuMjM4IEwxMywxNyBMMTIsMTcgTDEyLDE5IFogTTIwLDQuNzgxIEwyMCwxMi4yMTkgQzIwLDEyLjY1IDE5LjY0OSwxMyAxOS4yMTksMTMgTDE4LDEzIEwxOCwxMiBMMTksMTIgTDE5LDUgTDEyLDUgTDEyLDYgTDExLDYgTDExLDQuNzgxIEMxMSw0LjM1IDExLjM1MSw0IDExLjc4MSw0IEwxOS4yMTksNCBDMTkuNjQ5LDQgMjAsNC4zNSAyMCw0Ljc4MSBMMjAsNC43ODEgWiIgaWQ9IkFtYXpvbi1FQzJfSWNvbl8xNl9TcXVpZCIgZmlsbD0iI0ZGRkZGRiI+PC9wYXRoPgogICAgPC9nPgo8L3N2Zz4=&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) |


## 팀원

| 이름 | 역할 |
|---|---|
|👑박철현([@phc2366](https://github.com/pch2366))| 팀장 · PM · QA
|김광우([@madcoww](https://github.com/madcoww))|데이터 분석(DA) · 머신러닝 모델링(ML)
|문정훈([@coffeeking98](https://github.com/coffeeking98)) | 대시보드 UI/UX|
|채용수([@Yachaeyong](https://github.com/Yachaeyong)) | DB · MLOps · 인프라(CI/CD)|

