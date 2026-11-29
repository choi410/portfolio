# 최인혁 · 로봇 자동화 포트폴리오 코드

자율주행 이동로봇, PLC 공정 제어, 산업용 로봇 시뮬레이션, 차량 CAN 통신, 임베디드 펌웨어, IoT 센서 모니터링, 그리고 부트캠프 팀 프로젝트의 소스 코드입니다.

각 프로젝트의 배경·과정·결과는 **📘 Notion 상세 페이지**에 "문제 → 한 일 → 고비 → 결과" 순서로 쉽게 정리돼 있습니다.
▶ [Notion 포트폴리오 전체 목록](https://app.notion.com/p/2026-11-29-_-_01-11-427a7374718f801ab285d53e9c461a84)

## 개인 프로젝트

| 코드 | 프로젝트 | 한 줄 요약 (문제 → 결과) | 상세 |
|---|---|---|---|
| [beagle-autonomous-driving](beagle-autonomous-driving) | **LiDAR·Vision 센서 융합 자율주행 비글** | 거리 센서와 카메라를 합쳐 장애물 회피 · 빨간불 정지 · QR 앞 정지를 한 번에 동작, 실주행 문제 6가지 해결 | [Notion](https://app.notion.com/p/02-LiDAR-Vision-427a7374718f81cba653e44497951f1d) |
| [plc-stacker-crane](plc-stacker-crane) | **PLC 기반 색상 인식 스태커 크레인 자동 적재** | 팔레트 색을 보고 좌/우 선반에 사람 없이 순서대로 자동 적재, 인터록으로 오작동 방지 | [Notion](https://app.notion.com/p/03-PLC-427a7374718f8145b7eddc36eef6e039) |
| [robodk-pick-and-place](robodk-pick-and-place) | **RoboDK·Python 자동 조립·적재 공정** 🏆 경북대 혁신아카데미 로봇분야 대상 | 기준 위치 하나로 12칸 위치를 계산해 조립·적재를 스크립트 한 번에 자동 반복 | [Notion](https://app.notion.com/p/04-RoboDK-Python-427a7374718f812c8e43f05a93c228d9) |
| [canoe-capl-vehicle](canoe-capl-vehicle) | **CANoe·CAPL 차량 제어 시스템** | CAN 통신 가상 차량에서 주행 중 변속을 막는 이중 안전 장치 구현, 재현 그래프로 확인 | [Notion](https://app.notion.com/p/05-CANoe-CAPL-427a7374718f8187924df3652c4c33e1) |
| [tomato-monitoring](tomato-monitoring) | **라즈베리파이 토마토 생육 환경 모니터링** | 센서 5종을 안전하게 결선하고, 측정값과 조치 안내를 웹 대시보드에 실시간 표시 | [Notion](https://app.notion.com/p/06-427a7374718f81808339fa8f1686cda5) |
| [stm32-baremetal](stm32-baremetal) | **STM32F103 베어메탈 드라이버 개발** (교육 프로젝트) | 라이브러리 없이 레지스터를 직접 다뤄 26단계 구현, L298N 모터 정·역방향 제어 | [Notion](https://app.notion.com/p/07-STM32F103-427a7374718f81debae5c546aabb5116) |

## 팀 프로젝트 (PNT 부트캠프)

| 코드 | 프로젝트 | 한 줄 요약 (문제 → 결과) | 상세 |
|---|---|---|---|
| [team-steel-defect-classification](team-steel-defect-classification) | **강판 표면 결함 이미지 분류** (3인) | 결함 6종 자동 구분, 공정한 시험 방식으로 처음 보는 사진 360장 중 359장 정답 (99.7%) | [Notion](https://app.notion.com/p/08-427a7374718f8178bd03d42a55d6e384) |
| [team-credit-risk-classification](team-credit-risk-classification) | **대출 연체 위험 분류 모델** (3인) | 연체 고객이 6.68%뿐인 데이터에서 실제 연체 고객의 67.3%를 미리 찾음, 추가 심사는 15.2%만 | [Notion](https://app.notion.com/p/09-427a7374718f811e8232d2ee93e29cd8) |
| [team-korean-chatbot](team-korean-chatbot) | **한국어 챗봇 응답 생성** (3인) | 끝나지 않던 답변의 원인(EOS 누락)을 찾아 문장 종결률 19.0% → 97.5% | [Notion](https://app.notion.com/p/10-427a7374718f8143b4dae23c9bff6a73) |
| [팀 저장소 ↗](https://github.com/sangjun1005/17-team4) | **천안시 의료취약지역 지도** (4인, Data Engineer) | 버스·정류장 데이터로 교통 취약 점수 모듈 담당, 31개 동네 중 우선 지원 5곳 도출 | [Notion](https://app.notion.com/p/11-427a7374718f81c181cec384c3e4d08d) |

## 코드가 없는 프로젝트

| 프로젝트 | 한 줄 요약 | 상세 |
|---|---|---|
| **FPCB 절연 검사설비 전장도면 분석 · 절연저항 불량 개선** (현장 실무) | 정상 제품도 100번 모두 불합격하던 설비의 원인을 배선·납땜에서 찾아 100% 합격, 18.7 GΩ 이상 확보 | [Notion](https://app.notion.com/p/01-FPCB-427a7374718f81ccb0c1c547bceaf6ca) |
