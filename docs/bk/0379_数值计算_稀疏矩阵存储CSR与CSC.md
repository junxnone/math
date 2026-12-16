-----

| Title     | 数值计算 稀疏矩阵存储CSR与CSC                                  |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:04:31Z`                              |
| Updated @ | `2026-12-16T11:04:31Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/379) |

-----

# 稀疏矩阵存储 CSR CSC

稀疏矩阵只存非零元素。CSR（Compressed Sparse Row）与 CSC（Compressed Sparse
Column）是最重要的两种压缩存储格式，几乎所有稀疏线性代数库与深度学习框架都用它们。本文深入存储细节、基本算法与转换。稀疏矩阵概述见
[稀疏矩阵](0254_线性代数_Matrix_稀疏矩阵.md)。

## CSR 的三个数组

对 $m\\times n$ 矩阵，非零元素个数 $\\mathrm{nnz}$：

| 数组                   | 长度              | 内容                                                                   |
| -------------------- | --------------- | -------------------------------------------------------------------- |
| `data`（或 `values`）   | $\\mathrm{nnz}$ | 按**行优先**顺序排列的所有非零值                                                   |
| `indices`（`col_idx`） | $\\mathrm{nnz}$ | 每个非零值所在的列号                                                           |
| `indptr`（`row_ptr`）  | $m+1$           | 第 $i$ 行的非零元在 `data` 中的区间为 `[indptr[i], indptr[i+1])`，`indptr[m]=nnz` |

表中依次为数组、长度与内容。例：

$$ A=\\begin{pmatrix}5&0&0&1\\0&8&0&0\\3&0&6&0\\0&0&0&2\\end{pmatrix}\\
\\Rightarrow\\
\\begin{aligned}\\texttt{data}&=\[5,1,8,3,6,2\]\\\\texttt{indices}&=\[0,3,1,0,2,3\]\\\\texttt{indptr}&=\[0,2,3,5,6\]\\end{aligned}
$$

其中第 0 行的非零元占 `data[0:2]`（值 5、1，列 0、3），第 1 行 `data[2:3]`，第 2 行
`data[3:5]`，第 3 行
`data[5:6]`；行内列号通常升序。**存储量**：$\\mathrm{nnz}\\times(\\text{值字节}+\\text{索引字节})+(m+1)\\times\\text{索引字节}$，如
FP64 值 + int32 索引：$12,\\mathrm{nnz}+4(m+1)$ 字节，约为稠密存储的
$\\frac{12,\\mathrm{nnz}}{8mn}$。

## CSC 与 COO

  - **CSC**：与 CSR 对称，按**列优先**：`data`、`indices`（行号）、`indptr`（长度
    $n+1$）。等价于 $A^\\top$ 的 CSR
  - **COO**：三元组 `(row, col, val)`，构造方便、易追加；运算前通常转成 CSR/CSC
  - 其他：BSR（块 CSR）、ELL（定长行，GPU 向量化）、HYB、DIA、**CSR5**、SELL-C-$\\sigma$（对
    SIMD/GPU 优化）

| 格式  | 擅长                                                 | 不擅长      |
| --- | -------------------------------------------------- | -------- |
| CSR | 行切片、**SpMV** $y=Ax$、行遍历                            | 列切片、插入元素 |
| CSC | 列切片、直接法分解（SuiteSparse/UMFPACK/CHOLMOD）、$A^\\top x$ | 行切片      |
| COO | 增量构造、转换                                            | 计算       |

表中依次为格式、擅长与不擅长的操作。结论：计算用 CSR/CSC，构造用 COO（或 LIL），在不同算法间转换。

## 稀疏矩阵–向量乘（SpMV）

$$
y\_i=\\sum\_{p=\\texttt{indptr}\[i\]}^{\\texttt{indptr}\[i+1\]-1}\\texttt{data}\[p\]\\cdot
x\_{\\texttt{indices}\[p\]} $$

其中 $p$ 遍历第 $i$ 行的非零元，复杂度 $O(\\mathrm{nnz})$。伪代码：对 $i$ 并行（每行一线程/一
warp），内部累加。性能：对 $x$ 的访问 `x[indices[p]]`
是**不规则（gather）访问**，缓存命中差；算术强度只有
$\\approx\\frac{2}{12}$ flop/byte（每个非零元读 12 字节做 2
次运算），**严重内存受限**，达到的是带宽的一部分而非峰值算力（见
[算法复杂度](0378_数值计算_算法复杂度.md)、[算术强度与
Roofline](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)）。优化：行重排序（RCM）改善局部性、分块、寄存器阻塞（BCSR）、SELL
格式、向量化。

## 转置与格式转换

  - **CSR → CSC**（即转置）：先统计每列非零元个数（计数排序），前缀和得新
    `indptr`，再散布填充，$O(\\mathrm{nnz}+n)$
  - **COO → CSR**：按行排序（或计数 + 前缀和），合并重复项（求和）
  - **转置–乘法**：$A^\\top x$ 用 CSR 实现需要“按列散布累加”（可能有写冲突，需原子操作），而 CSC
    天然适合——所以常同时保存两种格式

## 其他基本运算

  - **SpGEMM**（稀疏–稀疏矩阵乘）：Gustavson 逐行算法：对 $A$ 的第 $i$ 行每个非零元 $a\_{ik}$，把
    $a\_{ik}\\cdot B\_{k,:}$（稀疏行）累加到输出行
    $C\_{i,:}$（用稀疏累加器/哈希表）。难点：**输出非零结构未知**（需要符号阶段预测大小）、负载不均衡
  - **加法**：行内两个有序索引列表的归并
  - **三角求解**：CSR 前代，层次调度并行（level scheduling）
  - **稀疏分解**：Cholesky/LU 产生**填充（fill-in）**，通过重排序（AMD、COLAMD、嵌套剖分）减少（见
    [LU
    分解](0129_线性代数_Matrix_矩阵分解_LU分解.md)、[选主元](0362_数值计算_线性方程组的数值解法_选主元.md)）

## 图与稀疏矩阵

邻接矩阵的 CSR 就是图的邻接表（`indptr` 对应顶点偏移，`indices` 对应邻居）。图遍历、PageRank、消息传递的聚合
`scatter/gather` 都是 SpMV 或 SpMM（稀疏–稠密矩阵乘）（见
[图的表示与遍历](0114_图论_图的表示与遍历.md)、[PageRank](0159_图论_谱图论_PageRank.md)）。

## 深度学习中的稀疏张量

  - PyTorch：`torch.sparse_coo_tensor`、`sparse_csr_tensor`；`torch.sparse.mm`；DGL/PyG
    以 CSR/COO 存图
  - **结构化稀疏**（NVIDIA 2:4）：每 4 个元素中恰 2 个为 0，硬件 Sparse Tensor Core 加速约
    $2\\times$，存储 `values` + 2 位元数据
  - 剪枝得到的**非结构化稀疏**：理论 FLOPs 低，但 SpMM 的不规则访存使得需要约 $\>90%$ 稀疏度才有加速（见
    [稀疏矩阵](0254_线性代数_Matrix_稀疏矩阵.md)）
  - 专家混合（MoE）与稀疏注意力的 gather/scatter 与 CSR 类似的索引机制

## 例子：索引运算

读取元素 $A\_{ij}$：在 `indices[indptr[i]:indptr[i+1]]` 中二分查找列 $j$（升序时
$O(\\log d\_i)$），找到则返回对应 `data`，否则 0。因此随机访问慢，应以**行遍历**的方式使用。

## 实践建议

  - 构造矩阵时先收集 COO，`tocsr()` 一次转换；不要在 CSR 上反复插入（每次 $O(\\mathrm{nnz})$）
  - 保持索引类型（int32 vs int64）一致，$\\mathrm{nnz}\>2^{31}$ 时用 int64
  - 利用对称性只存一半（`SYMMETRIC` 存储）；块结构用 BSR
  - 稀疏度不高时（$\>10%$ 非零）直接用稠密 BLAS 更快

## Reference

  - Saad, *Iterative Methods for Sparse Linear Systems*, Section 3.4
  - Davis, *Direct Methods for Sparse Linear Systems*
  - [Sparse matrix: Compressed sparse row -
    Wikipedia](https://en.wikipedia.org/wiki/Sparse_matrix#Compressed_sparse_row_\(CSR,_CRS_or_Yale_format\))
