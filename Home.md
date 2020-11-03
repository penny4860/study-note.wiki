# 질문

## Wide & Deep learning

* contextual information의 의미?
* user feature, contextual feature, impression feature의 정확한 의미
	* Youtube 논문에서의 서술을 참조해보자.
* memorization / generalization의 장, 단점을 정리해보자.
	* over generalization이면 뭐가 문제일까..
* cross product transformation 수식
* pointwise ranking 모델인데 negative sample은 안쓰는 건가?
	* 아니면 positive sample 1개이고 나머지는 모두 negative로?
* Factorization Machine은 뭘까?

## Neural Collaborative Autoencoder

* user profile을 CF에 어떻게 결합하는지 알아보자 (20)
* item description 정보를 CF에 어떻게 결합하는지 알아보자 (37, 38)
	* side information 을 결합하는 방식
* low-rank representation 에서 rank의 의미
* sparse한 user에게만 DA를 하는 이유?
* DA과정에서 dropout한 item도 원래의 score를 맞추도록 학습하는 건가?


## AE기반 CF

* ```BCEWithLogitsLoss``` 를 사용하는 방법과 ```loss = -torch.mean(torch.sum(F.log_softmax(logits, 1) * labels, -1))```의 차이? 

## Deep Learning Based Sequential Reco.

* uniform sampling을 negative sample을 random으로 정하는 건가?
* additional sampling은 (26) 논문의 내용을 확인해 보자.
* (9) : 추천의 다양성을 추구한 논문 리뷰
* 서로다른 behavior type을 결합하는 방법을 조사.
	* 54
	* (37) : session을 target / supporting sequence로 분할해서 어떻게 쓰는 걸까?
	* 테이블2
* (image, text description)를 포함하는 방식을 조사해보자.
* user context 정보를 추가하는 방식을 확인
	* ARNN (71)
	* (56) : user의 behavior sequence를 입력으로 user representation을 어떻게 학습했는지 리뷰
    * 테이블2
* 평가 metric
    * recall / MRR / map / ndcg 에 대해서 정리해보자.
* 43번 논문에서의 임베딩 방식 조사
* NLP에서는 negative sampling을 어떻게 쓰는지 조사.

## GRU4Rec

* original GRU는 ```input vector``` / ```hidden vector```를 입력 받는다. 그림 1에서의 구조대로라면 3개를 입력받는건가?
* ```3.1.1 Session-Parallel mini-batches``` 에서 BTPP를 안쓰고 1-step으로만 학습하면 hidden layer끼리의 weight는 업데이트를 못하는거 아닌가? (Fig. 2)
* Item-kNN이 어떤건지 모르겠다. 조사해보자.



# 목차

* [문서정리](https://github.com/penny4860/study-note/wiki/%EB%AC%B8%EC%84%9C%EC%A0%95%EB%A6%AC)
* 금융
    * [마연금](https://github.com/penny4860/study-note/wiki/%EB%A7%88%EB%B2%95%EC%9D%98-%EC%97%B0%EA%B8%88-%EA%B5%B4%EB%A6%AC%EA%B8%B0)
    * [연금저축 포폴](https://github.com/penny4860/study-note/wiki/%EC%97%B0%EA%B8%88%EC%A0%80%EC%B6%95-%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4)
    * [포폴](https://github.com/penny4860/study-note/wiki/%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4)
    * [4계절 포트폴리오](https://github.com/penny4860/study-note/wiki/4%EA%B3%84%EC%A0%88-%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4)
* 논문리뷰
    * [MobileNetV2](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-MobilenetV2:-Inverted-Residuals-and-Linear-Bottlenecks)
    * [mNasNet](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-:-MnasNet-%EA%B5%AC%EC%A1%B0)
    * [Yolo-v3](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-YOLOv3-:-An-Incremental-Improvement)
    * [Retinanet](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-:-Focal-Loss-for-Dense-Object-Detection-(Retinanet))
    * [EfficientDet](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-EfficientDet-:-Scalable-and-Efficient-Object-Detection)
    * [Boosting Standard Classification Architectures Through a Ranking Regularizer](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-Boosting-Standard-Classification-Architectures-Through-a-Ranking-Regularizer)
    * [EfficientNet](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-EfficientNet)
    * [In defense of the triplet loss for person re identification](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-In-defense-of-the-triplet-loss-for-person-re-identification)
* 딥러닝
    * [Multi-Head-Attention](https://github.com/penny4860/study-note/wiki/Multi-Head-Attention)
    * [Scaled-Dot-Product-Attention](https://github.com/penny4860/study-note/wiki/%ED%95%9C%EA%B5%AD%EC%96%B4-%EC%9E%84%EB%B2%A0%EB%94%A9-:-5.5.1-Scaled-Dot-Product-Attention)
    * [Attention : seq2seq](https://github.com/penny4860/study-note/wiki/Attention-:-seq2seq)
    * [Batch Norm](https://github.com/penny4860/study-note/wiki/%5B%EB%94%A5%EB%9F%AC%EB%8B%9D%5D-BatchNorm)
    * [Hyper parameter setting](https://github.com/penny4860/study-note/wiki/%5B%EB%94%A5%EB%9F%AC%EB%8B%9D%5D-Hyper-parameter-setting-:-mNasnet,-Efficientnet)
    * [Optimization 방법 정리](https://github.com/penny4860/study-note/wiki/%5B%EB%94%A5%EB%9F%AC%EB%8B%9D%5D-Optimization-%EB%B0%A9%EB%B2%95-%EC%A0%95%EB%A6%AC)
    * [Text Classification](https://github.com/penny4860/study-note/wiki/Text-Classification)
    * [Image Dataset](https://github.com/penny4860/study-note/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B)
    * [Google Colab](https://github.com/penny4860/study-note/wiki/%EA%B5%AC%EA%B8%80-colab)
* Tensorflow
    * [Tensorflow 설치](https://github.com/penny4860/study-note/wiki/Tensorflow-Gpu-%EC%84%A4%EC%B9%98%EB%B0%A9%EB%B2%95)
    * [Tensorflow 2.0](https://github.com/penny4860/study-note/wiki/Tensorflow-2.0)
    * [Tensorflow Serving](https://github.com/penny4860/study-note/wiki/Tensorflow-serving)
    * [Tensorflow Serving Deploy](https://github.com/penny4860/study-note/wiki/Tensorflow-Serving-Deploy-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4)
    * [Tensorflow JS 개발환경](https://github.com/penny4860/study-note/wiki/Tensorflow-JS-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD)
    * [1d-cnn-multi-layer 구조](https://github.com/penny4860/study-note/wiki/1d-cnn-multi-layer-%EA%B5%AC%EC%A1%B0)
* 추천
    * [Neural Collaborative Autoencoder](https://github.com/penny4860/study-note/wiki/Neural-Collaborative-Autoencoder)
    * [Wide & Deep](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-Wide-&-Deep-learning-for-recommender-system)
    * [CF](https://github.com/penny4860/study-note/wiki/Collaborative-Filtering)
    * [AE CF 에서 side information을 결합하는 방법](https://github.com/penny4860/study-note/wiki/AE-CF-%EC%97%90%EC%84%9C-side-information%EC%9D%84-%EA%B2%B0%ED%95%A9%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)
    * Cold Start 문제
        * [collaborative-filtering-and-deep-learning-based-recommendation-system-for-cold-start-items](https://github.com/penny4860/study-note/wiki/collaborative-filtering-and-deep-learning-based-recommendation-system-for-cold-start-items)
        * [Solving-Cold-Start-Problem-in-Large-scale-Recommendation-Engines:-A-Deep-Learning-Approach](https://github.com/penny4860/study-note/wiki/Solving-Cold-Start-Problem-in-Large-scale-Recommendation-Engines:-A-Deep-Learning-Approach)
    * [Deep Learning for Sequential Recommendation](https://github.com/penny4860/study-note/wiki/Deep-Learning-for-Sequential-Recommendation)
    * [Bert4Rec](https://github.com/penny4860/study-note/wiki/Bert4Rec)
    * [Contextual Self-Attention Network for User Sequential Recommendation](https://github.com/penny4860/study-note/wiki/CSAN:-Contextual-Self-Attention-Network-for-User-Sequential-Recommendation)
    * [Context-aware Sequential Recommendation](https://github.com/penny4860/study-note/wiki/Context-aware-Sequential-Recommendation)
    * [GRU4Rec](https://github.com/penny4860/study-note/wiki/GRU4Rec-:-Session-based-Recommendations-with-Recurrent-Neural-Networks)
    * [DeepFM](https://github.com/penny4860/study-note/wiki/DeepFM:-A-Factorization-Machine-based-Neural-Network-for-CTR-Prediction)
    * [Recommendation Systems with TensorFlow on GCP](https://github.com/penny4860/study-note/wiki/Recommendation-Systems-with-TensorFlow-on-GCP)
    * [continuous feature value를 normalize 하는 방법](https://github.com/penny4860/study-note/wiki/Continuous-Feature-Value%EB%A5%BC-normalize-%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)
* 장고
    * [rest api 구현과정](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-rest-api-%EC%95%B1%EA%B0%9C%EB%B0%9C%EC%88%9C%EC%84%9C)
    * [장고 구현 과정](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-%EC%9E%A5%EA%B3%A0-%EA%B5%AC%ED%98%84-%EA%B3%BC%EC%A0%95)
        * [Form](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-Form)
        * [Template](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-Template)
        * [View](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-View)
        * [Model](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-%EB%AA%A8%EB%8D%B8)
    * [Image Display 앱](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-Image-Display-%EC%95%B1)
    * [Image Upload 앱](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-Image-Upload-%EC%95%B1)
    * [Search 앱](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-Search-%EC%95%B1)
    * [Index page 구현](https://github.com/penny4860/study-note/wiki/%5B%EC%9E%A5%EA%B3%A0%5D-index-page-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)
* 기타
    * [Docker 개념](https://github.com/penny4860/study-note/wiki/Docker)
    * [Docker note](https://github.com/penny4860/study-note/wiki/Docker-note)
    * [Frontend](https://github.com/penny4860/study-note/wiki/Frontend)
    * [HTML5](https://github.com/penny4860/study-note/wiki/HTML5-%ED%83%9C%EA%B7%B8)
    * [Pycharm](https://github.com/penny4860/study-note/wiki/Pycharm-%EB%8B%A8%EC%B6%95%ED%82%A4)
    * [맥북](https://github.com/penny4860/study-note/wiki/macbook)
    * [Rest API](https://github.com/penny4860/study-note/wiki/Rest-API)
    * [visual studio code](https://github.com/penny4860/study-note/wiki/visual-studio-code)
    * [추천알고리즘 평가지표](https://github.com/penny4860/study-note/wiki/%EC%B6%94%EC%B2%9C%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98-%ED%8F%89%EA%B0%80%EC%A7%80%ED%91%9C)
    * [칼만필터 : single mode](https://github.com/penny4860/study-note/wiki/%EC%B9%BC%EB%A7%8C%ED%95%84%ED%84%B0-:-single-mode)
    * [칼만필터 : multiple mode](https://github.com/penny4860/study-note/wiki/%EC%B9%BC%EB%A7%8C%ED%95%84%ED%84%B0-:-multiple-mode)




