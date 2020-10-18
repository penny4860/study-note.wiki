
## 방법들

1) 넷플릭스 논문 (Variational Low Rank Multinomials for Collaborative Filtering with Side-Information) 에서의 방식
	* item latent vector와 item tag latent vector를 summation
	* 알고리즘
		1) item sparse vector -> item latent vector
		2) tag sparse vector -> tag latent vector
		3) 두 latent vector를 summation
		4) 최종 latent vector로 item vector를 예측
2) Semi-AutoEncoder 구조
	* Hybrid Collaborative Recommendation via Semi-AutoEncoder
	* input vector에 user/item profile 정보를 concat
3) Hybrid Recommender System based on Autoencoders
	* 2)논문과 비슷한데 side information vector를 hidden layer에도 concat한다.


