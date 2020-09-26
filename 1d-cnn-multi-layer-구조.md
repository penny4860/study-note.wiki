# 1d cnn multi layer 구조

* 1d-cnn
	* input Tensor 구조
		* (N ,C, H)
	* Kernel 구조
		* (C, out_channel, ksize)
	* output Tensor 구조
		* (N, out_channel, H)
* 1d-pooling
	* input Tensor 구조
		* (N ,out_channel, H)
	* output Tensor 구조
		* (N, out_channel, H/2)
* 1d-cnn, 1d-pooling Layer를 계속 붙인다.



