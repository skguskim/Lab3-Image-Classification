# 💻 컴퓨터 비전 - Lab 3: Image Classification
## 📖 프로젝트 소개
2025년 2학기 서울과학기술대학교 컴퓨터 비전 과목의 세 번째 실습 과제 **Lab 3: Image Classification** 입니다.

이 프로젝트는 PyTorch를 활용하여 이미지 분류 모델을 설계·학습·평가하는 것을 목표로 합니다. 기본적인 합성곱 신경망(CNN)부터 현대적 학습 기법과 아키텍처(ResNet/ DenseNet 등), 그리고 **Vision Transformer(ViT)**까지 단계적으로 구현하고 비교합니다.

본 실습은 총 다섯 개의 하위 과제로 구성됩니다.

### ✨ 주요 구현 내용
1) **Train Convolutional Neural Networks**
   - 간단한 CNN을 설계하고 학습/검증 파이프라인을 구성합니다.
   - 데이터 증강(Flip, Crop, Normalize 등)과 기본 최적화(Optimizer, LR Scheduler)를 적용합니다.

2) **Train CNNs with Modern Training Techniques**
   - 현대적 학습 기법을 도입합니다: CosineAnnealing, Label Smoothing, Mixup/CutMix, Weight Decay, EMA 등.
   - 성능 및 수렴 속도에 미치는 영향을 비교 분석합니다.

3) **Implement Modern Convolutional Neural Networks**
   - 대표적인 현대 CNN 아키텍처(예: ResNet, DenseNet, MobileNet 등) 중 최소 1–2개를 직접 구현(또는 핵심 블록 재구성)하여 학습합니다.
   - 파라미터 수, FLOPs, 정확도 등의 관점에서 베이스라인과 비교합니다.

4) **Implement Vision Transformer**
   - ViT의 Patch Embedding, Multi-Head Self-Attention, MLP Head 등을 구현합니다.
   - 동일한 데이터셋에서 CNN 대비 장단점을 토론합니다.

5) **Conceptual Questions**
   - 일반화, 과적합, 정규화, 데이터 증강, 최적화 전략, Attention 메커니즘 등에 대한 개념 질문에 답변합니다.

---

## 📁 파일 구조

```
StudentID_StudentName.zip
├─ models/
│ ├─ cnn.py
│ ├─ cnn2.py
│ └─ vit.py
├─ report.pdf
├─ problem_1.py
├─ problem_2.py
├─ problem_3.py
├─ problem_4.py
└─ utils.py

```


---

🖼️ 실행 결과 (예시)  
- **학습 곡선 비교**: CNN vs Modern CNN vs ViT (Train/Val Accuracy & Loss)  
- **최종 성능 표**: Top-1/Top-5 Accuracy, 파라미터 수, 추론 시간  
- **오분류 사례 시각화**: Confusion Matrix, Misclassified Samples  


---

⚙️ 실행 환경
- Python 3.10+
- PyTorch, torchvision, timm (선택)
- NumPy, Matplotlib, scikit-learn
- OpenCV-Python (데이터 로드/시각화 등 선택 사항)

---


## 📜 저작권 (Copyright)
본 과제물의 모든 코드와 내용의 저작권은 원 출제자이신 **김한울 교수님**께 있습니다.

Copyright © 2025 Hanul Kim. All Rights Reserved.
