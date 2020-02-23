
* 물체의 위치를 Gaussian 분포를 갖는 random 변수로 모델링
    * random 변수 : ```mean, cov```를 갖는다.
    * mean : random 변수의 대표값
    * cov : random 변수의 불확실한 정도
* random 변수
    * predict 위치 : ```x(k+1, k), P(k+1, k)```
    * 관측도메인의 predict : ```z(k+1, k), S```
        * ```S = HPH + R```
    * posterior 위치 : ```x(k+1, k+1), P(k+1, k+1)```
* Likelihood
    * ```L(theta | x) = P(X=x | theta)```
    * 가설과 관측이 일치하는 정도를 수치화
        * 가설 : 확률 분포의 모수 (theta)
        * 관측 : 확률 분포의 표집합 (x)
    * KF 에서의 Likelihood
        * 가설 : ```z(k+1, k), S```
        * 관측 : ```z```
        * 0-mean으로 변환
            * 가설 : ```0, S```
            * 관측 : ```z-z(k+1,k)``` = ```y```
        * Likelihood
            * ```P(X=y | S)```의 출력

