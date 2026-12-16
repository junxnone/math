---
Title | 线性代数 Matrix 特殊矩阵
-- | --
Created @ | `2026-12-16T10:03:04Z`
Updated @| `2026-12-16T10:03:04Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/math/issues/221)

---
# 特殊矩阵

具有特殊结构的矩阵，往往计算更快、性质更好。认识对角、三角、置换这几类最基本的特殊矩阵，是理解矩阵分解与高效算法的前提。矩阵基本概念见 [矩阵](0004_线性代数_Matrix.md)。

## 对角矩阵

$$
D=\mathrm{diag}(d_1,\dots,d_n),\qquad D_{ij}=0\ (i\ne j)
$$

其中 $d_i$ 是对角元。性质：

- 乘法逐元素缩放：$(D\mathbf{x})_i=d_ix_i$；$D^k=\mathrm{diag}(d_1^k,\dots,d_n^k)$
- 行列式 $\det D=\prod d_i$，$D$ 可逆当且仅当所有 $d_i\ne0$，$D^{-1}=\mathrm{diag}(1/d_i)$
- 特征值就是对角元，特征向量是标准基向量（见 [特征值与特征向量](0036_线性代数_特征值与特征向量.md)）
- 存储和计算量只需 $O(n)$；对称矩阵对角化后变成对角矩阵（见 [对角化](0229_线性代数_特征值与特征向量_对角化.md)）

## 三角矩阵

上三角 $U$（对角线以下为 0）与下三角 $L$（对角线以上为 0）：

$$
\det L=\prod_il_{ii},\qquad L\mathbf{x}=\mathbf{b}\ \Rightarrow\ x_i=\frac{1}{l_{ii}}\Bigl(b_i-\sum_{j<i}l_{ij}x_j\Bigr)
$$

其中 $l_{ij}$ 是 $L$ 的元素。解三角方程组只需前代（后代）$O(n^2)$。性质：三角矩阵的乘积、逆仍是三角矩阵，特征值是对角元。LU、Cholesky、QR 分解都是把矩阵拆成三角矩阵，再用前代后代求解（见 [LU 分解](0129_线性代数_Matrix_矩阵分解_LU分解.md)、[Cholesky 分解](0131_线性代数_Matrix_矩阵分解_Cholesky分解.md)）。

## 置换矩阵

每行每列恰有一个 1，其余为 0 的矩阵：

$$
P\mathbf{x}=(x_{\sigma(1)},\dots,x_{\sigma(n)})^\top,\qquad P^{-1}=P^\top
$$

其中 $\sigma$ 是 $\{1,\dots,n\}$ 的一个排列。$P$ 作用在左边是重排行，作用在右边是重排列。它是正交矩阵，$\det P=\pm1$（符号为排列的奇偶性，见 [正交矩阵](0032_线性代数_Matrix_正交矩阵.md)）。选主元的高斯消元得到 $PA=LU$。

## 其他常见的特殊矩阵

| 类型 | 定义 | 性质 |
| --- | --- | --- |
| 对称 | $A=A^\top$ | 特征值为实数，可正交对角化 |
| 反对称 | $A^\top=-A$ | 特征值为纯虚数或 0 |
| 正交 | $Q^\top Q=I$ | 保长度，$\det=\pm1$ |
| 幂等（投影） | $P^2=P$ | 特征值只有 0 与 1（见 [投影](0042_线性代数_投影.md)） |
| 稀疏 | 大多数元素为 0 | 节省存储与计算 |
| 带状 | 只在对角线附近非零 | 三对角可 $O(n)$ 求解 |
| 单位矩阵 $I$ | $I_{ij}=\delta_{ij}$ | $AI=IA=A$ |

表中依次为类型、定义与主要性质。结论：识别结构、选择对应算法，能把 $O(n^3)$ 的计算降到 $O(n^2)$ 甚至 $O(n)$。

## 应用

- 线性方程组的快速求解（三角、对角、三对角）
- 排序、洗牌与图的邻接矩阵（置换矩阵对应顶点重标号）
- 深度学习：对角（逐通道缩放）、低秩加对角、排列（通道混洗）、稀疏结构降低参数量
- 数值稳定：选主元用置换矩阵（见 [线性方程组](0035_线性代数_线性方程组.md)）

## Reference

- Golub & Van Loan, *Matrix Computations*, Chapter 1
- [Triangular matrix - Wikipedia](https://en.wikipedia.org/wiki/Triangular_matrix)
- [Permutation matrix - Wikipedia](https://en.wikipedia.org/wiki/Permutation_matrix)

