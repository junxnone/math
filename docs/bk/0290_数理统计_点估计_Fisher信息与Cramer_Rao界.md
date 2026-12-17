-----

| Title     | 数理统计 点估计 Fisher信息与Cramer-Rao界                       |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:31:51Z`                              |
| Updated @ | `2026-12-17T01:26:22Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/290) |

-----

# Fisher 信息与 Cramer-Rao 界

Fisher 信息度量数据中关于参数含有多少信息；Cramér–Rao 下界则给出：任何无偏估计量的方差不可能小于 Fisher
信息的倒数。它划定了估计精度的理论极限。点估计与 MLE 见 [最大似然估计
MLE](0287_数理统计_点估计_最大似然估计.md)。

## Fisher 信息

设 $p(x;\\theta)$
为模型，得分函数（对数似然的导数）$s(\\theta)=\\frac{\\partial}{\\partial\\theta}\\ln
p(X;\\theta)$。Fisher 信息：

$$
I(\\theta)=\\mathbb{E}\\bigl\[s(\\theta)^2\\bigr\]=\\mathrm{Var}\\bigl(s(\\theta)\\bigr)=-\\mathbb{E}\\Bigl\[\\frac{\\partial^2}{\\partial\\theta^2}\\ln
p(X;\\theta)\\Bigr\] $$

其中期望对 $X\\sim p(\\cdot;\\theta)$ 取。性质：得分函数均值为零 $\\mathbb{E}\[s\]=0$，所以
$I$ 等于方差；第三个等号说明 $I$ 也是对数似然曲率（负二阶导）的期望——似然在峰值处越“尖”，信息越多。$n$
个独立样本的信息可加：$I\_n(\\theta)=nI(\\theta)$（见
[期望方差与矩](0064_概率论_期望方差与矩.md)、[Hessian
矩阵](0200_微积分_多元函数微分_Hessian矩阵.md)）。

多参数时为 Fisher 信息矩阵
$I(\\boldsymbol\\theta)\_{ij}=\\mathbb{E}\\bigl\[\\partial\_i\\ln
p\\cdot\\partial\_j\\ln p\\bigr\]$，半正定。

## Cramér–Rao 下界

对 $\\theta$ 的任意无偏估计量 $\\hat\\theta$（在正则条件下）：

$$
\\mathrm{Var}(\\hat\\theta)\\ge\\frac{1}{I\_n(\\theta)}=\\frac{1}{nI(\\theta)}
$$

其中 $I\_n$ 是 $n$
个样本的总信息。多参数时：$\\mathrm{Cov}(\\hat{\\boldsymbol\\theta})\\succeq
I\_n(\\boldsymbol\\theta)^{-1}$（矩阵半正定序）。达到下界的估计量称为**有效估计量**。推广到有偏估计
$\\mathbb{E}\\hat\\theta=\\theta+b(\\theta)$：$\\mathrm{Var}(\\hat\\theta)\\ge\\frac{(1+b'(\\theta))^2}{I\_n(\\theta)}$。

## 证明思路

由柯西–施瓦茨不等式：$\\mathrm{Cov}(\\hat\\theta,s)^2\\le\\mathrm{Var}(\\hat\\theta)\\mathrm{Var}(s)$。而无偏性意味着
$\\mathrm{Cov}(\\hat\\theta,s)=\\frac{d}{d\\theta}\\mathbb{E}\\hat\\theta=1$，所以
$1\\le\\mathrm{Var}(\\hat\\theta),I\_n(\\theta)$（见 [不等式 AM-GM
柯西](0184_Math_不等式AM_GM柯西.md)）。

## 例子

| 模型                                      | $I(\\theta)$          | 下界 $\\frac{1}{nI}$      | 有效估计量                |
| --------------------------------------- | --------------------- | ----------------------- | -------------------- |
| $\\mathcal{N}(\\mu,\\sigma^2)$，估 $\\mu$ | $\\frac1{\\sigma^2}$  | $\\frac{\\sigma^2}{n}$  | $\\bar X$            |
| 伯努利 $p$                                 | $\\frac{1}{p(1-p)}$   | $\\frac{p(1-p)}{n}$     | $\\hat p=\\bar X$    |
| 泊松 $\\lambda$                           | $\\frac1\\lambda$     | $\\frac\\lambda n$      | $\\bar X$            |
| 指数 $\\lambda$（估 $\\lambda$）             | $\\frac1{\\lambda^2}$ | $\\frac{\\lambda^2}{n}$ | MLE $1/\\bar X$ 渐近达到 |

表中列出模型、Fisher 信息、下界与达到下界的估计量，其中 $\\mu,\\sigma^2,p,\\lambda$
是各分布的参数。结论：样本均值在许多指数族模型中恰好达到下界（见
[指数族分布](0138_概率论_常见分布_指数族分布.md)）。

## 与 MLE 的关系

在正则条件下 MLE 渐近正态且渐近达到下界：

$$ \\sqrt
n\\bigl(\\hat\\theta\_{\\mathrm{MLE}}-\\theta\\bigr)\\xrightarrow{d}\\mathcal{N}\\bigl(0,I(\\theta)^{-1}\\bigr)
$$

其中 $I(\\theta)^{-1}$ 是单个样本的 Fisher 信息的逆。因此用观测信息 $-\\ell''(\\hat\\theta)$
估计 $I$，可以构造 Wald 置信区间 $\\hat\\theta\\pm
z\_{\\alpha/2}/\\sqrt{I\_n(\\hat\\theta)}$（见 [区间估计](0071_数理统计_区间估计.md)）。

## 几何与信息论意义

  - Fisher 信息矩阵是统计流形上的黎曼度量（Fisher–Rao 度量），局部上等于 KL
    散度的二阶展开：$D\_{\\mathrm{KL}}(p\_\\theta\\Vert
    p\_{\\theta+\\delta})\\approx\\frac12\\delta^\\top
    I(\\theta)\\delta$（见 [互信息与 KL 散度](0086_信息论_互信息与KL散度.md)）
  - **自然梯度**：用 $I(\\theta)^{-1}\\nabla L$ 作更新方向，在参数空间的曲率上做归一化，与参数化无关（见
    [二阶方法与拟牛顿](0082_优化理论_二阶方法与拟牛顿.md)）

## 应用

  - 实验设计：最大化 Fisher 信息（D-最优设计）
  - 深度学习：K-FAC、EWC（弹性权重巩固，用 Fisher 对角衡量参数重要性避免遗忘）、自然梯度、信赖域策略优化（TRPO）
  - 估计理论：判断估计量是否已经最优；测量精度的物理极限（量子 Fisher 信息）
  - 杰弗里斯先验：$p(\\theta)\\propto\\sqrt{\\lvert
    I(\\theta)\\rvert}$，参数化不变的无信息先验

## Reference

  - Casella & Berger, *Statistical Inference*, Section 7.3
  - Cover & Thomas, *Elements of Information Theory*, Section 11.10
  - [Fisher information -
    Wikipedia](https://en.wikipedia.org/wiki/Fisher_information)
  - [Cramér–Rao bound -
    Wikipedia](https://en.wikipedia.org/wiki/Cram%C3%A9r%E2%80%93Rao_bound)
