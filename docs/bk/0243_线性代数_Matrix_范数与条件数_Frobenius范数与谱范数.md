-----

| Title     | 线性代数 Matrix 范数与条件数 Frobenius范数与谱范数                  |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:01Z`                              |
| Updated @ | `2026-12-17T01:26:05Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/243) |

-----

# Frobenius 范数与谱范数

矩阵范数衡量矩阵的“大小”。最常用的两个是 Frobenius
范数（把矩阵当作长向量）和谱范数（最大放大倍数）。二者都能用奇异值表示。向量范数见
[范数](0011_线性代数_norm.md)，条件数见 [范数与条件数](0045_线性代数_Matrix_范数与条件数.md)。

## Frobenius 范数

$$ \\lVert
A\\rVert\_F=\\sqrt{\\sum\_{i,j}a\_{ij}^2}=\\sqrt{\\mathrm{tr}(A^\\top
A)}=\\sqrt{\\sum\_i\\sigma\_i^2} $$

其中 $a\_{ij}$ 是矩阵元素，$\\mathrm{tr}$ 是迹（见
[迹](0037_线性代数_Matrix_迹.md)），$\\sigma\_i$
是奇异值。它就是把矩阵展平成向量后的欧氏范数，计算简单、可导，满足
$\\lVert AB\\rVert\_F\\le\\lVert A\\rVert\_F\\lVert
B\\rVert\_F$，并且在正交变换下不变：$\\lVert QAP\\rVert\_F=\\lVert
A\\rVert\_F$（$Q,P$ 正交）。对应的内积是 $\\langle
A,B\\rangle\_F=\\mathrm{tr}(A^\\top B)$。

## 谱范数（算子 2-范数）

$$ \\lVert A\\rVert\_2=\\max\_{\\mathbf{x}\\ne0}\\frac{\\lVert
A\\mathbf{x}\\rVert\_2}{\\lVert\\mathbf{x}\\rVert\_2}=\\sigma\_{\\max}(A)=\\sqrt{\\lambda\_{\\max}(A^\\top
A)} $$

其中 $\\sigma\_{\\max}$ 是最大奇异值，$\\lambda\_{\\max}$ 是最大特征值。几何含义：$A$
把单位球映成椭球，谱范数是椭球的最长半轴，即 $A$ 对向量长度的最大放大倍数（见
[SVD](0012_线性代数_SVD.md)）。它也是该线性映射的 Lipschitz 常数（见 [Lipschitz
连续](0191_微积分_极限与连续_Lipschitz连续.md)）。

## 关系与比较

对 $m\\times n$ 矩阵，秩 $r$：

$$ \\lVert A\\rVert\_2\\le\\lVert A\\rVert\_F\\le\\sqrt r,\\lVert
A\\rVert\_2,\\qquad\\lVert A\\rVert\_F\\le\\sqrt{\\min(m,n)},\\lVert
A\\rVert\_2 $$

其中 $r=\\mathrm{rank}(A)$。当矩阵秩为 1 时两者相等。

| 范数        | 公式                            | 计算        | 常见用途                                          |
| --------- | ----------------------------- | --------- | --------------------------------------------- |
| Frobenius | $\\sqrt{\\sum\\sigma\_i^2}$   | $O(mn)$，易 | 权重衰减、矩阵逼近误差                                   |
| 谱范数       | $\\sigma\_{\\max}$            | 幂迭代       | Lipschitz 约束、稳定性分析                            |
| 核范数       | $\\sum\\sigma\_i$             | 需要 SVD    | 低秩正则（见 [核范数](0244_线性代数_Matrix_范数与条件数_核范数.md)） |
| 最大范数      | $\\max\\lvert a\_{ij}\\rvert$ | $O(mn)$   | 量化误差                                          |

表中比较四种矩阵范数的公式、计算代价与用途。结论：Frobenius 范数易算易优化，谱范数反映最坏情形放大，核范数促进低秩。

## 例子

$A=\\begin{pmatrix}3&0\\4&0\\end{pmatrix}$：奇异值 $5,0$，所以 $\\lVert
A\\rVert\_2=5$，$\\lVert A\\rVert\_F=\\sqrt{9+16}=5$（秩
1，相等）。$A=I\_n$：$\\lVert I\\rVert\_2=1$，$\\lVert
I\\rVert\_F=\\sqrt n$。

## 应用

  - **低秩逼近**：截断 SVD 在这两种范数下都是最优的，误差分别是 $\\sigma\_{k+1}$ 与
    $\\sqrt{\\sum\_{i\>k}\\sigma\_i^2}$（见 [低秩近似
    Eckart-Young](0236_线性代数_Matrix_矩阵分解_低秩近似Eckart_Young.md)）
  - **权重衰减**：对 $\\lVert W\\rVert\_F^2$ 惩罚（$L^2$ 正则）
  - **谱归一化**：把每层权重除以估计的 $\\sigma\_{\\max}$（幂迭代），控制网络的 Lipschitz 常数，稳定
    GAN 训练
  - **数值分析**：误差分析与条件数 $\\kappa=\\sigma\_{\\max}/\\sigma\_{\\min}$

## Reference

  - Horn & Johnson, *Matrix Analysis*, Chapter 5
  - [Matrix norm - Wikipedia](https://en.wikipedia.org/wiki/Matrix_norm)
