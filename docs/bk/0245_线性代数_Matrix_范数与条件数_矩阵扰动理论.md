-----

| Title     | 线性代数 Matrix 范数与条件数 矩阵扰动理论                           |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:07Z`                              |
| Updated @ | `2026-12-16T10:11:07Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/245) |

-----

# 矩阵扰动理论

矩阵扰动理论回答：当矩阵 $A$ 被轻微改变为
$A+E$（舍入误差、测量噪声、模型误差）时，线性方程组的解、特征值、奇异值会改变多少。它是数值算法稳定性与可靠性分析的理论基础。条件数的概念见
[范数与条件数](0045_线性代数_Matrix_范数与条件数.md)。

## 线性方程组的扰动

设 $A\\mathbf{x}=\\mathbf{b}$，扰动后
$(A+E)(\\mathbf{x}+\\delta\\mathbf{x})=\\mathbf{b}+\\delta\\mathbf{b}$，$A$
可逆，且 $\\lVert A^{-1}\\rVert\\lVert E\\rVert\<1$，则：

$$
\\frac{\\lVert\\delta\\mathbf{x}\\rVert}{\\lVert\\mathbf{x}\\rVert}\\le\\frac{\\kappa(A)}{1-\\kappa(A)\\frac{\\lVert
E\\rVert}{\\lVert A\\rVert}}\\Bigl(\\frac{\\lVert E\\rVert}{\\lVert
A\\rVert}+\\frac{\\lVert\\delta\\mathbf{b}\\rVert}{\\lVert\\mathbf{b}\\rVert}\\Bigr)
$$

其中 $\\kappa(A)=\\lVert A\\rVert,\\lVert A^{-1}\\rVert$ 是条件数，$\\lVert
E\\rVert/\\lVert A\\rVert$ 与
$\\lVert\\delta\\mathbf{b}\\rVert/\\lVert\\mathbf{b}\\rVert$
是相对扰动大小。结论：解的相对误差约为条件数乘以数据的相对误差；$\\kappa\\approx10^k$
时丢失约 $k$ 位有效数字。

## 特征值的扰动

**对称（厄米）矩阵**（Weyl 不等式）：特征值按从小到大排序，则

$$ \\lvert\\lambda\_i(A+E)-\\lambda\_i(A)\\rvert\\le\\lVert E\\rVert\_2
$$

其中 $\\lVert\\cdot\\rVert\_2$ 是谱范数（见 [Frobenius
范数与谱范数](0243_线性代数_Matrix_范数与条件数_Frobenius范数与谱范数.md)）。特征值对对称扰动是良态的：误差不超过扰动的大小（可由瑞利商的极小极大性质证明，见
[瑞利商](0231_线性代数_特征值与特征向量_瑞利商.md)）。

**一般矩阵**（Bauer–Fike 定理）：设 $A=V\\Lambda V^{-1}$ 可对角化，则 $A+E$ 的每个特征值
$\\mu$ 满足

$$ \\min\_i\\lvert\\mu-\\lambda\_i\\rvert\\le\\kappa(V),\\lVert E\\rVert
$$

其中 $\\kappa(V)$ 是特征向量矩阵的条件数。非正规矩阵（特征向量几乎线性相关）时 $\\kappa(V)$
很大，特征值可能极端敏感。经典例子：Wilkinson 多项式根的敏感性，以及亏损矩阵
$\\begin{pmatrix}1&1\\\\epsilon&1\\end{pmatrix}$ 的特征值
$1\\pm\\sqrt\\epsilon$ 的变化远大于 $\\epsilon$（见 [Jordan
标准形](0233_线性代数_特征值与特征向量_Jordan标准形.md)）。

## 特征向量与子空间的扰动

Davis–Kahan $\\sin\\Theta$ 定理（对称情形）：

$$ \\sin\\Theta\\bigl(\\mathrm{range}(V),\\mathrm{range}(\\tilde
V)\\bigr)\\le\\frac{\\lVert E\\rVert}{\\delta} $$

其中 $\\Theta$ 是前后两个 $k$ 维不变子空间的主角，$\\delta$
是被考虑的特征值与其余特征值之间的间隔（谱隙）。结论：特征向量的稳定性取决于**谱隙**；特征值接近时，特征向量对噪声非常敏感。这解释了为什么
PCA 的主成分在特征值接近时不稳定。

## 奇异值与伪逆的扰动

  - 奇异值：$\\lvert\\sigma\_i(A+E)-\\sigma\_i(A)\\rvert\\le\\lVert
    E\\rVert\_2$（Weyl 型，无条件成立）
  - 奇异子空间：Wedin 定理，类似 Davis–Kahan，由奇异值间隔控制
  - 伪逆：秩改变时不连续；$\\lVert(A+E)^\\dagger-A^\\dagger\\rVert\\le C\\lVert
    A^\\dagger\\rVert^2\\lVert E\\rVert$ 仅在秩不变时成立（见
    [伪逆](0043_线性代数_Matrix_伪逆.md)、[SVD](0012_线性代数_SVD.md)）

## 小结

| 量         | 灵敏度由什么决定                     |
| --------- | ---------------------------- |
| 线性方程组的解   | 条件数 $\\kappa(A)$             |
| 对称矩阵的特征值  | 良态，不超过 $\\lVert E\\rVert\_2$ |
| 一般矩阵的特征值  | 特征向量矩阵的条件数                   |
| 特征向量/奇异向量 | 谱隙（间隔）的倒数                    |
| 奇异值       | 良态，不超过 $\\lVert E\\rVert\_2$ |

表中第一列是被研究的量，第二列是决定其对扰动敏感程度的因素。

## 应用

  - 数值稳定性分析：向后误差分析（算出的解是一个邻近问题的精确解）
  - 数据科学：判断 PCA/谱聚类在噪声下是否稳健
  - 控制与信号处理：特征值敏感性与稳定裕度；子空间方法（MUSIC）在噪声下的性能

## Reference

  - Stewart & Sun, *Matrix Perturbation Theory*
  - Golub & Van Loan, *Matrix Computations*, Chapters 2 and 7
  - [Condition number -
    Wikipedia](https://en.wikipedia.org/wiki/Condition_number)
