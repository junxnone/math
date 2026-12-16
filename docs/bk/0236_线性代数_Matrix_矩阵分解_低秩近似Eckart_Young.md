-----

| Title     | 线性代数 Matrix 矩阵分解 低秩近似Eckart-Young                   |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:10:39Z`                              |
| Updated @ | `2026-12-16T10:10:39Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/236) |

-----

# 低秩近似 Eckart-Young

Eckart–Young 定理说：对矩阵做截断 SVD，保留最大的 $k$ 个奇异值，就得到在所有秩不超过 $k$
的矩阵中最接近原矩阵的那一个。它是
PCA、数据压缩、推荐系统与模型低秩压缩（LoRA）的理论根据。SVD
见 [SVD](0012_线性代数_SVD.md)。

## 定理

设 $A\\in\\mathbb{R}^{m\\times n}$ 的 SVD 为
$A=\\sum\_{i=1}^r\\sigma\_i\\mathbf{u}\_i\\mathbf{v}\_i^\\top$，$\\sigma\_1\\ge\\cdots\\ge\\sigma\_r\>0$，令

$$ A\_k=\\sum\_{i=1}^k\\sigma\_i\\mathbf{u}\_i\\mathbf{v}\_i^\\top $$

其中 $\\sigma\_i$ 是奇异值，$\\mathbf{u}\_i,\\mathbf{v}\_i$
是左右奇异向量，$k\<r$。则对任意秩不超过 $k$ 的矩阵 $B$：

$$ \\lVert A-A\_k\\rVert\_2=\\sigma\_{k+1}\\le\\lVert
A-B\\rVert\_2,\\qquad\\lVert
A-A\_k\\rVert\_F=\\sqrt{\\sum\_{i\>k}\\sigma\_i^2}\\le\\lVert
A-B\\rVert\_F $$

其中 $\\lVert\\cdot\\rVert\_2$ 是谱范数，$\\lVert\\cdot\\rVert\_F$ 是 Frobenius
范数（见 [Frobenius
范数与谱范数](0243_线性代数_Matrix_范数与条件数_Frobenius范数与谱范数.md)）。也就是：对谱范数与
Frobenius 范数，截断 SVD 都是最优的秩 $k$ 近似，误差由被舍去的奇异值决定。

## 为什么成立（思路）

$A$ 把单位球映成椭球，半轴长 $\\sigma\_i$。秩不超过 $k$ 的矩阵的零空间维数至少 $n-k$，必与 $A$ 的前 $k+1$
个右奇异向量张成的子空间相交，在交上取单位向量 $\\mathbf{x}$，则
$\\lVert(A-B)\\mathbf{x}\\rVert=\\lVert
A\\mathbf{x}\\rVert\\ge\\sigma\_{k+1}$，所以误差至少 $\\sigma\_{k+1}$（见
[子空间](0216_线性代数_向量空间_子空间.md)）。

## 存储与压缩

| 表示                                       | 存储量        |
| ---------------------------------------- | ---------- |
| 原矩阵 $A$                                  | $mn$       |
| 秩 $k$ 近似 $A\_k=U\_k\\Sigma\_kV\_k^\\top$ | $k(m+n+1)$ |

表中比较两种表示所需存储的数字个数。结论：当 $k\\ll\\min(m,n)$ 时压缩比为 $\\frac{mn}{k(m+n+1)}$。

例：$1000\\times1000$ 图像矩阵取 $k=50$：存储从 $10^6$ 降到约 $10^5$，保留的能量比例为
$\\sum\_{i\\le k}\\sigma\_i^2/\\sum\_i\\sigma\_i^2$（见
[PCA](0046_线性代数_PCA.md)）。

## 如何选 $k$

  - 能量阈值：满足 $\\sum\_{i\\le k}\\sigma\_i^2\\ge0.9\\sum\\sigma\_i^2$ 的最小
    $k$
  - 奇异值谱的“拐点”（碎石图）
  - 噪声水平：舍弃小于噪声奇异值的分量；Gavish–Donoho 给出基于噪声的最优硬阈值

## 推广与限制

  - 对其他范数（如逐元素 $\\ell\_1$）截断 SVD 一般不是最优
  - 带缺失值的低秩近似（矩阵补全）没有闭式解，用交替最小二乘或核范数松弛（见
    [核范数](0244_线性代数_Matrix_范数与条件数_核范数.md)）
  - 带权的低秩近似是 NP 难问题

## 应用

  - **模型压缩与微调**：把权重 $W\\approx AB$（$A\\in\\mathbb{R}^{m\\times
    k}$，$B\\in\\mathbb{R}^{k\\times n}$），LoRA 的假设是更新量低秩
  - **推荐系统**：用户–物品评分矩阵的潜在因子分解
  - **去噪与图像压缩**、潜在语义分析（LSA）
  - **伪逆与最小范数解**的截断正则化（见 [伪逆](0043_线性代数_Matrix_伪逆.md)）

## Reference

  - Eckart & Young (1936). The approximation of one matrix by another of
    lower rank
  - Golub & Van Loan, *Matrix Computations*, Section 2.4
  - [Low-rank approximation -
    Wikipedia](https://en.wikipedia.org/wiki/Low-rank_approximation)
