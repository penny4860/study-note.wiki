* CF를 사용하게 되면 모든 user 임베딩을 user id별로 갖고있어야 되는데.. 그날 새로 온 user는 추천을 못하는건가?
    * user id별로 임베딩을 만드는 구조가 아니라, input items을 입력했을 때 user 임베딩이 나오는 구조가 되어야 함.
* AE를 CF에 어떻게 적용하는거지?
    * input : sparse item vector ```(n_items, )```
        * user의 interaction 정보 : item 별 rating
    * output : pred item vector ```(n_items, )```
        * user의 예측 item별 예측 score
