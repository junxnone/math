-----

| Title     | 概率论 期望方差与矩 Jensen不等式                                |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:18:12Z`                              |
| Updated @ | `2026-12-17T01:26:09Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/270) |

-----

# Jensen 不等式

Jensen 不等式说：凸函数的期望不小于期望的函数值。它由凸性直接得到，却是证明 KL 散度非负、EM 算法单调、AM-GM
不等式等一大批结论的关键。凸函数见
[函数凹凸性与拐点](0190_微积分_导数与微分_函数凹凸性与拐点.md)。

## 不等式

设 $\\varphi$ 是凸函数，$X$ 是随机变量且 $\\mathbb{E}\[X\]$ 与
$\\mathbb{E}\[\\varphi(X)\]$ 都存在，则：

$$
\\varphi\\bigl(\\mathbb{E}\[X\]\\bigr)\\le\\mathbb{E}\\bigl\[\\varphi(X)\\bigr\]
$$

其中 $\\varphi$ 是凸函数（如 $x^2$、$e^x$、$-\\ln x$），$\\mathbb{E}$ 是期望。若
$\\varphi$ 是凹函数，不等号反向。若 $\\varphi$ 严格凸，等号当且仅当 $X$ 几乎处处为常数。有限形式（权重
$\\lambda\_i\\ge0,\\sum\\lambda\_i=1$）：

$$
\\varphi\\Bigl(\\sum\_i\\lambda\_ix\_i\\Bigr)\\le\\sum\_i\\lambda\_i\\varphi(x\_i)
$$

其中 $x\_i$ 是各点，$\\lambda\_i$ 是它们的权重（凸性的定义是 $n=2$ 的情形）。

## 证明思路

凸函数在任一点 $m=\\mathbb{E}\[X\]$ 处有支撑线：存在 $c$ 使得对所有
$x$，$\\varphi(x)\\ge\\varphi(m)+c(x-m)$（对可导函数，$c=\\varphi'(m)$，见
[常见函数导数表](0189_微积分_导数与微分_常见函数导数表.md)）。两边取期望：

$$
\\mathbb{E}\[\\varphi(X)\]\\ge\\varphi(m)+c\\bigl(\\mathbb{E}\[X\]-m\\bigr)=\\varphi(m)
$$

其中第二个等号因为 $\\mathbb{E}\[X\]=m$，线性项消失。

## 直接推论

| 函数                                         | 结论                                                                                                        |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| $\\varphi(x)=x^2$                          | $(\\mathbb{E}X)^2\\le\\mathbb{E}\[X^2\]$，即 $\\mathrm{Var}(X)\\ge0$                                        |
| $\\varphi(x)=e^x$                          | $e^{\\mathbb{E}X}\\le\\mathbb{E}\[e^X\]$（MGF 下界）                                                          |
| $\\varphi(x)=-\\ln x$                      | $\\mathbb{E}\[\\ln X\]\\le\\ln\\mathbb{E}\[X\]$（AM-GM 不等式的概率形式，见 [不等式 AM-GM 柯西](0184_Math_不等式AM_GM柯西.md)） |
| $\\varphi(x)=\\lvert x\\rvert^p$（$p\\ge1$） | $\\lvert\\mathbb{E}X\\rvert^p\\le\\mathbb{E}\\lvert X\\rvert^p$（Lyapunov / 范数单调）                          |

表中依次为所取的凸函数与结论。结论：许多经典不等式都是 Jensen 不等式的特殊情形。

## KL 散度非负

$$ D\_{\\mathrm{KL}}(P\\Vert
Q)=\\mathbb{E}\_P\\Bigl\[-\\ln\\frac{q(X)}{p(X)}\\Bigr\]\\ge-\\ln\\mathbb{E}\_P\\Bigl\[\\frac{q(X)}{p(X)}\\Bigr\]=-\\ln\\sum\_xq(x)=0
$$

其中第一步用了 $-\\ln$ 是凸函数的 Jensen 不等式（见 [互信息与 KL
散度](0086_信息论_互信息与KL散度.md)）。同理可证熵的上界
$H(X)\\le\\ln\\lvert\\mathcal{X}\\rvert$。

## ELBO 与 EM

对隐变量模型 $\\ln p(x)=\\ln\\int p(x,z),dz$，用任意分布 $q(z)$：

$$ \\ln
p(x)=\\ln\\mathbb{E}\_q\\Bigl\[\\frac{p(x,z)}{q(z)}\\Bigr\]\\ge\\mathbb{E}\_q\\Bigl\[\\ln\\frac{p(x,z)}{q(z)}\\Bigr\]=\\mathrm{ELBO}
$$

其中 $\\ln$ 是凹函数，不等号方向由 Jensen 给出。这个下界（证据下界）是 EM 算法与变分推断的出发点（见 [EM
算法](0144_数理统计_点估计_EM算法.md)、[变分推断](0146_数理统计_贝叶斯统计_变分推断.md)）。

## 实用提醒

  - **方向**：对凹函数（$\\ln,\\sqrt\\cdot$）符号相反：$\\mathbb{E}\[\\ln
    X\]\\le\\ln\\mathbb{E}X$
  - 近似差距：Jensen 间隙约为
    $\\tfrac12\\varphi''(\\mu)\\mathrm{Var}(X)$，方差越大差距越大
  - 例：对数正态变量
    $\\mathbb{E}\[e^Y\]=e^{\\mu+\\sigma^2/2}\>e^{\\mu}$（$Y\\sim\\mathcal{N}(\\mu,\\sigma^2)$），忽略这个差距会导致系统性低估（如对数收益的复利）

## 应用

  - 概率与信息论中的各种不等式、风险厌恶（凹效用）
  - 机器学习：ELBO、重要性加权自编码器（IWAE）、对数似然的下界
  - 统计：证明估计量的偏差（如样本标准差是总体标准差的有偏估计）

## Reference

  - Cover & Thomas, *Elements of Information Theory*, Section 2.6
  - [Jensen's inequality -
    Wikipedia](https://en.wikipedia.org/wiki/Jensen%27s_inequality)
