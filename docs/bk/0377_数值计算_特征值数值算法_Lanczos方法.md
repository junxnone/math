-----

| Title     | 数值计算 特征值数值算法 Lanczos方法                              |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:04:25Z`                              |
| Updated @ | `2026-12-16T11:04:25Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/377) |

-----

# Lanczos 方法

Lanczos 方法是 Arnoldi 过程在**对称矩阵**上的特化：Krylov
子空间的正交基满足三项递推，投影矩阵是三对角的。它只用矩阵–向量乘就能求大型稀疏对称矩阵的少数极端特征值（以及对应特征向量），是共轭梯度法的“特征值版本”。Krylov
子空间见 [Krylov 子空间方法](0364_数值计算_线性方程组的数值解法_Krylov子空间方法.md)。

## 三项递推

给定对称矩阵 $A$ 与单位起始向量 $\\mathbf{q}\_1$，令 $\\beta\_0=0$、$\\mathbf{q}\_0=0$，对
$j=1,2,\\dots$：

$$
\\mathbf{w}*j=A\\mathbf{q}*j-\\beta*{j-1}\\mathbf{q}*{j-1},\\quad\\alpha\_j=\\mathbf{q}\_j^\\top\\mathbf{w}\_j,\\quad\\mathbf{w}\_j\\leftarrow\\mathbf{w}\_j-\\alpha\_j\\mathbf{q}\_j,\\quad\\beta\_j=\\lVert\\mathbf{w}*j\\rVert,\\quad\\mathbf{q}*{j+1}=\\frac{\\mathbf{w}\_j}{\\beta\_j}
$$

其中 $\\alpha\_j,\\beta\_j$ 是递推系数。由于 $A$ 对称，$\\mathbf{q}\_{j+1}$
只需要与前两个向量正交（其余自动正交），每步一次矩阵–向量乘、两个内积、少量向量运算，存储 3
个向量（见 [格拉姆-施密特正交化](0219_线性代数_向量空间_格拉姆-施密特正交化.md)）。结果：

$$ AQ\_k=Q\_kT\_k+\\beta\_k\\mathbf{q}*{k+1}\\mathbf{e}*k^\\top,\\qquad
T\_k=\\begin{pmatrix}\\alpha\_1&\\beta\_1&&\\\\beta\_1&\\alpha\_2&\\ddots&\\&\\ddots&\\ddots&\\beta*{k-1}\\&&\\beta*{k-1}&\\alpha\_k\\end{pmatrix}
$$

其中 $Q\_k=\[\\mathbf{q}\_1,\\dots,\\mathbf{q}\_k\]$
的列标准正交，$T\_k=Q\_k^\\top AQ\_k$ 是 $k\\times k$
的**对称三对角矩阵**，是 $A$ 在 Krylov 子空间上的压缩。

## Ritz 值与特征值逼近

求 $T\_k$ 的特征对 $T\_k\\mathbf{s}=\\theta\\mathbf{s}$（小规模三对角问题，用 QR
算法或分治，$O(k^2)$，见 [QR 算法](0376_数值计算_特征值数值算法_QR算法.md)），得到：

  - **Ritz 值** $\\theta\_i$：近似 $A$ 的特征值
  - **Ritz 向量** $\\mathbf{y}\_i=Q\_k\\mathbf{s}\_i$：近似特征向量
  - 误差估计（几乎免费）：$\\lVert
    A\\mathbf{y}*i-\\theta\_i\\mathbf{y}*i\\rVert=\\beta\_k\\lvert
    s*{i,k}\\rvert$，其中 $s*{i,k}$ 是 $\\mathbf{s}\_i$ 的最后一个分量

**收敛特性**：外围（最大、最小）特征值最先收敛，收敛速度由谱隙决定（Kaniel–Paige 理论）：

$$
\\lambda\_{\\max}-\\theta\_{\\max}^{(k)}\\lesssim(\\lambda\_{\\max}-\\lambda\_{\\min}),\\Bigl(\\frac{\\tan\\angle(\\mathbf{q}*1,\\mathbf{v}*{\\max})}{T\_{k-1}(1+2\\gamma)}\\Bigr)^2,\\quad\\gamma=\\frac{\\lambda\_1-\\lambda\_2}{\\lambda\_2-\\lambda\_n}
$$

其中 $T\_{k-1}$ 是切比雪夫多项式（见
[多项式与切比雪夫逼近](0368_数值计算_插值与拟合_多项式与切比雪夫逼近.md)）：误差随
$k$ **几何**衰减，速率 $\\sim e^{-2k\\sqrt\\gamma}$，比幂迭代的
$\\bigl(\\frac{\\lambda\_2}{\\lambda\_1}\\bigr)^k$ 快得多（见
[幂迭代](0232_线性代数_特征值与特征向量_幂迭代.md)）。内部特征值收敛慢，需要**移位–反演**：对
$(A-\\sigma I)^{-1}$ 做 Lanczos，找离 $\\sigma$ 最近的特征值（每步解一个线性系统）。

## 有限精度问题：正交性丧失

浮点运算下，$\\mathbf{q}\_j$ 的正交性逐渐损失（舍入误差累积，尤其在某个 Ritz
值收敛后），出现**虚假（ghost）重复特征值**。对策：

  - **完全重新正交化**：每步对所有已有的 $\\mathbf{q}\_i$ 再正交化（代价 $O(nk)$ 每步，存储 $Q\_k$）
  - **选择性重新正交化**（Parlett–Scott）、**部分重新正交化**（Simon）：仅在检测到正交性损失时才做
  - **隐式重启 Lanczos（IRLM）/ Krylov–Schur**：限制子空间维数，用隐式 QR 位移过滤掉不想要的 Ritz
    值（ARPACK、`scipy.sparse.linalg.eigsh` 的核心）

即使正交性丢失，Lanczos 仍能收敛到特征值（Paige 的分析），但可能出现重复。

## 与共轭梯度法的关系

CG 解 $A\\mathbf{x}=\\mathbf{b}$ 等价于 Lanczos（以
$\\mathbf{q}\_1=\\frac{\\mathbf{r}\_0}{\\lVert\\mathbf{r}\_0\\rVert}$）加上
$T\_k\\mathbf{y}=\\lVert\\mathbf{r}\_0\\rVert\\mathbf{e}\_1$
的求解：$\\mathbf{x}\_k=\\mathbf{x}\_0+Q\_k\\mathbf{y}\_k$（见
[共轭梯度法](0363_数值计算_线性方程组的数值解法_共轭梯度法.md)）。CG 的系数
$\\alpha\_k,\\beta\_k$ 与 Lanczos 的 $\\alpha\_j,\\beta\_j$ 通过简单公式关联，所以 CG
运行时可以**免费获得**谱的估计（条件数估计）。

## 非对称情形与扩展

  - Arnoldi：一般矩阵，上 Hessenberg，需要对所有前面向量正交化
  - **非对称 Lanczos**（双正交）：用 $A$ 与 $A^\\top$，得到三对角 $T\_k$，是 BiCG/QMR
    的基础，可能崩溃
  - **Golub–Kahan 双对角化**：用于大型稀疏矩阵的奇异值分解（`svds`、LSQR），等价于对 $A^\\top A$ 做
    Lanczos（见 [SVD](0012_线性代数_SVD.md)）
  - **块 Lanczos**：同时处理多个起始向量，适合重复特征值与高性能计算

## 矩阵函数与随机迹估计

$$
f(A)\\mathbf{v}\\approx\\lVert\\mathbf{v}\\rVert,Q\_k,f(T\_k),\\mathbf{e}*1,\\qquad\\mathrm{tr},f(A)\\approx\\frac1m\\sum*{i=1}^m\\mathbf{z}\_i^\\top
f(A)\\mathbf{z}\_i $$

其中第一式把 $n$ 维矩阵函数作用化为 $k\\times k$ 三对角问题（见
[矩阵函数与矩阵指数](0133_线性代数_Matrix_矩阵函数与矩阵指数.md)、[矩阵对数与平方根](0246_线性代数_Matrix_矩阵函数与矩阵指数_矩阵对数与平方根.md)）；第二式用
Hutchinson 随机向量 $\\mathbf{z}\_i$（Rademacher）配合 \*\*随机 Lanczos
求积（SLQ）\*\*估计 $\\mathrm{tr}\\ln A$（对数行列式）、Hessian 谱密度（见
[损失曲面](0336_优化理论_非凸优化_损失曲面.md)、[行列式与逆的导数](0249_线性代数_Matrix_矩阵微积分_行列式与逆的导数.md)）。

## 例子

$n=10^6$ 的稀疏对称矩阵（图拉普拉斯），要最小的 6 个特征值（谱聚类）。稠密分解需要 $O(n^3)$
不可行；Lanczos（`eigsh(L, k=6, which='SM', sigma=0)`，移位–反演）约
$O(\\text{几百}\\times\\mathrm{nnz})$ 完成，每次迭代主要是一次稀疏矩阵向量乘（或稀疏 LU 的求解）。

## 应用

  - 谱聚类、PageRank 变体、图的谱（见 [谱图论](0124_图论_谱图论.md)）、PCA 的前几个主成分（`svds`）
  - 量子多体物理（基态能量，Lanczos 对角化哈密顿量）、结构动力学的模态分析
  - 神经网络：Hessian 的最大特征值与谱（锐度，见
    [损失曲面](0336_优化理论_非凸优化_损失曲面.md)）、高斯过程的核矩阵求逆/行列式（GPyTorch）
  - 求解线性系统与矩阵指数的 Krylov 方法的基础

## Reference

  - Lanczos, C. (1950). An iteration method for the solution of the
    eigenvalue problem of linear differential and integral operators
  - Parlett, *The Symmetric Eigenvalue Problem*, Chapter 13
  - Saad, *Numerical Methods for Large Eigenvalue Problems*
  - [Lanczos algorithm -
    Wikipedia](https://en.wikipedia.org/wiki/Lanczos_algorithm)
