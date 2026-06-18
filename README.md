# SSL Paper Study

SAFER 프로젝트(웨어러블 센서 기반 정신병동 환자 위험 예측)에 SSL 적용을 목표로 진행한 논문 스터디 자료입니다.

## 스터디 순서

| # | 논문 | 핵심 내용 |
|---|------|-----------|
| 1 | [Transformer + ViT](1_Transformer+VIT.pdf) | Self-Attention 메커니즘, Vision Transformer 구조 |
| 2 | [Unsupervised Image Rotations](2_Unsupervised_Image_Rotations.pdf) | Pretext task 기반 SSL 입문 |
| 3 | [SimCLR + MoCo](3_SimCLR+MoCo.pdf) | Contrastive Learning 핵심 두 방법론 비교 |
| 4 | [CLIP](4_CLIP.pdf) | 이미지-텍스트 대조 학습, Zero-shot transfer |
| 5 | [MAE (Masked Autoencoders)](5_Masking_SSL.pdf) | Masking 기반 SSL, Scalable Vision Learner |
| 6 | [DINO](6_DINO.pdf) | Knowledge Distillation 기반 SSL, label 없이 SOTA 달성 |
| 7 | [Wearable Signal + Foundation Model](7_Wearable_signal+FM.pdf) | 웨어러블 생체신호 대규모 Foundation Model 학습 |
| 8 | [Backward (Cardiovascular SSL)](Backward.pdf) | 활동·수면 데이터로 심박 예측하는 SSL 모델, Subject-awareness |

## 배경

단순 SSL 이론 학습이 아니라 **SAFER 프로젝트에 적용**하기 위한 목적으로 구성했습니다.  
7번, 8번은 웨어러블 시계열 데이터에 SSL을 적용한 논문으로, 심박수·가속도 데이터 구조가 SAFER 센서 데이터와 유사합니다.
