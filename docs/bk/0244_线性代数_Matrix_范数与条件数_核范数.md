-----

| Title     | 线性代数 Matrix 范数与条件数 核范数                              |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:04Z`                              |
| Updated @ | `2026-12-16T10:11:04Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/244) |

-----

# 核范数

核范数（nuclear norm，也叫迹范数）是矩阵所有奇异值之和。它是矩阵秩的最佳凸松弛，在低秩矩阵恢复（矩阵补全、鲁棒
PCA）中起着类似向量 $\\ell\_1$ 范数促进稀疏的作用。其他矩阵范数见 [Frobenius
范数与谱范数](0243_线性代数_Matrix_范数与条件数_Frobenius范数与谱范数.md)。

## 定义

$$ \\lVert
A\\rVert\_\*=\\sum\_{i=1}^{\\min(m,n)}\\sigma\_i(A)=\\mathrm{tr}\\bigl(\\sqrt{A^\\top
A}\\bigr) $$

其中 $\\sigma\_i$ 是 $A$ 的奇异值（见 [SVD](0012_线性代数_SVD.md)），$\\sqrt{A^\\top
A}$ 是半正定平方根。核范数是谱范数的对偶范数：

$$ \\lVert A\\rVert\_\*=\\max\_{\\lVert B\\rVert\_2\\le1}\\langle
A,B\\rangle $$

其中 $\\langle A,B\\rangle=\\mathrm{tr}(A^\\top B)$。

## 与秩和 $\\ell\_1$ 的类比

| 向量                                                     | 矩阵（奇异值向量）                    |
| ------------------------------------------------------ | ---------------------------- |
| $\\ell\_0$：非零元个数                                       | 秩：非零奇异值个数                    |
| $\\ell\_1$：$\\sum\\lvert x\_i\\rvert$（$\\ell\_0$ 的凸松弛） | 核范数：$\\sum\\sigma\_i$（秩的凸松弛） |
| $\\ell\_2$                                             | Frobenius 范数                 |
| $\\ell\_\\infty$                                       | 谱范数                          |

表中左列是向量情形，右列是把矩阵的奇异值向量看作“向量”后的对应。结论：最小化秩是 NP
难的非凸问题，核范数是它在谱范数单位球上的凸包，可用凸优化求解（见
[凸集与凸函数](0077_优化理论_凸集与凸函数.md)）。

## 近端算子：奇异值软阈值

核范数的近端映射有闭式解：

$$
\\mathrm{prox}*{\\tau\\lVert\\cdot\\rVert*\*}(A)=U,\\mathrm{diag}\\bigl((\\sigma\_i-\\tau)\_+\\bigr)V^\\top
$$

其中 $A=U\\Sigma V^\\top$ 是 SVD，$(x)\_+=\\max(x,0)$，$\\tau\>0$
是阈值。含义：把所有奇异值减去 $\\tau$，不足 0
的置零。这就是奇异值阈值（SVT）算法的核心，每次迭代都要做一次 SVD。

## 矩阵补全

$$ \\min\_X\\ \\lVert X\\rVert\_\*\\quad\\text{s.t.}\\
X\_{ij}=M\_{ij},\\ (i,j)\\in\\Omega $$

其中 $\\Omega$ 是已观测的位置集合，$M$ 是观测值。理论结果（Candès–Recht）：若 $M$ 秩为 $r$
且满足非相干性，只需观测约 $O(nr\\log^2n)$
个元素，就能以高概率精确恢复，这是推荐系统（Netflix
评分预测）的理论基础。

## 鲁棒 PCA

把矩阵分解为低秩加稀疏：

$$ \\min\_{L,S}\\ \\lVert L\\rVert\_\*+\\lambda\\lVert
S\\rVert\_1\\quad\\text{s.t.}\\ L+S=M $$

其中 $L$ 是低秩部分，$S$ 是稀疏的异常/前景，$\\lVert S\\rVert\_1$ 是元素绝对值之和，$\\lambda$
是权衡系数。典型应用是视频的背景（低秩）与运动目标（稀疏）分离。

## 与低秩分解的联系

$$ \\lVert X\\rVert\_\*=\\min\_{X=UV^\\top}\\tfrac12\\bigl(\\lVert
U\\rVert\_F^2+\\lVert V\\rVert\_F^2\\bigr) $$

其中 $U,V$ 是任意满足 $X=UV^\\top$ 的因子。这说明对因子做 $\\ell\_2$ 权重衰减，隐含地惩罚核范数，是 LoRA
等低秩训练中权重衰减促进低秩的原因之一。

## 应用

  - 推荐系统与矩阵补全、协同过滤
  - 视频背景建模、图像去噪与修复
  - 多任务学习：核范数正则使各任务共享低维表示
  - 系统辨识、相位恢复

## Reference

  - Candès & Recht (2009). Exact Matrix Completion via Convex
    Optimization
  - Recht, Fazel & Parrilo (2010). Guaranteed Minimum-Rank Solutions of
    Linear Matrix Equations via Nuclear Norm Minimization
  - [Matrix norm: Schatten norms -
    Wikipedia](https://en.wikipedia.org/wiki/Matrix_norm#Schatten_norms)
