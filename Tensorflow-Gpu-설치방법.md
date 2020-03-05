


* nvidia driver 설치
* cuda
* cudnn
* '.bashrc' file. 을 열어서 LD_LIBRARY_PATH 를 설정
	* https://github.com/tensorflow/tensorflow/issues/26209#issuecomment-502547381
	* export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda-10.0/lib64/
	* export PATH=$PATH:/usr/local/cuda-10.0/bin
		* 여기까지 해야 nvcc 커맨드가 동작함.

* (Trouble Shooting) : keras 에서 tensorboard 콜백을 사용할때 ```CUPTI```관련 에러가 난다.
	* ```E tensorflow/core/platform/default/device_tracer.cc:68] CUPTI error: CUPTI could not be loaded or symbol could not be found.```
	* '.bashrc' file 에 path 추가할면 해결됨
		* ```export LD_LIBRARY_PATH=/usr/local/cuda/extras/CUPTI/lib64:$LD_LIBRARY_PATH```
		* 참고자료 : https://stackoverflow.com/questions/56860180/tensorflow-cuda-cupti-error-cupti-could-not-be-loaded-or-symbol-could-not-be
