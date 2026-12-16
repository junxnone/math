-----

| Title     | 线性代数 Matrix 矩阵函数与矩阵指数 矩阵对数与平方根                      |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:11Z`                              |
| Updated @ | `2026-12-16T10:11:11Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/246) |

-----

# 矩阵对数与平方根

矩阵对数和矩阵平方根是矩阵函数中最常用的两个，分别是矩阵指数与矩阵平方的“逆”。矩阵平方根用于白化与协方差建模，矩阵对数则连接了李群与李代数、正定矩阵的几何。矩阵指数见
[矩阵函数与矩阵指数](0133_线性代数_Matrix_矩阵函数与矩阵指数.md)。

## 矩阵平方根

满足 $B^2=A$ 的矩阵 $B$ 称为 $A$ 的平方根，记 $A^{1/2}$。

  - **对称半正定** $A=Q\\Lambda Q^\\top$（见
    [谱定理](0230_线性代数_特征值与特征向量_谱定理.md)）有唯一的半正定平方根（主平方根）：

$$
A^{1/2}=Q\\Lambda^{1/2}Q^\\top,\\qquad\\Lambda^{1/2}=\\mathrm{diag}(\\sqrt{\\lambda\_i})
$$

其中 $\\lambda\_i\\ge0$ 是特征值，$Q$ 为正交矩阵。

  - 一般矩阵可能没有平方根（如 $\\begin{pmatrix}0&1\\0&0\\end{pmatrix}$），也可能有无穷多个（如
    $I$ 的平方根包括任意反射矩阵）
  - 若 $A$ 没有非正的实特征值，则存在唯一的主平方根，其特征值的实部为正

## 矩阵对数

满足 $e^X=A$ 的矩阵 $X$，记 $\\log A$。若 $A$ 可对角化且没有非正实特征值：

$$ \\log A=P,\\mathrm{diag}(\\ln\\lambda\_i),P^{-1} $$

其中 $A=P\\Lambda P^{-1}$，$\\ln$ 取主值。性质：

  - 一般情形 $\\log(AB)\\ne\\log A+\\log B$，仅当 $A,B$ 可交换时成立
  - $\\det A=e^{\\mathrm{tr}\\log A}$，即 $\\ln\\det A=\\mathrm{tr}\\log
    A$（对数行列式）
  - 对正定矩阵 $A\\succ0$，$\\log A$ 是对称矩阵，且
    $\\log:\\mathrm{SPD}(n)\\to\\mathrm{Sym}(n)$ 是双射

## 与李群、李代数

旋转矩阵 $R\\in SO(3)$ 的对数是反对称矩阵：

$$ \\log
R=\\frac{\\theta}{2\\sin\\theta},(R-R^\\top),\\qquad\\theta=\\arccos\\frac{\\mathrm{tr}R-1}{2}
$$

其中 $\\theta$ 是旋转角，$R-R^\\top$ 是反对称矩阵，对应旋转轴。矩阵指数把李代数（切空间）映到李群，矩阵对数是其逆（见
[李群与李代数](0135_线性代数_线性变换_李群与李代数.md)）。这给出旋转插值：$R(t)=R\_0\\exp\\bigl(t\\log(R\_0^\\top
R\_1)\\bigr)$。

## 计算方法

| 方法                | 思想                                                                        | 备注             |
| ----------------- | ------------------------------------------------------------------------- | -------------- |
| 特征分解              | 对特征值作用                                                                    | 适用于对称或可对角化，最简单 |
| 舒尔分解              | $A=QTQ^\*$ 后对三角矩阵计算                                                       | 稳定，适用于一般矩阵     |
| Denman–Beavers 迭代 | $Y\_{k+1}=\\tfrac12(Y\_k+Z\_k^{-1})$，$Z\_{k+1}=\\tfrac12(Z\_k+Y\_k^{-1})$ | 求平方根，二次收敛      |
| 逆缩放平方             | 反复开平方使 $A$ 接近 $I$，再用泰勒或 Padé 近似 $\\log(I+X)$                              | 求对数的标准算法       |

表中列出方法、思想与备注。结论：对称正定矩阵用特征分解即可；一般矩阵推荐舒尔法或逆缩放平方法（见
[特征值数值算法](0113_数值计算_特征值数值算法.md)）。

## 应用

  - **白化**：$\\Sigma^{-1/2}$ 是 ZCA 白化矩阵（见 [白化](0239_线性代数_PCA_白化.md)）
  - **正定矩阵的黎曼几何**：Log-Euclidean 度量 $d(A,B)=\\lVert\\log A-\\log
    B\\rVert\_F$，用于协方差描述子分类、弥散张量成像（DTI）
  - **量子信息**：冯·诺依曼熵 $S(\\rho)=-\\mathrm{tr}(\\rho\\log\\rho)$
  - **控制与时间序列**：连续系统与离散系统的转换 $A\_c=\\frac1T\\log A\_d$
  - **深度学习**：Shampoo 等预条件优化器需要矩阵的逆 $p$ 次根（见
    [二阶方法与拟牛顿](0082_优化理论_二阶方法与拟牛顿.md)）

## Reference

  - Higham, *Functions of Matrices: Theory and Computation*, Chapters
    5–6, 11
  - [Logarithm of a matrix -
    Wikipedia](https://en.wikipedia.org/wiki/Logarithm_of_a_matrix)
  - [Square root of a matrix -
    Wikipedia](https://en.wikipedia.org/wiki/Square_root_of_a_matrix)
