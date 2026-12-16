-----

| Title     | 数理统计 贝叶斯统计 MCMC采样 Gibbs采样                           |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:32:23Z`                              |
| Updated @ | `2026-12-16T10:32:23Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/300) |

-----

# Gibbs 采样

Gibbs 采样是一种 MCMC
方法：要从高维联合分布采样时，轮流对每个变量在给定其他变量的条件分布下重新采样。当条件分布容易采样时，它比一般的
Metropolis–Hastings 更简单，且没有拒绝步。MCMC 总览见 [MCMC
采样](0145_数理统计_贝叶斯统计_MCMC采样.md)。

## 算法

目标分布 $p(x\_1,\\dots,x\_d)$。初始化 $\\mathbf{x}^{(0)}$，第 $t$ 次迭代依次更新每个分量：

$$ x\_i^{(t+1)}\\sim p\\bigl(x\_i\\mid
x\_1^{(t+1)},\\dots,x\_{i-1}^{(t+1)},x\_{i+1}^{(t)},\\dots,x\_d^{(t)}\\bigr),\\qquad
i=1,\\dots,d $$

其中右边条件分布依赖于其他分量的**最新**取值。一轮（sweep）更新所有分量得到
$\\mathbf{x}^{(t+1)}$。得到的序列是马尔可夫链，目标分布 $p$ 是其平稳分布（见
[边缘分布与条件分布](0259_概率论_多维随机变量与协方差_边缘分布与条件分布.md)、[平稳分布](0276_概率论_随机过程初步_马尔可夫过程进阶_平稳分布.md)）。

## 为什么正确

更新第 $i$ 个分量的转移核满足对 $p$ 的细致平衡：

$$ p(\\mathbf{x}),K(\\mathbf{x}\\to\\mathbf{x}')=p(x\_{-i}),p(x\_i\\mid
x\_{-i}),p(x\_i'\\mid
x\_{-i})=p(\\mathbf{x}'),K(\\mathbf{x}'\\to\\mathbf{x}) $$

其中 $x\_{-i}$ 表示除第 $i$ 个之外的所有分量，$K$ 是只改变 $x\_i$ 的转移核。每个单变量更新都保持 $p$
不变，所以它们的复合也保持 $p$ 不变。它是 Metropolis–Hastings 的特例（接受率恒为 1）。

## 例子：二元高斯

$(x,y)\\sim\\mathcal{N}\\Bigl(0,\\begin{pmatrix}1&\\rho\\\\rho&1\\end{pmatrix}\\Bigr)$。条件分布
$x\\mid y\\sim\\mathcal{N}(\\rho y,,1-\\rho^2)$，$y\\mid
x\\sim\\mathcal{N}(\\rho x,,1-\\rho^2)$（见
[高斯分布](0005_概率论_常见分布_高斯分布进阶.md)）。迭代：

$$ x^{(t+1)}\\sim\\mathcal{N}\\bigl(\\rho
y^{(t)},1-\\rho^2\\bigr),\\qquad y^{(t+1)}\\sim\\mathcal{N}\\bigl(\\rho
x^{(t+1)},1-\\rho^2\\bigr) $$

其中 $\\rho$ 是相关系数。链的自相关为
$\\rho^2$：相关性越强（$\\lvert\\rho\\rvert\\to1$），每次只能沿坐标轴小步移动，混合越慢。

## 贝叶斯应用：共轭模型的条件分布

Gibbs 采样特别适合有共轭结构的层次模型：每个参数的**满条件分布**（full
conditional）形式已知。例：高斯均值与精度未知的模型，$\\mu\\mid\\tau,D\\sim$
高斯，$\\tau\\mid\\mu,D\\sim$ Gamma（见 [共轭先验](0266_概率论_常见分布_共轭先验.md)）。另外：

  - 混合模型：交替采样成员 $z\_i\\mid\\text{参数}$（类别分布）与参数 $\\mid z$（见
    [混合高斯模型](0267_概率论_常见分布_混合高斯模型.md)）
  - LDA 主题模型的“折叠” Gibbs 采样（Dirichlet–多项共轭，见 [Beta 与 Dirichlet
    分布](0265_概率论_常见分布_Beta与Dirichlet分布.md)）
  - 概率图模型：每个变量的条件只依赖马尔可夫毯（邻居），更新是局部的（见 [概率图模型](0274_概率论_概率图模型.md)）
  - 玻尔兹曼机、Ising 模型的采样

## 变体

| 变体                      | 思路                     |
| ----------------------- | ---------------------- |
| 分块 Gibbs                | 一次更新一组高度相关的变量，减少自相关    |
| 折叠（collapsed）Gibbs      | 把部分变量积分掉，只采样其余，通常混合更快  |
| 随机扫描                    | 每步随机选择一个分量更新，保持可逆性     |
| Metropolis-within-Gibbs | 某些条件分布无法直接采样时，用 MH 步替代 |
| 切片/自适应 Gibbs            | 条件分布用切片采样或自适应拒绝采样      |

表中列出变体及其思路。结论：当变量强相关时，分块与折叠可以显著提高效率。

## 诊断与实践

  - **预烧（burn-in）**：丢弃初始若干样本；用多条链检查 $\\hat R$ 收敛诊断
  - **自相关与有效样本量**：样本间相关，ESS $=N/(1+2\\sum\\rho\_k)$（见
    [遍历性](0277_概率论_随机过程初步_马尔可夫过程进阶_遍历性.md)）；可做稀释（thinning）
  - **多峰分布**：条件采样难以跨越低概率区域，可能困在一个峰；用并行回火
  - **性能**：强相关变量、高维时慢；可考虑 HMC（见 [Langevin
    动力学](0280_概率论_随机过程初步_布朗运动与伊藤积分_Langevin动力学.md)）

## Reference

  - Geman & Geman (1984). Stochastic Relaxation, Gibbs Distributions,
    and the Bayesian Restoration of Images
  - Bishop, *Pattern Recognition and Machine Learning*, Section 11.3
  - [Gibbs sampling -
    Wikipedia](https://en.wikipedia.org/wiki/Gibbs_sampling)
