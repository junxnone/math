-----

| Title     | 优化理论 一阶方法与随机梯度 AdaGrad与RMSProp                      |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:43:55Z`                              |
| Updated @ | `2026-12-17T01:26:38Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/319) |

-----

# AdaGrad RMSProp

AdaGrad 与 RMSProp
是自适应学习率方法：为**每个参数**单独调整步长，历史梯度大的参数步长小，梯度小的参数步长大。它们解决了统一学习率难以兼顾稀疏特征与稠密特征的问题，并是
Adam 的前身。基础见 [梯度下降](0317_优化理论_一阶方法与随机梯度_梯度下降.md)。

## AdaGrad

累积历史梯度的平方和，用它的平方根归一化：

$$
\\mathbf{G}*k=\\mathbf{G}*{k-1}+\\mathbf{g}\_k\\odot\\mathbf{g}*k,\\qquad\\mathbf{x}*{k+1}=\\mathbf{x}\_k-\\frac{\\eta}{\\sqrt{\\mathbf{G}\_k}+\\epsilon}\\odot\\mathbf{g}\_k
$$

其中：

  - $\\mathbf{g}\_k=\\nabla f(\\mathbf{x}\_k)$ 是梯度，$\\odot$
    是逐元素乘积，平方、开方与除法都按元素进行
  - $\\mathbf{G}\_k$：每个参数到目前为止梯度平方的累计和
  - $\\eta$：全局学习率，$\\epsilon\\sim10^{-8}$ 防止除零

直觉：经常出现大梯度的参数（稠密特征）累积的 $G$ 大，有效学习率 $\\eta/\\sqrt G$
小；很少更新的参数（稀疏特征，如罕见词）有效学习率大，一旦出现就能大步更新。这等价于一个**对角预条件**，近似用
$\\mathrm{diag}(\\sum\\mathbf{g}\\mathbf{g}^\\top)^{-1/2}$ 缩放梯度（见
[特殊矩阵](0221_线性代数_Matrix_特殊矩阵.md)）。

## AdaGrad 的问题

$\\mathbf{G}\_k$ 单调递增，有效学习率不断衰减到接近
0，训练后期几乎停止更新，对非凸（深度网络）问题尤其不利。理论上对凸问题的遗憾界
$O(\\sqrt T)$ 与最优预条件相比只差常数，在稀疏数据上很优秀。

## RMSProp

用指数滑动平均代替累加，遗忘较远的历史：

$$
\\mathbf{s}*k=\\rho,\\mathbf{s}*{k-1}+(1-\\rho),\\mathbf{g}\_k\\odot\\mathbf{g}*k,\\qquad\\mathbf{x}*{k+1}=\\mathbf{x}\_k-\\frac{\\eta}{\\sqrt{\\mathbf{s}\_k}+\\epsilon}\\odot\\mathbf{g}\_k
$$

其中 $\\rho\\in\[0,1)$ 是衰减率（常取 $0.9$ 或 $0.99$），$\\mathbf{s}\_k$
是梯度平方的滑动平均，估计的是梯度的二阶矩
$\\mathbb{E}\[g^2\]$。分母近似梯度的均方根（RMS），因此名为
RMSProp。更新步长大致与梯度“相对大小” $g/\\mathrm{RMS}(g)$ 成正比，量级约为
$\\eta$：不管梯度绝对大小，每步变化接近 $\\eta$。这使得不同层、不同尺度的参数得到相近的更新幅度。

## 对比

| 方法      | 二阶矩估计            | 有效学习率      | 适用                                                        |
| ------- | ---------------- | ---------- | --------------------------------------------------------- |
| SGD     | 无                | 固定 $\\eta$ | 简单、泛化好                                                    |
| AdaGrad | 累加 $\\sum g^2$   | 单调下降       | 凸、稀疏特征（NLP、推荐）                                            |
| RMSProp | 滑动平均             | 自适应，不衰减到 0 | 非凸、RNN                                                    |
| Adam    | 一阶 + 二阶滑动平均，偏差修正 | 自适应 + 动量   | 默认选择（见 [Adam 与 AdamW](0320_优化理论_一阶方法与随机梯度_Adam与AdamW.md)） |

表中依次为方法、二阶矩估计方式、有效学习率与适用。结论：RMSProp 修复了 AdaGrad 的学习率衰减，加入动量与偏差修正就是 Adam。

## 例子

某参数的梯度序列 $g=(1,1,1,1)$：AdaGrad $G\_k=k$，步长 $\\frac{\\eta}{\\sqrt
k}$：$\\eta,0.71\\eta,0.58\\eta,0.5\\eta$；RMSProp（$\\rho=0.9$）$s\_k\\to1$，步长趋于常数
$\\eta$。若某参数大部分时间梯度为 0、偶尔为 1，AdaGrad 在出现时给予较大的步长（因 $G$ 小）。

## 实践

  - RMSProp 的默认超参：$\\eta=10^{-3}$，$\\rho=0.9$，$\\epsilon=10^{-8}$（可更大如
    $10^{-6}$ 提升稳定）
  - $\\epsilon$ 放在平方根外/内会产生细微差别；$\\epsilon$ 过小导致梯度很小的参数步长爆炸
  - 自适应方法对尺度变化不敏感，但对计算图中的噪声较敏感；可配合梯度裁剪（见
    [梯度裁剪](0322_优化理论_一阶方法与随机梯度_梯度裁剪.md)）
  - 仍需学习率调度（见 [学习率调度](0321_优化理论_一阶方法与随机梯度_学习率调度.md)）

## 与二阶方法的联系

AdaGrad 的 $\\mathrm{diag}(\\sum\\mathbf{g}\\mathbf{g}^\\top)$ 近似 Fisher
信息或 Gauss–Newton 矩阵的对角线（见 [Fisher 信息与 Cramer-Rao
界](0290_数理统计_点估计_Fisher信息与Cramer_Rao界.md)、[Gauss-Newton](0326_优化理论_二阶方法与拟牛顿_Gauss_Newton.md)）。Shampoo、K-FAC
等方法使用更完整的矩阵预条件，是 AdaGrad 的全矩阵推广。

## 应用

  - 词向量训练（GloVe 使用 AdaGrad）、稀疏线性模型与点击率预估
  - RMSProp：强化学习（DQN 早期）、RNN 训练
  - 为 Adam、Adadelta、Adafactor 等奠定基础

## Reference

  - Duchi, Hazan & Singer (2011). Adaptive Subgradient Methods for
    Online Learning and Stochastic Optimization
  - Tieleman & Hinton (2012). Lecture 6.5 — RMSProp, COURSERA: Neural
    Networks for Machine Learning
  - [Stochastic gradient descent: AdaGrad, RMSProp -
    Wikipedia](https://en.wikipedia.org/wiki/Stochastic_gradient_descent#AdaGrad)
