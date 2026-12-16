-----

| Title     | 优化理论 线性规划 最优传输 Sinkhorn算法                           |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:44:55Z`                              |
| Updated @ | `2026-12-16T10:44:55Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/334) |

-----

# Sinkhorn 算法

Sinkhorn 算法通过给最优传输加**熵正则**，把原来的线性规划变成一个可以用简单的“行列归一化”迭代求解的问题，并且可以在 GPU
上高效并行。它使最优传输在机器学习（生成模型、领域适应、排序、注意力）中真正可用。最优传输见
[最优传输](0151_优化理论_线性规划_最优传输.md)。

## 熵正则最优传输

给定两个离散分布
$\\mathbf{a}\\in\\Delta\_n$、$\\mathbf{b}\\in\\Delta\_m$（概率向量）与代价矩阵
$C\\in\\mathbb{R}^{n\\times m}$（$C\_{ij}$ 是把一单位质量从 $i$ 运到 $j$ 的代价）：

$$ \\min\_{P\\in U(\\mathbf{a},\\mathbf{b})}\\ \\langle
P,C\\rangle-\\varepsilon H(P),\\qquad
U(\\mathbf{a},\\mathbf{b})=\\bigl{P\\ge0:\\ P\\mathbf{1}=\\mathbf{a},\\
P^\\top\\mathbf{1}=\\mathbf{b}\\bigr} $$

其中 $P$ 是运输方案（耦合），$\\langle P,C\\rangle=\\sum\_{ij}P\_{ij}C\_{ij}$
是总代价，$H(P)=-\\sum\_{ij}P\_{ij}(\\ln P\_{ij}-1)$ 是熵（见
[熵](0085_信息论_熵.md)），$\\varepsilon\>0$ 是正则强度。$\\varepsilon\\to0$
恢复原始最优传输；$\\varepsilon\\to\\infty$ 趋于
$P=\\mathbf{a}\\mathbf{b}^\\top$（独立耦合）。熵项使目标**强凸**，解唯一且光滑。

## 解的结构

写出拉格朗日函数并对 $P\_{ij}$ 求导，最优解必有如下乘积形式：

$$ P\_{ij}=u\_i,K\_{ij},v\_j,\\qquad K\_{ij}=e^{-C\_{ij}/\\varepsilon}
$$

其中 $K$ 是 Gibbs
核，$\\mathbf{u}\\in\\mathbb{R}^n\_{\>0}$，$\\mathbf{v}\\in\\mathbb{R}^m\_{\>0}$
是缩放向量（对应两组边缘约束的对偶变量
$u\_i=e^{f\_i/\\varepsilon}$，$v\_j=e^{g\_j/\\varepsilon}$，见 [KKT
条件](0329_优化理论_约束优化与对偶_KKT条件.md)）。即
$P=\\mathrm{diag}(\\mathbf{u}),K,\\mathrm{diag}(\\mathbf{v})$：核矩阵的行、列被缩放使得边缘等于
$\\mathbf{a},\\mathbf{b}$。

## Sinkhorn 迭代

交替满足两个边缘约束：

$$
\\mathbf{u}\\leftarrow\\frac{\\mathbf{a}}{K\\mathbf{v}},\\qquad\\mathbf{v}\\leftarrow\\frac{\\mathbf{b}}{K^\\top\\mathbf{u}}
$$

其中除法是逐元素的。每步只需一次矩阵–向量乘
$O(nm)$，易于并行与自动微分。等价于**矩阵缩放**（Sinkhorn–Knopp）：反复归一化行和列，使矩阵变为双随机（见
[矩阵乘积](0027_线性代数_Matrix_矩阵乘积.md)）；也等价于在 KL 散度下的交替投影（Bregman 投影，见 [互信息与
KL 散度](0086_信息论_互信息与KL散度.md)）。

## 收敛性与 $\\varepsilon$ 的权衡

| $\\varepsilon$ | 解的性质              | 迭代收敛                                                        | 数值                                 |
| -------------- | ----------------- | ----------------------------------------------------------- | ---------------------------------- |
| 大              | 平滑、接近独立耦合，偏离真实 OT | 很快（线性，速率与 $e^{-\\lVert C\\rVert\_\\infty/\\varepsilon}$ 有关） | 稳定                                 |
| 小              | 接近稀疏的真实 OT 方案     | 慢，需要 $O(\\varepsilon^{-1})$ 以上步                             | $K=e^{-C/\\varepsilon}$ 下溢，需在对数域计算 |

表中依次为 $\\varepsilon$ 大小、解的性质、迭代收敛与数值。收敛速率在 Hilbert 射影度量下是线性的（Birkhoff
压缩）。对精度 $\\delta$，复杂度约 $\\tilde O(nm/\\delta^2)$ 的近线性（相对原 LP 的
$O(n^3\\log n)$ 大幅下降）。

**对数域稳定实现**：用 $\\ln\\mathbf{u},\\ln\\mathbf{v}$ 并以 log-sum-exp 更新：

$$
f\_i\\leftarrow-\\varepsilon,\\mathrm{LSE}*j\\Bigl(\\frac{g\_j-C*{ij}}{\\varepsilon}\\Bigr)+\\varepsilon\\ln
a\_i,\\qquad\\mathrm{LSE}\_j(z\_j)=\\ln\\sum\_je^{z\_j} $$

其中 $f,g$ 是对偶势，避免 $\\varepsilon$ 很小时的下溢（见 [指数与对数](0181_Math_指数与对数.md)
中的数值稳定技巧）。

## 例子

$\\mathbf{a}=\\mathbf{b}=(0.5,0.5)$，$C=\\begin{pmatrix}0&1\\1&0\\end{pmatrix}$，$\\varepsilon=0.5$：$K=\\begin{pmatrix}1\&e^{-2}\\e^{-2}&1\\end{pmatrix}\\approx\\begin{pmatrix}1&0.135\\0.135&1\\end{pmatrix}$。对称性使
$\\mathbf{u}=\\mathbf{v}=c\\mathbf{1}$，$c(1+0.135)=0.5/c$ 的行和约束，得
$P\\approx\\begin{pmatrix}0.44&0.06\\0.06&0.44\\end{pmatrix}$：大部分质量留在对角线（代价
0），少量被“熵”扩散到非对角。$\\varepsilon\\to0$ 时 $P\\to\\mathrm{diag}(0.5,0.5)$。

## Sinkhorn 散度

熵正则 OT 值有偏（$W\_\\varepsilon(\\mu,\\mu)\\ne0$）。去偏的 Sinkhorn 散度
$S\_\\varepsilon(\\mu,\\nu)=W\_\\varepsilon(\\mu,\\nu)-\\frac12W\_\\varepsilon(\\mu,\\mu)-\\frac12W\_\\varepsilon(\\nu,\\nu)$
是真正的散度，当 $\\varepsilon$ 在 $0$ 与 $\\infty$ 间变化时在 Wasserstein 距离与 MMD
之间插值（见 [Wasserstein
距离](0168_信息论_互信息与KL散度_Wasserstein距离.md)）。梯度可通过展开迭代或隐函数定理反传（见
[隐函数定理](0202_微积分_多元函数微分_隐函数定理.md)）。

## 应用

  - 生成模型与分布对齐（Wasserstein GAN 的替代、Sinkhorn 损失）、域适应
  - 可微分排序与匹配：Sinkhorn 层把得分矩阵变为软置换矩阵（如 SuperGlue、可微排序）；与注意力的关系：softmax
    是单边的行归一化，Sinkhorn 同时归一化行列
  - 重心计算与形状/直方图插值、单细胞轨迹推断（见 [最优传输](0151_优化理论_线性规划_最优传输.md)）
  - 计算机视觉：图像颜色迁移、特征匹配

## Reference

  - Cuturi, M. (2013). Sinkhorn Distances: Lightspeed Computation of
    Optimal Transport
  - Peyré & Cuturi, *Computational Optimal Transport*, Chapter 4
  - Sinkhorn & Knopp (1967). Concerning nonnegative matrices and doubly
    stochastic matrices
  - [Sinkhorn's theorem -
    Wikipedia](https://en.wikipedia.org/wiki/Sinkhorn%27s_theorem)
