-----

| Title     | 微积分 多元函数微分 Hessian矩阵                                |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T09:55:32Z`                              |
| Updated @ | `2026-12-16T09:55:32Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/200) |

-----

# Hessian 矩阵

Hessian
矩阵收集了多元函数所有的二阶偏导数，描述函数在一点附近的局部曲率。它是一元函数二阶导数的多元推广，用于判定极值与设计二阶优化方法。偏导数见
[偏导数与全微分](0198_微积分_多元函数微分_偏导数与全微分.md)。

## 定义

$$
H\_f(\\mathbf{x})=\\nabla^2f(\\mathbf{x})=\\begin{pmatrix}\\dfrac{\\partial^2f}{\\partial
x\_1^2}&\\cdots&\\dfrac{\\partial^2f}{\\partial x\_1\\partial
x\_n}\\\\vdots&\\ddots&\\vdots\\\\dfrac{\\partial^2f}{\\partial
x\_n\\partial x\_1}&\\cdots&\\dfrac{\\partial^2f}{\\partial
x\_n^2}\\end{pmatrix} $$

其中 $f:\\mathbb{R}^n\\to\\mathbb{R}$ 二阶连续可导，$H\_f$ 是 $n\\times n$ 矩阵，第
$(i,j)$ 元是 $\\frac{\\partial^2f}{\\partial x\_i\\partial
x\_j}$。由施瓦茨定理它是对称矩阵。它也是梯度的雅可比矩阵：$H\_f=J\_{\\nabla
f}$（见 [雅可比矩阵](0044_线性代数_Matrix_雅可比矩阵.md)）。

例：$f(x,y)=x^2+3xy+2y^2$，则 $H=\\begin{pmatrix}2&3\\3&4\\end{pmatrix}$。

## 二次近似

$$ f(\\mathbf{x}+\\mathbf{h})\\approx f(\\mathbf{x})+\\nabla
f(\\mathbf{x})^\\top\\mathbf{h}+\\tfrac12\\mathbf{h}^\\top
H\_f(\\mathbf{x}),\\mathbf{h} $$

其中 $\\mathbf{h}$ 是增量向量，$\\nabla f$ 是梯度。二次项 $\\mathbf{h}^\\top
H\\mathbf{h}$ 是沿方向 $\\mathbf{h}$ 的曲率，是一个二次型（见
[对称正定与二次型](0041_线性代数_Matrix_对称正定与二次型.md)）。

## 极值判定

在驻点 $\\nabla f(\\mathbf{x}\_0)=0$ 处，由 $H$ 的特征值（见
[特征值与特征向量](0036_线性代数_特征值与特征向量.md)）判定：

| $H$ 的性质 | 特征值  | 结论     |
| ------- | ---- | ------ |
| 正定      | 全为正  | 严格局部极小 |
| 负定      | 全为负  | 严格局部极大 |
| 不定      | 有正有负 | 鞍点     |
| 半定（奇异）  | 含 0  | 无法判定   |

表中第一列是 Hessian 的类型，第二列是特征值的符号，第三列是结论（鞍点见
[鞍点与二阶条件](0203_微积分_极值与拉格朗日乘数_鞍点与二阶条件.md)）。二元函数的简便判据：$D=f\_{xx}f\_{yy}-f\_{xy}^2$，$D\>0$
且 $f\_{xx}\>0$ 为极小，$D\>0$ 且 $f\_{xx}\<0$ 为极大，$D\<0$ 为鞍点。

## 与凸性

$f$ 是凸函数当且仅当 Hessian 处处半正定：

$$ H\_f(\\mathbf{x})\\succeq0\\ \\ \\forall\\mathbf{x} $$

其中 $\\succeq0$ 表示半正定。这是一元条件 $f''\\ge0$ 的推广（见
[函数凹凸性与拐点](0190_微积分_导数与微分_函数凹凸性与拐点.md)、[凸集与凸函数](0077_优化理论_凸集与凸函数.md)）。

## 应用

  - **牛顿法**：$\\mathbf{x}\\leftarrow\\mathbf{x}-H^{-1}\\nabla
    f$，用曲率信息缩放步长（见
    [二阶方法与拟牛顿](0082_优化理论_二阶方法与拟牛顿.md)）
  - **损失曲面分析**：Hessian 的最大特征值反映锐度，条件数影响一阶方法的收敛速度
  - 统计中的观测费希尔信息：对数似然的负 Hessian（见 [点估计](0070_数理统计_点估计.md)）
  - 参数量为 $n$ 时 Hessian 有 $n^2$ 个元素，大模型中只能用 Hessian–向量积近似

## Reference

  - Boyd & Vandenberghe, *Convex Optimization*, Section 3.1
  - [Hessian matrix -
    Wikipedia](https://en.wikipedia.org/wiki/Hessian_matrix)
