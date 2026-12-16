-----

| Title     | 线性代数 PCA 核PCA                                       |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:10:55Z`                              |
| Updated @ | `2026-12-16T10:10:55Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/241) |

-----

# 核 PCA

核 PCA（Kernel PCA）用核技巧把 PCA 推广到非线性：先把数据隐式映射到高维特征空间，在那里做线性
PCA，从而提取原空间里的非线性结构。线性 PCA 见
[PCA](0046_线性代数_PCA.md)，核方法的理论见
[希尔伯特空间与核方法](0134_线性代数_向量空间_希尔伯特空间与核方法.md)。

## 动机

线性 PCA 只能找到直线/平面方向。对于同心圆这类数据，没有一个线性方向能把两个圆分开；但映射
$\\phi(\\mathbf{x})=(x\_1,x\_2,x\_1^2+x\_2^2)$ 后，两个圆处于不同高度，线性可分。核 PCA
就是在这样的特征空间做 PCA，而且不需要显式计算 $\\phi$。

## 算法

给定样本 $\\mathbf{x}\_1,\\dots,\\mathbf{x}\_N$ 与核函数
$k(\\mathbf{x},\\mathbf{y})=\\langle\\phi(\\mathbf{x}),\\phi(\\mathbf{y})\\rangle$：

1.  构造核矩阵 $K\_{ij}=k(\\mathbf{x}\_i,\\mathbf{x}\_j)$（$N\\times N$）
2.  中心化：

$$ \\tilde
K=K-\\mathbf{1}\_NK-K\\mathbf{1}\_N+\\mathbf{1}\_NK\\mathbf{1}\_N,\\qquad\\mathbf{1}\_N=\\tfrac1N\\mathbf{1}\\mathbf{1}^\\top
$$

其中 $\\mathbf{1}$ 是全 1 向量，这一步等价于在特征空间中减去均值。 3. 对 $\\tilde K$ 做特征分解
$\\tilde K\\boldsymbol\\alpha\_j=\\lambda\_j\\boldsymbol\\alpha\_j$，把
$\\boldsymbol\\alpha\_j$ 归一化使
$\\lambda\_j\\lVert\\boldsymbol\\alpha\_j\\rVert^2=1$ 4. 样本
$\\mathbf{x}$ 在第 $j$ 个主成分上的投影：

$$ z\_j(\\mathbf{x})=\\sum\_{i=1}^N\\alpha\_{ji},\\tilde
k(\\mathbf{x}\_i,\\mathbf{x}) $$

其中 $\\alpha\_{ji}$ 是 $\\boldsymbol\\alpha\_j$ 的第 $i$ 个分量，$\\tilde k$
是中心化后的核。

关键：协方差矩阵
$C=\\frac1N\\sum\\phi(\\mathbf{x}\_i)\\phi(\\mathbf{x}\_i)^\\top$ 与 $K$
有相同的非零特征值，主成分是训练点的线性组合
$\\mathbf{v}*j=\\sum\\alpha*{ji}\\phi(\\mathbf{x}\_i)$（见
[特征分解](0234_线性代数_Matrix_矩阵分解_特征分解.md)）。

## 常用核函数

| 核         | 表达式                                                                                | 特点                       |
| --------- | ---------------------------------------------------------------------------------- | ------------------------ |
| 线性核       | $\\mathbf{x}^\\top\\mathbf{y}$                                                     | 等价于普通 PCA                |
| 多项式核      | $(\\mathbf{x}^\\top\\mathbf{y}+c)^d$                                               | 捕捉 $d$ 阶特征交互             |
| 高斯核（RBF）  | $\\exp\\bigl(-\\tfrac{\\lVert\\mathbf{x}-\\mathbf{y}\\rVert^2}{2\\sigma^2}\\bigr)$ | 无穷维特征，局部性强，$\\sigma$ 为带宽 |
| Sigmoid 核 | $\\tanh(a\\mathbf{x}^\\top\\mathbf{y}+b)$                                          | 与神经网络相关，不一定半正定           |

表中依次为核、公式和特点，其中 $c,d,\\sigma,a,b$ 为超参数。结论：核的选择与超参数调节决定了能挖掘什么结构。

## 局限

  - 需要存储和分解 $N\\times N$ 矩阵，时间 $O(N^3)$，空间 $O(N^2)$；大数据用 Nyström
    近似或随机傅里叶特征加速（见 [随机投影](0242_线性代数_PCA_随机投影.md)）
  - **原像问题**：特征空间中的点不一定对应原空间的点，所以难以直接“重构”或去噪
  - 对新样本需要用训练样本计算核，推断代价与 $N$ 成正比
  - 核参数（如 $\\sigma$）敏感，需要交叉验证

## 应用

  - 非线性降维与可视化、特征提取
  - 去噪（需要求近似原像）、新颖性检测
  - 与流形学习的关系：Isomap、LLE、Laplacian Eigenmaps 都可视为特定核的核 PCA（见
    [谱图论](0124_图论_谱图论.md)）

## Reference

  - Schölkopf, Smola & Müller (1998). Nonlinear Component Analysis as a
    Kernel Eigenvalue Problem
  - [Kernel principal component analysis -
    Wikipedia](https://en.wikipedia.org/wiki/Kernel_principal_component_analysis)
