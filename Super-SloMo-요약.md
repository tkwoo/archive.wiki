제목: Super SloMo: High Quality Estimation of Multiple Intermediate frames for video Interpolation
저자: Huaizu Jiang - UMass amherst (어디지..?) 메일이 edu인거보니 학교인가봄

요약

* 공간적, 시간적으로 일관성 있는 video seq 추정. fully CNN을 이용한 다양한 길이의 멀티프레임 보간법을 제안. motion interpretation 과 occlusion reasoning이 joint 모델 생성.
  1. 입력 이미지 사이의 bi-directional optical flow를 Unet으로 계산.<br>
    a. 이 flow는 중간 flow를 계산하기 위해 각 시간 스텝에서 선형 결합된다.<br>
    b. 이 flow는 locally smooth 영역에서만 잘 동작하고<br>
    c. boundary 영역에서는 아티팩트를 만든다.<br>
  2. 예측된 flow를 refine하기 위해 다른 Unet을 사용함.
  3. 2번의 unet에서는 soft visibility map을 예측한다.
* 위 절차를 통해 두개의 이미지가 중간 프레임으로 융합됨
* visibility map을 적용함으로써 occluded pixel 의 간섭을 제외할 수 있음
* time independent하기 때문에 많은 중간 프레임을 생성할 수 있음
* 1,132개의 240-fps video를 이용해서 학습함. 총 300K frame