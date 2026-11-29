# 대출 연체 위험 분류 모델 (팀 프로젝트)

향후 2년 내 90일 이상 심각 연체가 발생할 고객을 예측해, 제한된 심사 인력이 위험 고객부터 확인하도록 추가 심사 대상을 선별하는 모델입니다. 연체 고객이 6.68%뿐인 불균형 데이터입니다.

- **기간:** 2026.08.21 ~ 08.25 (경북대 PNT 부트캠프)
- **팀:** 3인 (김태경 · 박현주 · 최인혁), 결측·특수값 전처리, 누수 방지 분할, 11개 Pipeline 비교·튜닝, 임계값 정책·Holdout 평가 공동 수행
- **데이터:** [Kaggle Give Me Some Credit](https://www.kaggle.com/c/GiveMeSomeCredit), 150,000건 · 입력 변수 10개 (데이터는 저장소에 포함하지 않음)

## 실험 설계
결측·특수값 진단 → 같은 입력 패턴을 묶은 그룹 기반 분할(Development 120,000 / Final Holdout 30,000) → 11개 Pipeline 5-Fold 비교 → 상위 3개 튜닝 → F2 최대 지점으로 임계값 결정 → Final Holdout 1회 평가

## 결과 (Final Holdout 3만 건)
| 지표 | 값 |
|---|---|
| ROC-AUC | 0.874 |
| PR-AUC | 0.407 (무작위 기준선의 약 6.1배) |
| 연체 고객 탐지율 (Recall) | 67.3% (2,005명 중 1,349명) |
| 추가 심사율 | 15.2% |

최종 모델: XGBoost, 운영 임계값 0.1106

## 파일
- `credit_risk_classification.ipynb`: EDA부터 모델 비교·임계값 결정까지 노트북 (실행 결과 포함)
- `credit_risk_report.pdf`: 팀 결과보고서 (27쪽)

> 노트북은 `GiveMeSomeCredit/cs-training.csv`가 같은 폴더에 있다고 가정합니다. 일부 셀은 팀 공용 모듈(`preprocessing`)을 불러옵니다.
