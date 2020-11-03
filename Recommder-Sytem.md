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

* 추천
    * [Neural Collaborative Autoencoder](https://github.com/penny4860/study-note/wiki/Neural-Collaborative-Autoencoder)
    * [Wide & Deep](https://github.com/penny4860/study-note/wiki/%5B%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0%5D-Wide-&-Deep-learning-for-recommender-system)
    * [CF](https://github.com/penny4860/study-note/wiki/%5B%EC%B6%94%EC%B2%9C%5D-Collaborative-Filtering)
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
* 기타
    * [continuous feature를 normalize하는 방법](https://github.com/penny4860/study-note/wiki/%5B%EC%B6%94%EC%B2%9C%5D-Continuous-Feature-Value%EB%A5%BC-normalize-%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)
    * [추천알고리즘 평가지표](https://github.com/penny4860/study-note/wiki/%EC%B6%94%EC%B2%9C%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98-%ED%8F%89%EA%B0%80%EC%A7%80%ED%91%9C)




