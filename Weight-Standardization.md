출처: https://www.facebook.com/groups/TensorFlowKR/permalink/870679696606423/

Weight Standardization이란 논문입니다.

* 기존 Group norm의 경우, BN이 batch size가 작아지면 성능이 매우 안좋아지기 때문에 batch size에 관계없이 성능이 일정하게 나오도록 하는 normalization방법이라 할 수 있습니다.

* 하지만 batch size를 키울 수 있는 상황이라면, BN이 GN보다 성능이 더 좋습니다.

* 이 논문은, weight를 standardization함으로써, batch size가 작더라도 성능이 BN처럼 (batch size가 큰상황) 나오도록 하는 논문입니다.

* GN뿐만 아니라, 다른 normalization들과도 결합했을때 성능이 좋아집니다. 근데 GN이나 LN과 궁합이 잘 맞는것같습니다.

* image classification, object detection, instance segmentation, video recognition, semantic segmentation, point cloud recognition에 대해서 성능을 검증했습니다.

* 코드도 심플하며, tensorflow & pytorch 모두 구현되어있습니다.

Paper : https://arxiv.org/pdf/1903.10520.pdf

Code : https://github.com/joe-siyuan-qiao/WeightStandardization