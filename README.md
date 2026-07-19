# 🎣 Phishing URL Detection Model

대학교 보안데이터분석 수업의 4인 팀 프로젝트(TEAM 0)로, PHIUSIIL 피싱 URL 데이터셋을 활용해 Random Forest / XGBoost / LightGBM 세 가지 모델을 학습하고 비교한 프로젝트입니다.

> 이 레포는 팀 프로젝트 중 **제가(이범준) 담당한 Random Forest 트랙**의 코드를 중심으로 정리했습니다. 프로젝트 전체 발표자료는 `docs/전체_발표자료.pdf`에 포함되어 있으며, 팀원 전원의 작업이 반영되어 있습니다.

## Team & My Role

- **팀 구성**: 김민수, 김민서, 이범준, 김문정 (4인)
- **제 역할**:
  - Random Forest 모델 학습, GridSearchCV 기반 하이퍼파라미터 튜닝
  - Precision-Recall 기반 Threshold 튜닝으로 임계값별 성능 변화 분석
  - SHAP을 활용한 모델 해석 및 Feature 영향도 분석
  - 팀 발표 중 결론(모델 비교·가설 검증) 파트 발표

## Problem

스미싱·피싱 공격은 최근 5년간 8배, 피해 금액은 36배 증가했습니다. 기존 블랙리스트 기반 탐지는 신종 공격에 구조적으로 후행할 수밖에 없고, 단순 규칙 기반 탐지는 정상 인증서·클라우드 서비스를 악용하는 정교한 공격에 취약합니다. 이 프로젝트는 URL과 웹페이지의 구조적 특성을 학습해, 처음 보는 피싱 사이트도 탐지할 수 있는 모델을 만드는 것을 목표로 했습니다.

## Dataset

- **출처**: [PHIUSIIL (Phishing URL Intelligence and Indicators List)](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset), UCI Machine Learning Repository
- **규모**: URL 235,795건, 55개 피처 + 1개 라벨 (0=피싱 100,945건, 1=정상 134,850건)
- **피처 구성**: URL 구조, 어휘/문자 기반, HTML/콘텐츠, 메타데이터/행동 특성 등 4개 카테고리
- `data/sample_dataset_100.csv`: 원본 데이터셋의 컬럼 구조를 보여주기 위한 100행 샘플입니다. 전체 데이터는 용량 문제로 포함하지 않았으며, 위 UCI 링크에서 받을 수 있습니다.

## Key Technical Decision: Data Leakage 발견과 대응

베이스라인 Random Forest 모델의 정확도가 학습·테스트 모두 **100%**로 나왔습니다. 이 결과를 그대로 성과로 포장하는 대신, 팀에서는 이를 과적합/데이터 누수의 신호로 의심했습니다.

- Feature Importance가 `URLSimilarityIndex` 등 소수 변수에 과도하게 집중된 점을 확인
- 해당 변수들의 라벨별 분포를 시각화해, 피싱(0)과 정상(1) 사이에 인위적으로 완벽히 분리되는 패턴이 있음을 발견
- 상관관계 ≥0.9인 변수 쌍은 라벨과의 상관도가 낮은 쪽을 제거하고, 분산이 매우 낮으면서 최빈값 비율이 99% 이상인 저정보 변수도 제거
- 최종적으로 leakage 변수를 제외한 **26개 피처**로 재구성하고 Borderline-SMOTE로 클래스 불균형을 보정해, "수치상 완벽한 모델" 대신 실제 활용 가능한 일반화 모델을 선택

> 팀 피어리뷰에서도 이 부분이 가장 많이 언급된 강점이었습니다: *"100%에 가까운 정확도가 나왔을 때 이를 성과로 포장하지 않고, Data Leakage를 의심하여 원인을 파헤친 과정이 돋보였다."*

## My Track: Random Forest

### Before / After Hyperparameter Tuning

| Metric | Before Tuning | After Tuning (GridSearchCV) |
|---|---|---|
| Accuracy | 0.9561 | 0.9782 |
| Precision | 0.9431 | 0.9790 |
| Recall | 0.9550 | 0.9700 |
| F1-Score | 0.9490 | 0.9745 |
| ROC-AUC | 0.9929 | 0.9979 |

- GridSearchCV로 `n_estimators`, `max_depth`, `min_samples_leaf`, `max_features` 탐색 → False Positive를 1,454건에서 526건으로, False Negative를 1,136건에서 757건으로 감소
- Precision-Recall Curve 기반으로 F1-Score가 최대화되는 threshold(0.45)를 탐색해 정상/피싱 판정 기준 최적화
- SHAP summary plot으로 `NoOfOtherSpecialCharsInURL`, `NoOfEmptyRef`, `NoOfiFrame`, `IsResponsive` 등이 판정에 미치는 영향을 확인하고, 왜 그런 방향으로 작용하는지 도메인 논리로 해석 (예: 피싱 사이트는 로그인 유도라는 단일 목적 때문에 불필요한 empty link나 iframe이 적음)

### 전체 모델 비교 (팀 결과)

| Metric | Random Forest | LightGBM | XGBoost |
|---|---|---|---|
| Accuracy | 0.9782 | 0.9974 | 0.9996 |
| Precision | 0.9790 | 0.9964 | 0.9996 |
| Recall | 0.9700 | 0.9976 | 0.9996 |
| F1-Score | 0.9745 | 0.9970 | 0.9996 |

## 가설 검증 (팀 전체)

프로젝트는 모델 성능만 제시하지 않고, 사전에 세운 5개 가설을 SHAP·통계 분석으로 검증했습니다.

1. 숫자·특수문자 비율이 높고 문자 연속성이 낮을수록 피싱 → **검증됨**
2. URL과 페이지 Title이 불일치할수록 피싱 → **검증됨** (Title이 아예 없는 경우가 더 강한 신호라는 추가 발견 포함)
3. 서브도메인 수가 비정상적으로 많거나 0에 가까울수록 피싱 → **부분 검증** (정상 사이트는 1~4개 서브도메인에 몰려있는 반면, 피싱 사이트는 www 생략 등으로 0에 몰림)
4. robots.txt 설정이 없거나 비정상이면 피싱 가능성 높음 → **검증됨**
5. URL/도메인 길이가 길수록 피싱 가능성 높음 → **검증됨**

## Screenshots

![Data Leakage Discovery](screenshots/data_leakage_discovery.png)
*베이스라인 모델의 100% 정확도를 의심하고 원인을 추적한 과정*

![Confusion Matrix After Tuning](screenshots/confusion_matrix_after_tuning.png)
*Random Forest, 하이퍼파라미터 튜닝 후 Confusion Matrix*

![Model Performance After Tuning](screenshots/model_performance_after_tuning.png)

![SHAP Summary](screenshots/shap_summary.png)
*Random Forest SHAP Value 분석*

![Model Comparison](screenshots/model_comparison.png)
*세 모델(Random Forest, LightGBM, XGBoost) 최종 성능 비교*

## Peer Review 발췌

같은 수업의 다른 조들로부터 받은 피드백 중 일부입니다 (전문은 `docs/peer_review.docx` 참고):

- *"100%에 가까운 정확도가 나왔을 때 이를 성과로 포장하지 않고, Data Leakage를 의심하여 원인을 파헤친 과정이 돋보였다."*
- *"데이터 불균형 상황에서 Accuracy의 함정을 피하기 위해, Recall과 F1-Score를 핵심 지표로 삼고 Threshold를 튜닝한 점은 보안 도메인의 특성을 정확히 이해한 판단인 것 같다."*
- 개선 제안: Cross-validation을 통한 일반화 성능 추가 검증, adversarial attack에 대한 강건성 논의 필요성

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook random_forest_modeling.ipynb
```

노트북은 `preprocessed_Dataset.csv`(EDA 및 Feature Selection을 거쳐 26개 피처로 정제된 데이터)를 입력으로 받습니다. 원본 데이터 전처리 과정은 팀 발표자료의 "3. EDA" 섹션에 정리되어 있습니다.

## Limitations & Future Work

- Cross-validation을 통한 성능 안정성 추가 검증
- 인증서 정보, 도메인 생성 시점 등 시간 기반 피처 확장
- Adversarial하게 생성된 URL(정상 사이트와 유사한 길이·문자 비율)에 대한 강건성 테스트
