
# 1. 정리

## 요약

<img src="https://gaussian37.github.io/assets/img/dl/concept/mobilenet_v2/1.png" width=400> 

* Linear Bottleneck + Inverted Residual 기반의 경량화 모델을 구현
    * ```input[H, W, F]``` -> ```(1x1, relu, bn)[H, W, 3F]``` -> ```(dconv3x3, relu, bn)[H, W, 3F]``` -> ```(1x1, bn)[H, W, F]``` -> ```residual```
    * shortcut connection은 this layer끼리 ```[H, W, F]```
    * expanded layer에서는 dconv로 연산량을 최소화
    * narrow layer에서는 relu를 삭제
* resnet과의 차이점
    * <img src="https://lh3.googleusercontent.com/proxy/zffoRZ5bFDiGPstQzpW-KY2B-IAmzqmrt6t7i94rjuLf3KP4bsiE8kSS0wVryBRDpiGYl7xCksJ9u4YEXMKrvPUC_dv6PO2okYR1EMCIpEwjeubLP2PzID0_d5MwIyLawOpu1GgY-6tcUYxtM-MVKkuYeKn96Hw">
    * Linear Bottleneck
        * shortcut addition 이후에 relu를 삭제 (Linear)
    * Inverted Residual
        * resnet의 residual과는 반대로 1x1으로 채널을 늘리고 시작


## 질문

# 2. 내용

### 3.1. Depthwise Separable Convolutions

* standard convolution
    * ```c_in x (3x3) x c_out```
* depthwise separable convolution
    * dwise : ```c_in x (3x3)```
    * point wise : ```c_in x (1x1) x c_out```

### 3.2. Linear Bottleneck

* resnet에서의 bottleneck
    * shortcut addition 이후에 relu를 수행
* Linear bottleneck
    * shortcut addition 이후에 relu를 삭제
    * relu(non linear activation)가 information을 삭제하는 것을 막는 효과

### 3.3. Inverted Residuals

* resnet 에서의 residual
    * ```(1x1)```으로 channel을 축소시키고, ```(3x3)``` filter를 수행
    * standard (3x3)의 연산량을 줄이기 위한 구조
* Inverted Residuals
    * ```(1x1)```으로 channel을 expand, ```dwise-(3x3)``` filter를 수행

