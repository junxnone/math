-----

| Title     | 线性代数 Matrix 矩阵分解 特征分解                               |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:10:33Z`                              |
| Updated @ | `2026-12-16T10:10:33Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/234) |

-----

# 特征分解

特征分解把方阵写成“特征向量矩阵 × 特征值对角矩阵 × 特征向量矩阵的逆”，揭示矩阵在其不变方向上的纯缩放行为。对称矩阵的特征分解是
PCA、谱聚类的计算核心。分解总览见 [矩阵分解总览](0040_线性代数_Matrix_矩阵分解.md)。

## 定义

$n\\times n$ 矩阵 $A$ 有 $n$ 个线性无关的特征向量时：

$$ A=V\\Lambda V^{-1},\\qquad V=\[\\mathbf{v}\_1\\ \\cdots\\
\\mathbf{v}\_n\],\\quad\\Lambda=\\mathrm{diag}(\\lambda\_1,\\dots,\\lambda\_n)
$$

其中 $\\lambda\_i$ 是特征值，$\\mathbf{v}\_i$ 是对应的特征向量，满足
$A\\mathbf{v}\_i=\\lambda\_i\\mathbf{v}\_i$（见
[特征值与特征向量](0036_线性代数_特征值与特征向量.md)、[对角化](0229_线性代数_特征值与特征向量_对角化.md)）。对称矩阵可取正交
$V=Q$，得到 $A=Q\\Lambda Q^\\top$（谱定理）。

## 几何意义

对 $A\\mathbf{x}$，先把 $\\mathbf{x}$ 用特征向量展开
$\\mathbf{x}=V\\mathbf{c}$，$A\\mathbf{x}=V\\Lambda\\mathbf{c}$：每个特征方向独立缩放
$\\lambda\_i$ 倍。步骤为：换基（$V^{-1}$）$\\to$ 沿坐标轴缩放（$\\Lambda$）$\\to$
换回原基（$V$）。

## 性质与用途

$$ A^k=V\\Lambda^kV^{-1},\\qquad\\det
A=\\prod\\lambda\_i,\\qquad\\mathrm{tr}A=\\sum\\lambda\_i,\\qquad
A^{-1}=V\\Lambda^{-1}V^{-1} $$

其中 $k$ 为整数（$A^{-1}$ 要求 $\\lambda\_i\\ne0$）。因此矩阵幂、逆、矩阵函数都化为对特征值的标量运算（见
[矩阵函数与矩阵指数](0133_线性代数_Matrix_矩阵函数与矩阵指数.md)）。

## 计算

  - 小矩阵：解特征多项式 $\\det(A-\\lambda I)=0$（高于 4 次无公式，实际不这样做）
  - 数值：QR 算法（对称矩阵先三对角化），$O(n^3)$；大规模稀疏用幂迭代、Lanczos 等只算前几个（见
    [特征值数值算法](0113_数值计算_特征值数值算法.md)）
  - 库函数：对称矩阵用 `numpy.linalg.eigh`（稳定、特征值为实数且有序），一般矩阵用 `eig`

## 局限

| 情形    | 问题                                        |
| ----- | ----------------------------------------- |
| 非方阵   | 没有特征分解，应改用 SVD（见 [SVD](0012_线性代数_SVD.md)） |
| 亏损矩阵  | 特征向量不足，无法对角化，要用 Jordan 形                  |
| 非对称矩阵 | 特征值可能是复数，特征向量不正交，数值敏感                     |
| 近似重根  | 特征向量对扰动高度敏感                               |

表中列出情形与问题。结论：对称（厄米）矩阵的特征分解最稳定，一般情形倾向用 SVD 或舒尔分解。

## 例子

$A=\\begin{pmatrix}4&1\\2&3\\end{pmatrix}$：$\\det(A-\\lambda
I)=\\lambda^2-7\\lambda+10=0$，$\\lambda=5,2$；$\\mathbf{v}\_1=(1,1)$，$\\mathbf{v}\_2=(1,-2)$。验证
$\\mathrm{tr}=7=5+2$，$\\det=10=5\\cdot2$。

## 应用

  - PCA：协方差矩阵的特征分解，特征向量为主成分，特征值为方差（见 [PCA](0046_线性代数_PCA.md)）
  - 马尔可夫链的稳态：转移矩阵特征值 1 的左特征向量
  - 线性动力系统的稳定性与模态分析
  - 谱聚类、谱图理论中的图拉普拉斯分解（见 [谱图论](0124_图论_谱图论.md)）

## Reference

  - Strang, *Introduction to Linear Algebra*, Chapter 6
  - [Eigendecomposition of a matrix -
    Wikipedia](https://en.wikipedia.org/wiki/Eigendecomposition_of_a_matrix)
