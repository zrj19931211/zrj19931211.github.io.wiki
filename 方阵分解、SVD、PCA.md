### 关于特征向量和特征值
定义：<img src="http://chart.googleapis.com/chart?cht=tx&chl=Av={\lambda}v">

其中v为特征向量，λ为特征值。


通俗理解：对向量v做矩阵A的变换得到一个新的向量，如果这个向量与原向量共线，那么向量v称为矩阵A的一个特征向量，特征值为λ。

注意：
1. 只有方阵才有特征向量这些，也很明显，矩阵乘一个向量得到一个同维的向量，那矩阵只能是仿真。

***

### 关于方阵分解
对于方阵A，如果能找到一组互不共线的特征向量组成Q，那么有<img src="http://chart.googleapis.com/chart?cht=tx&chl=AQ=Q\sum{}">，即<img src="http://chart.googleapis.com/chart?cht=tx&chl=A=Q\sum{}Q^{-1}">

> 备忘：对于方阵，不共线=满秩=可逆

注意：
1. 不清楚什么情况下能找到这组特征向量，但是实对称矩阵是可以的。

***
### 关于SVD
以上分解方法只能用于方阵，对于矩阵A，可以构造对称方阵<img src="http://chart.googleapis.com/chart?cht=tx&chl=A^{T}A">，这个是个对称方阵，所以有一组单位正交向量v满足：

<img src="http://chart.googleapis.com/chart?cht=tx&chl=(A^{T}A)v_{i}={\lambda}_{i}v_{i}">

令<img src="http://chart.googleapis.com/chart?cht=tx&chl=u_{i}=Av_{i}/\sqrt{\lambda}_{i}">
，所以有<img src="http://chart.googleapis.com/chart?cht=tx&chl=u_{i}^Tu_{j}=v_{i}^T((A^TA)v_{j})/\sqrt{{\lambda}_{i}{\lambda}_{j}}=\sqrt{{\lambda}_{j}}v_{i}^Tv_{j}/\sqrt{{\lambda}_{i}}">

可以看出u也是一组单位正交向量。拓展一下维度，有

<img src="http://chart.googleapis.com/chart?cht=tx&chl=AV=U\Sigma{}">

而V又是单位正交矩阵，等式同时右乘<img src="http://chart.googleapis.com/chart?cht=tx&chl=V^T">，有

<img src="http://chart.googleapis.com/chart?cht=tx&chl=A=U\Sigma{}V^T">

另一种写法，（下面那个k是矩阵的秩，只会有k个非零σ）

<img src="http://chart.googleapis.com/chart?cht=tx&chl=A=\sum_{i}^{k}\sigma_{i}u_{i}v_{i}^T">

个人理解：因为v和u都是单位向量，因此<img src="http://chart.googleapis.com/chart?cht=tx&chl=u_{i}v_{i}^T">得到的矩阵F范数（L2范数）也是1，那么不难联想<img src="http://chart.googleapis.com/chart?cht=tx&chl=\sigma_{i}">越大，这个项<img src="http://chart.googleapis.com/chart?cht=tx&chl=\sigma_{i}u_{i}v_{i}^T">越重要。


***
### 关于PCA





