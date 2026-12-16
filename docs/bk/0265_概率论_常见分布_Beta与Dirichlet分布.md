-----

| Title     | 概率论 常见分布 Beta与Dirichlet分布                           |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:17:57Z`                              |
| Updated @ | `2026-12-16T10:17:57Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/265) |

-----

# Beta 与 Dirichlet 分布

Beta 分布是定义在 $\[0,1\]$ 上的分布，用来表示“概率的概率”。Dirichlet
分布是它的多维推广，定义在单纯形上，表示“类别概率向量的分布”。两者分别是二项/多项分布的共轭先验，在贝叶斯推断与主题模型中地位核心。Beta
函数见 [Gamma 函数与 Beta 函数](0195_微积分_积分_Gamma函数与Beta函数.md)。

## Beta 分布

$X\\sim\\mathrm{Beta}(a,b)$，$a,b\>0$：

$$
f(x)=\\frac{x^{a-1}(1-x)^{b-1}}{B(a,b)},\\quad0\<x\<1,\\qquad\\mathbb{E}\[X\]=\\frac{a}{a+b},\\qquad\\mathrm{Var}(X)=\\frac{ab}{(a+b)^2(a+b+1)}
$$

其中 $B(a,b)=\\frac{\\Gamma(a)\\Gamma(b)}{\\Gamma(a+b)}$ 是归一化常数。参数含义：$a,b$
像是“伪计数”，$a-1$ 次成功与 $b-1$ 次失败。形状：

| 参数       | 形状                        |
| -------- | ------------------------- |
| $a=b=1$  | 均匀分布 $U(0,1)$             |
| $a=b\>1$ | 单峰，关于 $\\frac12$ 对称，越大越集中 |
| $a,b\<1$ | U 形，质量集中在 0 和 1 附近        |
| $a\>b$   | 偏向 1                      |

表中列出参数范围及对应的形状。

## 与二项分布共轭

先验 $p\\sim\\mathrm{Beta}(a,b)$，观测到 $n$ 次试验中 $k$ 次成功（似然 $\\propto
p^k(1-p)^{n-k}$）：

$$ p\\mid\\text{data}\\sim\\mathrm{Beta}(a+k,\\ b+n-k) $$

其中后验仍是 Beta，只是参数加上了观测计数，这就是共轭性（见
[共轭先验](0266_概率论_常见分布_共轭先验.md)、[伯努利与二项分布](0261_概率论_常见分布_伯努利与二项分布.md)）。后验均值
$\\frac{a+k}{a+b+n}$ 是先验均值与频率 $\\frac kn$ 的加权平均，数据越多越接近频率；$a=b=1$
时即拉普拉斯平滑 $\\frac{k+1}{n+2}$（见
[贝叶斯推断](0008_概率论_条件概率与贝叶斯_贝叶斯推断进阶.md)）。

## Dirichlet 分布

$\\boldsymbol\\pi\\sim\\mathrm{Dir}(\\boldsymbol\\alpha)$，$\\boldsymbol\\alpha=(\\alpha\_1,\\dots,\\alpha\_K)$，$\\alpha\_k\>0$，支撑是单纯形
${\\pi\_k\\ge0,\\sum\\pi\_k=1}$：

$$
f(\\boldsymbol\\pi)=\\frac{\\Gamma(\\alpha\_0)}{\\prod\_k\\Gamma(\\alpha\_k)}\\prod\_{k=1}^K\\pi\_k^{\\alpha\_k-1},\\qquad\\alpha\_0=\\sum\_k\\alpha\_k,\\qquad\\mathbb{E}\[\\pi\_k\]=\\frac{\\alpha\_k}{\\alpha\_0}
$$

其中 $\\alpha\_k$ 是第 $k$ 类的伪计数，$\\alpha\_0$ 是总浓度：$\\alpha\_0$
大时样本接近均值，小时稀疏。$K=2$ 就是 Beta 分布。

  - $\\alpha\_k=1$：单纯形上的均匀分布
  - $\\alpha\_k\<1$：偏好稀疏的向量（少数类别占大部分质量）
  - 对类别/多项分布共轭：后验 $\\mathrm{Dir}(\\boldsymbol\\alpha+\\mathbf{n})$（见
    [类别分布与多项分布](0262_概率论_常见分布_类别分布与多项分布.md)）

## 采样

  - Beta：$X=\\frac{G\_1}{G\_1+G\_2}$，$G\_1\\sim\\mathrm{Gamma}(a,1)$，$G\_2\\sim\\mathrm{Gamma}(b,1)$
    独立
  - Dirichlet：$\\pi\_k=\\frac{G\_k}{\\sum\_jG\_j}$，$G\_k\\sim\\mathrm{Gamma}(\\alpha\_k,1)$
    独立

其中 Gamma 变量的归一化给出单纯形上的点。

## 聚合与边缘性质

  - 边缘：$\\pi\_k\\sim\\mathrm{Beta}(\\alpha\_k,\\alpha\_0-\\alpha\_k)$
  - 聚合性：把若干类别合并，参数相加（仍是 Dirichlet）
  - 协方差：$\\mathrm{Cov}(\\pi\_j,\\pi\_k)=-\\frac{\\alpha\_j\\alpha\_k}{\\alpha\_0^2(\\alpha\_0+1)}\<0$

## 应用

  - **A/B 测试与点击率估计**：Beta–二项贝叶斯更新，多臂老虎机的汤普森采样
  - **主题模型（LDA）**：文档的主题比例与主题的词分布都用 Dirichlet 先验
  - **贝叶斯非参数**：狄利克雷过程（DP）是 Dirichlet 分布向无穷维的推广
  - **标签平滑与不确定性建模**：Evidential Deep Learning 用 Dirichlet 表示类别概率的不确定性
  - **混合模型**：混合权重的先验（见 [混合高斯模型](0267_概率论_常见分布_混合高斯模型.md)）

## Reference

  - Bishop, *Pattern Recognition and Machine Learning*, Sections 2.1–2.2
  - [Beta distribution -
    Wikipedia](https://en.wikipedia.org/wiki/Beta_distribution)
  - [Dirichlet distribution -
    Wikipedia](https://en.wikipedia.org/wiki/Dirichlet_distribution)
