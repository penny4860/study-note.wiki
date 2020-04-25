
# 정리

<img src=https://www.researchgate.net/profile/Zhe_He2/publication/337683227/figure/fig3/AS:831789446737920@1575325466024/The-scaled-dot-product-attention-and-multi-head-self-attention.png width=550 />

* 입력 : X
	* ```(t,d)-shaped```
	* 문장내부의 t개의 단어 임베딩
* 출력 : Z
	* ```(t,d)-shaped```
	* 문장내부의 t개의 단어 임베딩
	* 문장내 다른 단어와의 관계도가 추가된 새로운 임베딩

# 내용

* X -> Q, K, V
	* 입력 matrix X를 Q, K, V로 generation
	* 이 과정은 여러 head에 대해서 공통으로 수행

1) Head 별로 Q, K, V를 다시 generation
2) Head 별로 scaled dot-product attention
	* attention matrix가 head 숫자만큼 있다.
	* ```h * (t,d)-shaped```
3) Concat
	* ```(t, h*d)-shaped```
4) Linear
	* weight matrix를 곱한다.





