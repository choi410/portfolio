# 강판 표면 결함 이미지 분류 (팀 프로젝트)

결함이 확인된 강판 사진을 6종으로 분류하고, 결함 종류·신뢰도와 함께 모델이 본 위치(Grad-CAM)를 보여주는 비전 검사 보조 모델입니다.

- **기간:** 2026.09.04 ~ 09.09 (경북대 PNT 부트캠프)
- **팀:** 3인 (최인혁 · 진효창 · 정동환), 데이터 점검·증강·분리 설계, 8개 후보 모델 학습·비교, Grad-CAM·신뢰도 분석 공동 수행
- **데이터:** [NEU Surface Defect Database (NEU-DET)](https://www.kaggle.com/datasets/kaustubhdikshit/neu-surface-defect-database), 6종 1,800장 (데이터는 저장소에 포함하지 않음)

## 실험 설계
데이터 점검(파일 해시로 중복·겹침 확인) → 증강·분리(학습 1,151 / 내부검증 288 / 최종시험 360) → 기본 CNN · ResNet18 · EfficientNetV2-S · ResNetV2-50 × 증강 유무, 8개 후보 학습 → 내부검증 Macro F1로 선택 → 최종 시험 1회 → Grad-CAM · 신뢰도 분석

## 결과
| 지표 | 값 |
|---|---|
| 최종 시험 정확도 | 99.7% (360장 중 359장) |
| Macro F1 | 0.997 |
| 장당 추론 시간 | 1.1ms |

- 증강 효과를 McNemar 검정으로 모델별 확인, 최종 모델은 ResNetV2-50 + 증강
- 신뢰도 90% 미만은 사람 우선 검토로 분리하는 운영 구조 제안

## 파일
- `steel_defect_classification.ipynb`: 데이터 점검부터 Grad-CAM, 가설검정, 현업 적용 분석까지 전체 노트북 (실행 결과 포함)
