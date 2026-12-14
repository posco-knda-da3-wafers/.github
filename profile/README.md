# 🏭 WAFERS · <N조 "팀명">

> **반도체 이온밀 식각 장비 냉각 고장 조기경보** — 고장 3시간·12시간 전에 알리고 원인 부품까지 짚어 주는 예지보전 프로젝트

POSCO K-뉴딜 설비 고장을 예측하는 AI 데이터 분석 **3기** 통합 프로젝트 · 2026.11.25 ~ 2026.12.15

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
| **ML** | ![Python](https://img.shields.io/badge/python-%233670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54)  ![Pandas](https://img.shields.io/badge/Pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-%23ffffff?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAASAAAAEgCAYAAAAUg66AAAAACXBIWXMAAITgAACE4AE4OoN3AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAyjSURBVHgB7d29blzXuQbgtUeUTFdH6pykoZvj2KcwdQVhgCg46ZQ7kAD/lDILJ0Ya012AFJTaNPIdWAjg0EgChLkCMUUQO01YSEG6qFAEKib3yuw9Ijmc2ZzfPTP753mABIRr+8U3a33r3SEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADzSgIj/esnb8UAs4jJZ2H96P6NR4fPAoXWAlCyZD8kV7Zv7P3lIDCSAIKyJOFZiOGzG3tf3w9MRABBKbpTTxru3vjq68PAxAQQzCObetJkuxs8nwem1gnArB6Eay/fFD6zMwHB9A67N1zZz639wFxMQDCdB+G1lzeFTzlMQDCReBBiZ1vwlEsAwSi9Q+YHN776ZidQOgEEl3K1vmgCCAZZKFwaAQR9khAexd5ez2Fg4QQQ9ORX69cdMi+Va3hwtb4yJiDazELhipmAaKesq8fUs3ImIFpGV0+VCCDawdV6JQkgWsBCYVUJIJpLV0/lOYSmqXT11IAJiKZxtV4jJiCaxEJhzZiAaABdPXUlgKgvXT21J4CoKVfrTSCAqBcLhY0igKgNXT3NI4CoA109DeUanqpztd5gJiCqykJhC5iAqB5dPa1hAqJCdPW0jQBi9Vytt5YAYsUsFLaZAGI1dPUQHEKzGrp6yJmAWCZX61xgAmJZLBQyxATEgunq4XICiMXQ1cMEBBAL4GqdyQggymOhkCk5hKYUWVdP9yfXzRt73wifV37+1a17v/jdrc3ApUxAzEtXz4BP9v5/I8bjhzGNW2kMPwxcygTEPFytD8imnjQeP44hbAXGMgExCwuFA/qnnsDETEBMR1fPkJ/t/ehTU89sTEBMSFfPoE/2frSVpsluiNFB84wEEKO5Wh+y88Xt6y9ee96desJHIYmB2QkgRrBQOCibel7Efz/s/rkRmJsAYpiuniEXpp5g6imLAOKCThI/T6/9Z/vGo8NngZypZ3EEEKfyq/X/2ftmP5DLp57Xnz9M03Db1LMYruHJWCgc8PHerTvdn1x/D3n4sCgmoFbT1TPobKEwWihcBgHURrp6CuXPKNLjne6f1wNLIYBax9X6IM8oVkcAtYWFwkKmntUSQC2QdfXE3l7PYSD38e9ubSbfhmzq8YxihQRQsx12D5q3r+/97VEgl1+trz+/F47jTpbMrJYAaq7san3HQuG5s4XCaKGwKgRQ8+jqGeAZRXUJoCbJunrWj+6bes55RlFtAqgRdPUMMvXUgwCqM1frhX722x/ffhGeZ1OPq/WKE0C1ZaFw0NlCYUi3ArUggOpGV08hC4X1JIBqRFfPMM8o6k0A1YOungKmnvoTQNVnoXBA9oyicxx3TT31J4AqS1dPkewbXNkzChfrzSCAqkZXT6H8G1wxeRhi3Ag0hgCqFFfrgywUNpsAqgILhYU8o2g+AbRiunqGmXraQwCtzqGunmG9ZxT/3g2mnlYQQKvhan3A6Te4Qpr6DE6LCKDl0tVTIFsofJE+3+kewFsobBkBtCy6eoZ4RoEAWjhdPUU8oyAjgBbF1XohUw/9BNBCWCgskj2jSONx92rd1EOPACqTrp5C+TOKNNkN0Te4uEgAlURXz7ALC4WJhUKGCaD56eop4BkFkxBA87FQOMAzCqYhgGaiq6eIqYdpCaBp6OopdPqMIk3DbVMP0xBAE3O1XuTjvVt3XsTnu55RMAsBNI6FwkJnC4XRQiGzE0DjpMlNU89FnlFQFgE0hvA55xkFZesEmEA+9cTjx90j5q0AJTEBMVL2Da7k25BNPZ5RUDoBRKH8an39+b3sG1xZcTUsggBiyNlCYbRQyGI5A+KCT/Zu3Ulj+GMIPgDI4hmuKZRNQd1/PTZiGjZDEt91+DybThJ++Muf/GE/UMhPMAoV/UeTHUhfOQmbfaGUHUzbBWJmAoiJ/erHv896rS90W+e3ZMfpRhI7W0KJafkJRumE0jk/wUYTQCzFaSiFmGwmSfhBW0JJAI0mgFiZ7GlHGr/dzEKp+2/iu0lINmPDbt8E0GgCiErJFiCP1p9vpmn31q0bSvkuUhJqu4UtgEYTQFTeWSjFPIh+UKdQEkCjCSBqqS6hJIBGE0A0xsVQ6p4rxfjuqkNJAI0mgGi8/MOI3VBKYrKx7K1uATSaRUQa71UA7Pf/s4Kt7q3A0gkgWslWdzX4CQYjzBtKfoKNJoBgStNsdQug0QQQlKB/q7s/lAQQsBLZWkD2vwAAAAAAAAAAAABA+TzFGOO7v/76iySmf0o6ycHa2vrB4d03nwWgFAJojO/9+q/xwj9IkoMYw2Enxj+HTtgXSjA7ATTGUAAVO4whOchCKb0SD65dSbqh9PZhAEYSQGNMGEBDkhCfxe60lKThT1koJena4dMP/vcgAGcE0BizBlCR01Dq/nUQk+65klCi5QTQGGUGUBGhRJsJoDEWHUBF+kMpZIfd4cqBUKKJBNAYqwigSyXZlx16oZQk4fDJ+2/vB6gxATRGpQKoSDYpJfEgnHRDqZMcCCXqRACNUfkAKvJqV8kCJVUngMaoZQAVEUpUkAAaozEBVEQosWICaIxGB1Cxs61uT01YNAE0RgsDaMjgVrenJpRFAI0hgIpZoKQMAmgMATQ5ocS0BNAYAmg+g6F07crr+86UONUJsEDdA+3r3f/bCjHe7sTkmfChnwBiCeKDq1fXb9rSZtBagMU5TJJw98n77+wHKGACYiGSGD4z9TCOCYhSdSee/RjT7Scf/p/bL8YSQJQiv+3qTj1PPnjnfuBM/GLjevLTQwfvl/ATjLllU8/x1eTm0w+Fz6lv997YOvnyO4+P1442A5cyATEzU8+wbOJJX3v5aUzjRzFYIRtHADGTfOpZS+7+05uwM9nUk8ajh91Q3ghMRAAxlWzqSTvh7tP33nkUyGVTz8m1o92Qhjtmnuk4A2Jync7na1dff/MfwufMyVffuXdy7eXfu3/eCUzNBMQkeguF7721H8jFvTc2TmJ4GE/iVmBmJiDG8IxiUD71pMnj/I0bczEBcRnPKAb858vvbXaSk11TT3kEEAWyqef1HS/Xe/Kr9fWjezE92XGzXi4BRJ+st+fk7tMPPKM4dXa1nrpaXwQBRH61HmLy4MmH398J5C4uFLIoAqjlLBQOO/7Nd2+na0e7FgoXTwC1lGcUw06v1kNMt6KxZykEUAuZeoblV+snYacbQ9cDSyOAWsTUM8xC4WoJoJZIQvJo7er6XVfr50723vj0JE0+MvWsjgBqvlcLhd/fD+Syq/VOmux2b7g2g8WelRJAjWahsJ+unuoRQM3kGcUAXT3VJIAax9TTT1dPtQmgxkgOkiRum3rO9a7WX+50/3TIXFECqAGyb3B5RnHO1Xp9CKAa6y0UBguFfSwU1osAqiELhcN09dSTAKoZzygu0tVTbwKoJkw9w3T11J8AqoHsGcXx1bBt6unR1dMcAqjCzr/B9bbP4Lyiq6dZBFBlxQdrFgrP6OppJgFUPZ5RDHC13lwCqFI8o+hnobD5BFA1mHoG6OppBwG0YtkzirVr6/dNPT26etpFAK1ItlAYY7r95EPf4Mro6mknAbRkFgqH6eppLwG0RJ5RXKSrBwG0BKaeYbp6yAigBTP1XORqnX4CaEHOn1G84xnFKxYKGSSAFqHT+XztyrVtV+s9unq4jAAqV2+h8L239gO6ehhLAJXGM4p+unqYhACan2cUfXT1MI1OYA7Z1LN+88n7b+8Hel09rx09jjF+FGACJqCZJAfdO527Tz/wjCLTu1pPdkNMb+vqYRoCaArZ1XqIyQPf4Drnap15CKAJWSi8yEIhZRBAY3hGMUxXD2URQGMcX01umnp6dPVQNgE0hvDR1cPiCCBG0tXDIgkgCunqYRkEEEOOv3zjzkl4uRt09bBgAogz5x//C1sOmVkGTzHI5QuFafK4Fz6wHCagltPVwyoJoJbS1UMVCKAW0tVDVQigFtHVQ9UIoJbIu3rWjnYtFFIlAqjhdPVQZa7hG+z8aj3eDlBBJqAG0tVDXZiAGuZVV4+FQmrBBNQQunqoIwFUc7p6qDMBVGO6eqg7AVRDunpoCgFUM7p6aBIBVBO6emgi1/A1oKuHpjIBVZiuHppOAFWQrh7aQgBVjK4e2kQAVYSuHtpIAFWArh7aSgCtkK4e2s41/Iro6gET0NLp6oFzJqAl0tUDF5mAlkBXDxQTQAukqwdGE0ALoqsHxhNAJdPVA5MTQCXS1QPTEUAl0NUDs3ENPyddPTA7E9CMdPXA/ATQlHT1QHkE0BR09UC5BNAEdPXAYgigMXT1AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAUGX/BSujXL55eacjAAAAAElFTkSuQmCC) ![XGBoost](https://img.shields.io/badge/XGBoost-%230db7ed?style=for-the-badge) ![CatBoost](https://img.shields.io/badge/CatBoost-%23009688?style=for-the-badge&logo=data:image/png;base64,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) |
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

