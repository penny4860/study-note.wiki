

# 1. 정리

## 요약


## 질문

* FLOPS 는 정확히 어떤 연산을 count하는 걸까?
* 읽어볼 논문
	* mnasnet
	* Do better imagenet models transfer better?
	* Proxylessnet



# 2. 내용

## 1. Introduction

* Compound Scaling
	* ConvNet의 크기(scale)를 키우는 방법은 3가지가 있다.
		* resolution / depth / width(filter 숫자)
	* 기존의 연구들은 Network의 크기를 키우기위해 1가지 방식만을 고려.
	* 본 논문에서는 3가지 요소각각의 fixed scaling coefficient를 정하고, 이들을 동시에 scale up.
	* 직관적 설명
		* ```resolution```이 커지면
		* 더 큰 receptive field가 필요하다. --> ```depth```를 키워야 함.
		* 더 많은 pattern을 capture해야함 --> ```width```를 키워야 함.

* EfficientNet
	* NAS로 baseline network를 찾고
	* compound scaling으로 모델의 complexity를 높임.
	* ImageNet에서 SOTA
	* 다른 classification task에서도 SOTA의 성능을 보임

## 2. Related Work

* ConvNet Accuracy
	* ImageNet Task를 타겟으로 Convnet 모델을 개발
	* 다른 classification task에서도 높은 성능을 보임
	* 다른 CV task (object detection)에서도 높은 성능을 보임.

* ConvNet Efficiency
	* squeezenet 계열
	* mobilenet 계열
	* shufflenet 계열
	* NAS로 찾은 모델 
		* mnasnet
		* proxylessnas

* model scaling
	* ConvNet의 스케일을 어떻게 높일것인가?


## 3. Compound Scaling



