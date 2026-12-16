-----

| Title     | 信息论 互信息与KL散度 Wasserstein距离                          |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T09:40:17Z`                              |
| Updated @ | `2026-12-16T09:40:17Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/168) |

-----

# Wasserstein 距离

Wasserstein 距离（又称推土机距离，Earth Mover's Distance）度量把一个分布“搬运”成另一个分布所需的最小代价。与
KL、JS 不同，它考虑样本空间本身的几何距离，所以两个分布支撑不重叠时仍然有意义、有梯度。

## 定义

$$
W\_p(P,Q)=\\Bigl(\\inf\_{\\gamma\\in\\Pi(P,Q)}\\mathbb{E}\_{(x,y)\\sim\\gamma}\\bigl\[d(x,y)^p\\bigr\]\\Bigr)^{1/p}
$$

其中：

  - $P,Q$：两个概率分布
  - $\\Pi(P,Q)$：所有边缘分别为 $P$ 和 $Q$ 的联合分布（“运输方案”）集合
  - $\\gamma(x,y)$：一个运输方案，表示从 $x$ 搬到 $y$ 的质量
  - $d(x,y)$：地面距离（如欧氏距离）；$p\\ge1$ 是阶数，最常用 $p=1$ 和 $p=2$
  - $\\inf$：对所有方案取最小代价

这是 Kantorovich 形式的最优传输问题（见 [最优传输](0151_优化理论_线性规划_最优传输.md)），$W\_p$ 是 $p$
阶 Wasserstein 度量，满足度量的全部公理（对称、三角不等式）。

## 一维情形与例子

一维时有闭式解：

$$ W\_1(P,Q)=\\int\_{-\\infty}^{\\infty}\\lvert
F\_P(x)-F\_Q(x)\\rvert,dx=\\int\_0^1\\lvert
F\_P^{-1}(u)-F\_Q^{-1}(u)\\rvert,du $$

其中 $F\_P,F\_Q$ 是累积分布函数，$F^{-1}$ 是其反函数（分位数函数）。即对两个 CDF 之间的面积积分。

例：$P=\\delta\_0$，$Q=\\delta\_\\theta$（两个点质量）。$W\_1=\\lvert\\theta\\rvert$
随 $\\theta$ 连续变化；而 $\\mathrm{JS}$ 在 $\\theta\\neq0$ 时恒为
$\\ln2$，$D\_{\\mathrm{KL}}=\\infty$（见 [JS
散度](0166_信息论_互信息与KL散度_JS散度.md)）。

两个高斯 $\\mathcal{N}(\\mu\_1,\\sigma\_1^2)$ 与
$\\mathcal{N}(\\mu\_2,\\sigma\_2^2)$：

$$ W\_2^2=(\\mu\_1-\\mu\_2)^2+(\\sigma\_1-\\sigma\_2)^2 $$

其中 $\\mu\_i,\\sigma\_i$ 为均值与标准差。

## Kantorovich–Rubinstein 对偶（$W\_1$）

$$ W\_1(P,Q)=\\sup\_{\\lVert f\\rVert\_L\\le1}\\Bigl(\\mathbb{E}*{x\\sim
P}\[f(x)\]-\\mathbb{E}*{x\\sim Q}\[f(x)\]\\Bigr) $$

其中：

  - $f$：1-Lipschitz 函数，即 $\\lvert f(x)-f(y)\\rvert\\le d(x,y)$（见
    [极限与连续](0049_微积分_极限与连续.md) 的 Lipschitz 概念）
  - 含义：找一个“变化不太快”的评分函数，使它在两个分布上的期望差最大

这个形式只需从 $P,Q$ 采样就能估计，是 WGAN 的基础。

## 与 KL、JS 的对比

| 度量          | 分布不重叠时     | 是否度量几何 | 计算                   |
| ----------- | ---------- | ------ | -------------------- |
| KL          | $+\\infty$ | 否      | 闭式或采样估计              |
| JS          | 常数 $\\ln2$ | 否      | 采样估计                 |
| Wasserstein | 有限、随距离变化   | 是      | 线性规划或 Sinkhorn，高维代价高 |

表中各行是度量、分布支撑不相交时的行为、是否利用样本间距离、计算方式。结论：需要在低维流形、不重叠分布间提供有意义的梯度时选
Wasserstein，代价是计算更贵。

## 计算方法

  - 离散分布：求解线性规划（运输问题），复杂度大约 $O(n^3\\log n)$
  - 熵正则 + Sinkhorn 迭代：近似解，复杂度约 $O(n^2)$，可在 GPU 上并行
  - 切片 Wasserstein：沿随机方向投影到一维再用闭式解平均，高维下快得多

## 应用

  - 生成模型：WGAN 用 $W\_1$ 的对偶形式作损失，训练更稳定（需要 Lipschitz 约束，如权重裁剪或梯度惩罚）
  - 图像检索与颜色直方图比较、词移距离（Word Mover's Distance）
  - 域适应、分布对齐、重心（Wasserstein barycenter）与形状插值

## Reference

  - Villani, C. *Optimal Transport: Old and New*
  - Arjovsky, Chintala & Bottou (2017). Wasserstein GAN
  - [Wasserstein metric -
    Wikipedia](https://en.wikipedia.org/wiki/Wasserstein_metric)
