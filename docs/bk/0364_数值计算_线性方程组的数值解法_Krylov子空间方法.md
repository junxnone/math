-----

| Title     | 数值计算 线性方程组的数值解法 Krylov子空间方法                         |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:03:43Z`                              |
| Updated @ | `2026-12-17T01:27:03Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/364) |

-----

# Krylov 子空间方法

Krylov 子空间方法在由 ${\\mathbf{r},A\\mathbf{r},A^2\\mathbf{r},\\dots}$
张成的低维子空间中逼近大型线性方程组、特征值问题或矩阵函数的解。它只需要“矩阵乘向量”，不必存储或分解矩阵本身，是处理大型稀疏/隐式矩阵的核心工具。共轭梯度法见
[共轭梯度法](0363_数值计算_线性方程组的数值解法_共轭梯度法.md)。

## Krylov 子空间

$$ \\mathcal{K}\_k(A,\\mathbf{v})=\\mathrm{span}\\bigl{\\mathbf{v},\\
A\\mathbf{v},\\
A^2\\mathbf{v},\\dots,A^{k-1}\\mathbf{v}\\bigr}=\\bigl{p(A)\\mathbf{v}:\\
\\deg p\\le k-1\\bigr} $$

其中 $A\\in\\mathbb{R}^{n\\times n}$，$\\mathbf{v}$
是起始向量。每扩展一维只需一次矩阵–向量乘。子空间里的元素就是
$A$ 的多项式作用于 $\\mathbf{v}$，所以 Krylov 方法本质上是在**用低阶多项式近似**（见
[幂迭代](0232_线性代数_特征值与特征向量_幂迭代.md) 是只取最后一个向量的特例）。由
Cayley–Hamilton 定理，$A^{-1}\\mathbf{b}$ 属于
$\\mathcal{K}\_n(A,\\mathbf{b})$，所以 $n$ 步内（精确算术）能找到解。

## Arnoldi 过程：构造正交基

用 Gram–Schmidt 对 Krylov 向量正交化，得到标准正交基
$Q\_k=\[\\mathbf{q}\_1,\\dots,\\mathbf{q}\_k\]$ 与 **上 Hessenberg 矩阵**
$H\_k$：

$$ AQ\_k=Q\_{k+1}\\tilde H\_k,\\qquad H\_k=Q\_k^\\top
AQ\_k\\in\\mathbb{R}^{k\\times k} $$

其中 $\\tilde H\_k\\in\\mathbb{R}^{(k+1)\\times k}$ 是 $H\_k$ 加一行
$h\_{k+1,k}\\mathbf{e}*k^\\top$。每步：$\\mathbf{w}=A\\mathbf{q}*j$，对前面的
$\\mathbf{q}*i$ 正交化
$h*{ij}=\\mathbf{q}*i^\\top\\mathbf{w}$，$\\mathbf{w}\\leftarrow\\mathbf{w}-h*{ij}\\mathbf{q}*i$，$h*{j+1,j}=\\lVert\\mathbf{w}\\rVert$，$\\mathbf{q}*{j+1}=\\mathbf{w}/h*{j+1,j}$（见
[格拉姆-施密特正交化](0219_线性代数_向量空间_格拉姆_施密特正交化.md)）。$H\_k$ 是 $A$
在子空间上的投影（压缩）。**对称 $A$ 时 $H\_k$ 变为三对角矩阵
$T\_k$**，正交化只需与前两个向量做三项递推——这就是 Lanczos 过程（见 [Lanczos
方法](0377_数值计算_特征值数值算法_Lanczos方法.md)）。

## 线性方程组：投影准则

在 $\\mathbf{x}\\in\\mathbf{x}\_0+\\mathcal{K}\_k$ 中选取近似解，由不同的投影条件区分方法：

| 方法                    | 条件                                                  | 矩阵要求    | 性质                                     |
| --------------------- | --------------------------------------------------- | ------- | -------------------------------------- |
| CG                    | 残差 $\\perp\\mathcal{K}\_k$（Galerkin），等价最小化 $A$-范数误差 | 对称正定    | 短递推，$O(n)$ 存储                          |
| MINRES                | 最小化 $\\lVert\\mathbf{r}\\rVert\_2$                  | 对称（可不定） | 短递推，残差单调                               |
| **GMRES**             | 最小化 $\\lVert\\mathbf{r}\\rVert\_2$                  | 一般      | 残差单调减，存储与计算随 $k$ 增长，需**重启** GMRES($m$) |
| BiCG / BiCGSTAB / QMR | 双正交、稳定化                                             | 一般      | 短递推，但收敛不单调，可能崩溃                        |
| FOM                   | 残差 $\\perp\\mathcal{K}\_k$                          | 一般      | 与 GMRES 类似的存储                          |

表中依次为方法、投影条件、矩阵要求与性质。GMRES
的小问题：$\\min\_{\\mathbf{y}}\\lVert\\beta\\mathbf{e}\_1-\\tilde
H\_k\\mathbf{y}\\rVert\_2$（$\\beta=\\lVert\\mathbf{r}\_0\\rVert$），是
$(k+1)\\times k$ 的最小二乘，用 Givens 旋转逐步求解（见 [QR
分解](0130_线性代数_Matrix_矩阵分解_QR分解.md)、[最小二乘](0006_数理统计_回归分析_最小二乘进阶.md)）。

## 收敛与谱

GMRES/CG 的误差由多项式逼近问题决定：

$$ \\lVert\\mathbf{r}*k\\rVert\\le\\min*{p\_k(0)=1}\\lVert
p\_k(A)\\rVert,\\lVert\\mathbf{r}\_0\\rVert $$

其中最小在次数 $\\le k$、$p(0)=1$ 的多项式中取。对对称矩阵，由切比雪夫多项式给出界
$\\bigl(\\frac{\\sqrt\\kappa-1}{\\sqrt\\kappa+1}\\bigr)^k$。**特征值分布**决定收敛：谱聚集、远离
0 的矩阵收敛快；离群特征值每个“额外花费”约 1 步；非正规矩阵的收敛还受伪谱影响，特征值不足以预测（见
[特征值与特征向量](0036_线性代数_特征值与特征向量.md)、[多项式与切比雪夫逼近](0368_数值计算_插值与拟合_多项式与切比雪夫逼近.md)）。**预条件**是改善谱的关键（见
[预条件](0365_数值计算_线性方程组的数值解法_预条件.md)）。

## 特征值与矩阵函数

  - **Arnoldi / Lanczos 特征值**：$H\_k$ 的特征值（Ritz 值）逼近 $A$
    的极端特征值，收敛最快的是谱的外围（最大/最小），内部特征值需要移位反演（见
    [特征值数值算法](0113_数值计算_特征值数值算法.md)）
  - **矩阵函数作用于向量**：$f(A)\\mathbf{v}\\approx\\beta,Q\_kf(H\_k)\\mathbf{e}\_1$，用于
    $e^{tA}\\mathbf{v}$（时间积分，见
    [矩阵函数与矩阵指数](0133_线性代数_Matrix_矩阵函数与矩阵指数.md)）、$A^{-1/2}\\mathbf{v}$（采样）
  - **奇异值**：Golub–Kahan 双对角化（LSQR、LSMR、SVDS）

## 优点与局限

  - 优点：只用矩阵–向量乘（矩阵可以是隐式算子，如 Hessian–向量积、傅里叶卷积）；存储小；对稀疏/结构化矩阵高效（见
    [稀疏矩阵](0254_线性代数_Matrix_稀疏矩阵.md)）
  - 缺点：正交性在有限精度下丧失（需重新正交化）；GMRES 的存储随迭代增长；对病态矩阵收敛慢，需要好的预条件；不能“预知”迭代次数

## 应用

  - 科学计算：PDE、电磁、计算流体、量子化学的大规模线性系统与特征值问题
  - 机器学习：核岭回归、高斯过程的 CG/Lanczos（GPyTorch）、PageRank
    的特征向量、谱聚类（`eigsh`）、Hessian–向量积的牛顿–CG
  - 图信号处理中的多项式滤波（切比雪夫）

## Reference

  - Saad, *Iterative Methods for Sparse Linear Systems*, Chapters 6–7
  - Trefethen & Bau, *Numerical Linear Algebra*, Lectures 32–35
  - [Krylov subspace -
    Wikipedia](https://en.wikipedia.org/wiki/Krylov_subspace)
