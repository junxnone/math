-----

| Title     | 数理统计 回归分析 岭回归与Lasso                                 |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:32:11Z`                              |
| Updated @ | `2026-12-16T10:32:11Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/296) |

-----

# 岭回归与 Lasso

岭回归（Ridge）与 Lasso 是在最小二乘回归上加正则项的两种方法：前者惩罚系数的 $L^2$ 范数，后者惩罚 $L^1$
范数。它们通过牺牲一点偏差来降低方差、应对多重共线性与高维问题，Lasso 还能自动做特征选择。普通最小二乘见
[最小二乘](0006_数理统计_回归分析_最小二乘进阶.md)。

## 目标函数

线性模型 $\\mathbf{y}\\approx X\\boldsymbol\\beta$，设计矩阵
$X\\in\\mathbb{R}^{n\\times d}$：

$$ \\text{岭：}\\ \\min\_{\\boldsymbol\\beta}\\
\\lVert\\mathbf{y}-X\\boldsymbol\\beta\\rVert\_2^2+\\lambda\\lVert\\boldsymbol\\beta\\rVert\_2^2,\\qquad\\text{Lasso：}\\
\\min\_{\\boldsymbol\\beta}\\
\\tfrac12\\lVert\\mathbf{y}-X\\boldsymbol\\beta\\rVert\_2^2+\\lambda\\lVert\\boldsymbol\\beta\\rVert\_1
$$

其中 $\\lambda\\ge0$
是正则化强度，$\\lVert\\boldsymbol\\beta\\rVert\_1=\\sum\\lvert\\beta\_j\\rvert$。$\\lambda=0$
退化为普通最小二乘，$\\lambda\\to\\infty$ 时所有系数趋于
0（截距通常不惩罚，且特征需先标准化）。等价的约束形式：$\\lVert\\boldsymbol\\beta\\rVert\_2\\le
t$ 或 $\\lVert\\boldsymbol\\beta\\rVert\_1\\le t$。

## 岭回归的闭式解

$$ \\hat{\\boldsymbol\\beta}\_{\\mathrm{ridge}}=(X^\\top X+\\lambda
I)^{-1}X^\\top\\mathbf{y} $$

其中 $I$ 是单位矩阵。加上 $\\lambda I$ 使 $X^\\top X+\\lambda I$ 总是可逆且条件数变好，即使特征共线或
$d\>n$ 也有唯一解（见 [范数与条件数](0045_线性代数_Matrix_范数与条件数.md)）。用 SVD $X=U\\Sigma
V^\\top$：

$$
\\hat{\\mathbf{y}}=\\sum\_{i}\\frac{\\sigma\_i^2}{\\sigma\_i^2+\\lambda},\\mathbf{u}\_i\\mathbf{u}\_i^\\top\\mathbf{y}
$$

其中 $\\sigma\_i$ 是奇异值，$\\mathbf{u}\_i$ 是左奇异向量。收缩因子
$\\frac{\\sigma\_i^2}{\\sigma\_i^2+\\lambda}\\in(0,1)$：小奇异值方向（噪声主导、方差大）被压缩得更厉害（见
[SVD](0012_线性代数_SVD.md)）。

## Lasso 与稀疏性

Lasso 没有闭式解（目标不可微），但是凸问题，可用坐标下降、近端梯度（软阈值）、LARS 求解。软阈值算子：

$$ S\_\\lambda(z)=\\mathrm{sign}(z),(\\lvert z\\rvert-\\lambda)\_+ $$

其中 $(\\cdot)*+=\\max(\\cdot,0)$。正交设计下 Lasso 解
$\\hat\\beta\_j=S*\\lambda(\\hat\\beta\_j^{\\mathrm{OLS}})$：小系数被**精确置零**，大系数收缩
$\\lambda$。几何：$L^1$ 约束区域是有尖角的菱形，目标的等高线更容易在坐标轴上与之相切，产生稀疏解；$L^2$
区域是圆，解一般不在轴上（见
[凸集与凸函数](0077_优化理论_凸集与凸函数.md)、[核范数](0244_线性代数_Matrix_范数与条件数_核范数.md)
的类比）。

## 对比

| 方面        | 岭回归                                     | Lasso                                 |
| --------- | --------------------------------------- | ------------------------------------- |
| 惩罚        | $\\lVert\\boldsymbol\\beta\\rVert\_2^2$ | $\\lVert\\boldsymbol\\beta\\rVert\_1$ |
| 稀疏性       | 不产生稀疏（系数小但非零）                           | 产生稀疏，自动特征选择                           |
| 共线特征      | 系数相近、均摊                                 | 倾向只选其一（不稳定）                           |
| 解         | 闭式                                      | 迭代                                    |
| 贝叶斯解释     | 高斯先验的 MAP                               | 拉普拉斯先验的 MAP                           |
| 高维 $d\>n$ | 可用                                      | 最多选出 $n$ 个特征                          |

表中比较两种方法的惩罚、稀疏性、共线处理、解、贝叶斯解释与高维行为。**弹性网络**（Elastic
Net）混合二者：$\\lambda\_1\\lVert\\boldsymbol\\beta\\rVert\_1+\\lambda\_2\\lVert\\boldsymbol\\beta\\rVert\_2^2$，兼有稀疏与分组选择。

## 贝叶斯与偏差–方差视角

  - MAP：岭对应
    $\\boldsymbol\\beta\\sim\\mathcal{N}(0,\\tau^2I)$，$\\lambda=\\sigma^2/\\tau^2$；Lasso
    对应拉普拉斯先验（见 [最大后验估计 MAP](0288_数理统计_点估计_最大后验估计.md)）
  - 偏差–方差：随 $\\lambda$ 增大，偏差上升、方差下降，存在最优 $\\lambda$ 使预测误差最小（见
    [偏差与方差](0289_数理统计_点估计_偏差与方差.md)）

## 选择 $\\lambda$

用 $k$ 折交叉验证选使验证误差最小的 $\\lambda$（或“一倍标准误”规则选更简单的模型），沿着 $\\lambda$
路径画系数的正则化路径图（见 [交叉验证](0306_数理统计_交叉验证.md)）。

## 实践要点

  - **标准化特征**：惩罚对特征尺度敏感，先中心化并除以标准差
  - 截距项不惩罚
  - Lasso 的推断（置信区间、$p$ 值）较复杂（选择后推断）
  - 神经网络中：权重衰减 $=L^2$ 正则；$L^1$ 用于稀疏化与剪枝（见
    [过拟合与正则化](0307_数理统计_过拟合与正则化.md)）

## 应用

  - 基因表达、文本（高维稀疏）回归与特征选择；压缩感知
  - 共线特征下的稳定回归（经济学、化学计量学）
  - 逻辑回归与广义线性模型的正则化版本（见
    [逻辑回归](0297_数理统计_回归分析_逻辑回归.md)、[广义线性模型](0298_数理统计_回归分析_广义线性模型.md)）

## Reference

  - Hastie, Tibshirani & Friedman, *The Elements of Statistical
    Learning*, Chapter 3
  - Tibshirani (1996). Regression Shrinkage and Selection via the Lasso
  - [Ridge regression -
    Wikipedia](https://en.wikipedia.org/wiki/Ridge_regression)
  - [Lasso (statistics) -
    Wikipedia](https://en.wikipedia.org/wiki/Lasso_\(statistics\))
