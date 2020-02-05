### 关于特征向量和特征值
定义：<img src="http://chart.googleapis.com/chart?cht=tx&chl=Av={\lambda}v">

其中v为特征向量，λ为特征值。


通俗理解：对向量v做矩阵A的变换得到一个新的向量，如果这个向量与原向量共线，那么向量v称为矩阵A的一个特征向量，特征值为λ。

问题：
1. 什么矩阵拥有特征向量，拥有多少？

***

### 关于方阵分解
对于方阵A，如果能找到一组互不共线的特征向量组成Q，那么有<img src="http://chart.googleapis.com/chart?cht=tx&chl=AQ=Q\sum{}">，即<img src="http://chart.googleapis.com/chart?cht=tx&chl=A=Q\sum{}Q^{-1}">

> 备忘：对于方阵，不共线=满秩=可逆

问题：
1. 一定能找到这组不共线的特征向量吗？什么情况下能？
2. 为什么特征值越大，这个特征向量越重要？
_答：方阵分解，意味着要复原，要用分解后的特征向量跟特征值相乘得到原方阵。仔细想想，不难发现，特征值越大，其实是说明对应特征向量方向上的方差较大。放弃特征值（方差）较小的特征向量，对原方阵不会产生太大影响，因此其到了压缩、降维的作用。这也就是PCA的思想，方差较大的方向能够更好地表示数据。_

***
### 关于SVD
以上分解方法只能用于方阵，对于矩阵A，可以构造对称方阵<img src="http://chart.googleapis.com/chart?cht=tx&chl=A^{T}A">，并有<img src="http://chart.googleapis.com/chart?cht=tx&chl=(A^{T}A)v={\lambda}v">，所以有<img src="http://chart.googleapis.com/chart?cht=tx&chl=A=U\sum{}V^{T}">

（其中的原理以后分解。）









（重新写...）




