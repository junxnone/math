---
Title | 线性代数 Matrix 稀疏矩阵
-- | --
Created @ | `2026-12-16T10:11:37Z`
Updated @| `2026-12-16T10:11:37Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/math/issues/254)

---
# 稀疏矩阵

稀疏矩阵是大多数元素为零的矩阵。利用这一结构，只存储和计算非零元素，可以把内存和时间从 $O(n^2)$ 降到与非零元数量 $\mathrm{nnz}$ 成正比。图的邻接矩阵、有限元刚度矩阵、文本词频矩阵都是稀疏的。矩阵基础见 [矩阵](0004_线性代数_Matrix.md)。

## 稀疏度

$$
\text{稀疏度}=1-\frac{\mathrm{nnz}(A)}{mn}
$$

其中 $\mathrm{nnz}$ 是非零元素个数，$m\times n$ 是矩阵尺寸。经验：稀疏度大于约 90% 时用稀疏格式才有收益；稠密矩阵乘法有高度优化的内核，稀疏运算的访存不规则，每个非零元的开销更大。

## 存储格式

| 格式 | 存储内容 | 优势 | 劣势 |
| --- | --- | --- | --- |
| COO（坐标） | 三元组 `(row, col, val)` | 构造简单，易于增删 | 运算慢，有重复 |
| CSR（压缩行） | `data`、`indices`（列号）、`indptr`（每行起始位置） | 按行切片与矩阵–向量乘最快 | 修改结构代价高 |
| CSC（压缩列） | 同 CSR，按列压缩 | 按列切片、直接法分解快 | 同上 |
| DIA/带状 | 仅存非零对角线 | 带状矩阵极紧凑 | 只适合带状 |
| BSR（块压缩行） | 以小稠密块为单位 | 适合块结构，SIMD 友好 | 块内可能有零 |

表中依次为格式、存储内容、优势与劣势。结论：先用 COO 构造，转成 CSR 或 CSC 做计算。CSR 的存储量约为 $2\,\mathrm{nnz}+m+1$。

例：矩阵 $\begin{pmatrix}5&0&0\\0&8&3\\0&0&6\end{pmatrix}$ 的 CSR：`data=[5,8,3,6]`，`indices=[0,1,2,2]`，`indptr=[0,1,3,4]`（第 $i$ 行的元素在 `data[indptr[i]:indptr[i+1]]`）。

## 基本运算

稀疏矩阵–向量乘（CSR）：

$$
y_i=\sum_{p=\mathrm{indptr}[i]}^{\mathrm{indptr}[i+1]-1}\mathrm{data}[p]\cdot x_{\mathrm{indices}[p]}
$$

其中 $p$ 遍历第 $i$ 行的非零元，复杂度 $O(\mathrm{nnz})$。稀疏–稀疏乘法的结果可能比输入密得多；稀疏加法保持稀疏。

## 稀疏线性系统

- **直接法**：稀疏 LU / Cholesky 会产生“填充”（fill-in，原来为 0 的位置变为非零）；通过重排序（AMD、嵌套剖分）减少填充（见 [LU 分解](0129_线性代数_Matrix_矩阵分解_LU分解.md)、[Cholesky 分解](0131_线性代数_Matrix_矩阵分解_Cholesky分解.md)）
- **迭代法**：共轭梯度、GMRES，每步只需一次稀疏矩阵–向量乘，配合预条件（见 [线性方程组数值解法](0109_数值计算_线性方程组的数值解法.md)）
- **特征值**：Lanczos / Arnoldi 只需矩阵–向量乘（见 [幂迭代](0232_线性代数_特征值与特征向量_幂迭代.md)）

## 图与稀疏矩阵

图的邻接矩阵天然稀疏：$n$ 个节点、$E$ 条边时 $\mathrm{nnz}=E\ll n^2$。图遍历、PageRank、图神经网络的消息传递都是稀疏矩阵–向量/矩阵乘（见 [图的表示与遍历](0114_图论_图的表示与遍历.md)、[PageRank](0159_图论_谱图论_PageRank.md)）。

## 深度学习中的稀疏

- **权重稀疏**：剪枝后权重大量为零；非结构化稀疏难在 GPU 上加速，结构化稀疏（如 NVIDIA 的 2:4）有硬件支持
- **激活稀疏**：ReLU 输出、MoE 的专家路由
- **注意力稀疏**：局部/滑窗/块稀疏注意力，把 $O(T^2)$ 降到 $O(T\cdot w)$

## 应用

- 科学计算：PDE 离散化（有限元、有限差分）得到的大型稀疏系统
- 推荐系统与文本：用户–物品矩阵、词–文档矩阵
- 优化：稀疏约束的线性规划与二次规划（见 [线性规划](0080_优化理论_线性规划.md)）

## Reference

- Saad, *Iterative Methods for Sparse Linear Systems*
- [Sparse matrix - Wikipedia](https://en.wikipedia.org/wiki/Sparse_matrix)
- [SciPy: scipy.sparse](https://docs.scipy.org/doc/scipy/reference/sparse.html)

