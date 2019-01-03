3d model 구현 참고용 (한국어 블로그)

http://cdm98.tistory.com/35?fbclid=IwAR1I5SFcTjqq_2Q8nYGCQN0NgR01VKDEqJnnRVE2se_fZWQyFdpvMM4zNMY

Abstract
- 이 논문에서는 띄엄띄엄 레이블링된 입체 이미지(sparsely annotated volumetric images)로부터 학습하는 3D segmentation 모델을 제시합니다. 여기서 띄엄띄엄 레이블링된 입체 이미지가 강조된 것은 segmentation task의 ground truth는 매우 만들기 어렵고 원하는 데이터를 얻기 어려우므로 비교적 적은 수의 데이터만 가지고 학습할 수 있기 때문입니다.
- 이전에 제시된 u-net에서 2D 연산을 3D로 확장시킨 네트워크입니다.
- 학습 과정에서 효율적인 data augmentation을 위해 elastic deformation을 가합니다.
- End-to-end로 학습될 뿐만 아니라 pre-trained network이 요구되지 않습니다.

