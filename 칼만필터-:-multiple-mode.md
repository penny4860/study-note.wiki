## 1. MMAE

1) run each KF : ```x[i]```
2) likelihood : ```L[i]```
3) mode 별 확률
    * ```posterior[i] = L[i] * prior[i] / norm```
        * prior : 이전 step의 posterior를 사용
            * ```prior[i] = posterior[i](k-1) * transition```
4) combination
    * ```x = sum_over_i(x[i] * posterior[i])```

## 2. IMM

* MMAE는 각 mode가 독립적으로 연산
* IMM은 step초기의 각 mode별 interaction 과정을 추가
    * init state, init covariance
* 로직
    1) mixing probability(```T[i, j]```)를 구한다.
        * 이전 step에서 i, 현재 step에서 j 일 확률
    2) 모드별로 init state, init covariance를 구한다.
        * ```x[j] = sum_over_i(x[i](k-1) * T[i, j])```
        * ```P[j]```
    3) MMAE를 수행

