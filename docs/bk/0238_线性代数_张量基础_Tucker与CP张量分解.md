-----

| Title     | 线性代数 张量基础 Tucker与CP张量分解                             |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:10:45Z`                              |
| Updated @ | `2026-12-16T10:10:45Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/238) |

-----

# Tucker 与 CP 张量分解

矩阵分解（SVD）把二维数据分成低秩因子，张量分解把它推广到三维及更高维数据。CP 分解把张量写成若干秩 1 张量之和，Tucker
分解则写成“核心张量 × 各模的因子矩阵”。张量基础见 [张量基础](0047_线性代数_张量基础.md)。

## CP 分解（CANDECOMP/PARAFAC）

三阶张量 $\\mathcal{X}\\in\\mathbb{R}^{I\\times J\\times K}$ 的秩 $R$ CP 分解：

$$
\\mathcal{X}\\approx\\sum\_{r=1}^R\\mathbf{a}*r\\circ\\mathbf{b}*r\\circ\\mathbf{c}*r,\\qquad
x*{ijk}\\approx\\sum*{r=1}^Ra*{ir}b\_{jr}c\_{kr} $$

其中：

  - $\\circ$：向量外积，$\\mathbf{a}\_r\\circ\\mathbf{b}\_r\\circ\\mathbf{c}\_r$
    是一个秩 1 张量
  - $A=\[\\mathbf{a}\_1\\cdots\\mathbf{a}\_R\]\\in\\mathbb{R}^{I\\times
    R}$，$B,C$ 同理：因子矩阵
  - $R$：秩，参数量 $R(I+J+K)$，远小于原张量的 $IJK$

在适当条件下（Kruskal 条件），CP 分解是**唯一的**（除缩放和排列），这是它相对矩阵分解（有旋转不确定性）的重要优势。

## Tucker 分解

$$
\\mathcal{X}\\approx\\mathcal{G}\\times\_1A\\times\_2B\\times\_3C,\\qquad
x\_{ijk}\\approx\\sum\_{p,q,s}g\_{pqs},a\_{ip}b\_{jq}c\_{ks} $$

其中：

  - $\\mathcal{G}\\in\\mathbb{R}^{P\\times Q\\times
    S}$：核心张量，刻画各模式因子之间的相互作用
  - $A\\in\\mathbb{R}^{I\\times P}$，$B\\in\\mathbb{R}^{J\\times
    Q}$，$C\\in\\mathbb{R}^{K\\times S}$：各模式的因子矩阵（通常列正交）
  - $\\times\_n$：沿第 $n$ 模的矩阵乘积（模态积）

CP 是 Tucker 的特例：核心张量是超对角张量（$g\_{pqs}\\neq0$ 仅当 $p=q=s$）。

## HOSVD

高阶 SVD 是一种计算 Tucker 分解的方法：把张量沿各模展开为矩阵 $X\_{(n)}$，对每个做
SVD，取前几个左奇异向量作为因子矩阵 $A,B,C$，再用
$\\mathcal{G}=\\mathcal{X}\\times\_1A^\\top\\times\_2B^\\top\\times\_3C^\\top$
得到核心（见 [SVD](0012_线性代数_SVD.md)）。再用 HOOI（高阶正交迭代）改进，得到更好的近似。HOSVD
并不能保证最优截断，不同于矩阵的 Eckart–Young 定理（见 [低秩近似
Eckart-Young](0236_线性代数_Matrix_矩阵分解_低秩近似Eckart-Young.md)）。

## 比较

| 方面   | CP                      | Tucker         |
| ---- | ----------------------- | -------------- |
| 结构   | 秩 1 张量之和                | 核心张量 × 因子矩阵    |
| 参数量  | $R(I+J+K)$              | $PQS+IP+JQ+KS$ |
| 唯一性  | 温和条件下唯一                 | 不唯一（可旋转因子）     |
| 可解释性 | 每个成分是一个“潜在因子”           | 核心描述因子交互       |
| 拟合难度 | 最佳秩 $R$ 近似可能不存在，求秩 NP 难 | 可由 HOSVD 稳定求解  |

表中依次为比较方面、CP 与 Tucker 的特点。结论：想要可解释的潜因子用 CP，想要稳定压缩用 Tucker。

## 求解（CP-ALS）

交替最小二乘：固定 $B,C$，解 $A$ 的线性最小二乘问题，然后轮流更新：

$$ A\\leftarrow X\_{(1)}(C\\odot B)\\bigl(C^\\top C\\ast B^\\top
B\\bigr)^{\\dagger} $$

其中 $\\odot$ 是 Khatri–Rao 积（列方向的克罗内克积，见
[克罗内克积](0026_线性代数_Matrix_克罗内克积.md)），$\\ast$
是哈达玛积（见 [哈达玛积](0028_线性代数_Matrix_哈达玛乘积.md)），$\\dagger$ 是伪逆（见
[伪逆](0043_线性代数_Matrix_伪逆.md)）。

## 应用

  - **神经网络压缩**：把卷积核 $C\_{out}\\times C\_{in}\\times k\\times k$ 做
    CP/Tucker 分解，用小卷积串联代替（如 Tucker-2 压缩）
  - **推荐与知识图谱**：用户–物品–上下文张量的潜因子分析、RESCAL
  - **信号处理与化学计量学**：盲源分离、荧光光谱的成分识别
  - **多维数据压缩**：视频、高光谱图像、脑成像

## Reference

  - Kolda & Bader (2009). Tensor Decompositions and Applications, *SIAM
    Review*
  - [Tensor decomposition -
    Wikipedia](https://en.wikipedia.org/wiki/Tensor_decomposition)
