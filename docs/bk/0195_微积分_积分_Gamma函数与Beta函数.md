-----

| Title     | 微积分 积分 Gamma函数与Beta函数                               |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T09:55:17Z`                              |
| Updated @ | `2026-12-16T09:55:17Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/195) |

-----

# Gamma 函数与 Beta 函数

Gamma 函数把阶乘推广到实数（乃至复数），Beta 函数是它的“组合数版本”。它们出现在 Gamma、Beta、卡方、$t$
分布的归一化常数里，是概率统计里使用频率很高的特殊函数。

## Gamma 函数

$$ \\Gamma(z)=\\int\_0^\\infty t^{z-1}e^{-t},dt,\\qquad z\>0 $$

其中 $z$ 为参数（可延拓到复平面，除去非正整数）。这是一个反常积分（见 [反常积分](0193_微积分_积分_反常积分.md)）。

性质：

  - **递推**：$\\Gamma(z+1)=z,\\Gamma(z)$，由分部积分得到（见
    [换元积分与分部积分](0192_微积分_积分_换元积分与分部积分.md)）
  - **阶乘**：$\\Gamma(n+1)=n\!$，$n=0,1,2,\\dots$
  - **特殊值**：$\\Gamma(1)=1$，$\\Gamma(\\tfrac12)=\\sqrt\\pi$（来自高斯积分，见
    [高斯积分](0194_微积分_积分_高斯积分.md)），于是
    $\\Gamma(\\tfrac32)=\\frac{\\sqrt\\pi}2$
  - **反射公式**：$\\Gamma(z)\\Gamma(1-z)=\\dfrac{\\pi}{\\sin\\pi z}$

## 斯特林公式

$$ n\!\\approx\\sqrt{2\\pi n}\\Bigl(\\frac ne\\Bigr)^n,\\qquad\\ln
n\!\\approx n\\ln n-n+\\tfrac12\\ln(2\\pi n) $$

其中 $n$ 为大整数，$e$ 为自然常数。它给出阶乘的渐近估计，用来估计组合数 $\\binom nk$ 与熵（见
[组合计数](0094_离散数学_组合计数.md)）。

## Beta 函数

$$
B(a,b)=\\int\_0^1t^{a-1}(1-t)^{b-1},dt=\\frac{\\Gamma(a),\\Gamma(b)}{\\Gamma(a+b)},\\qquad
a,b\>0 $$

其中 $a,b$ 为形状参数。整数时 $B(a,b)=\\frac{(a-1)\!(b-1)\!}{(a+b-1)\!}$，所以
$\\frac1{B(m+1,n+1)}$ 与二项式系数相关。

## 在概率分布中的角色

| 分布                      | 密度                                                                                                                           | 归一化常数                                       |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| Gamma$(\\alpha,\\beta)$ | $\\dfrac{\\beta^\\alpha}{\\Gamma(\\alpha)}x^{\\alpha-1}e^{-\\beta x}$                                                        | $\\dfrac{\\beta^\\alpha}{\\Gamma(\\alpha)}$ |
| Beta$(a,b)$             | $\\dfrac{x^{a-1}(1-x)^{b-1}}{B(a,b)}$                                                                                        | $\\dfrac1{B(a,b)}$                          |
| 卡方 $\\chi^2\_k$         | Gamma$(k/2,,1/2)$                                                                                                            | $\\dfrac1{2^{k/2}\\Gamma(k/2)}$             |
| Student $t\_\\nu$       | $\\dfrac{\\Gamma(\\frac{\\nu+1}2)}{\\sqrt{\\nu\\pi},\\Gamma(\\frac\\nu2)}\\bigl(1+\\frac{x^2}\\nu\\bigr)^{-\\frac{\\nu+1}2}$ | 含 $\\Gamma$                                 |

表中依次为分布、概率密度、归一化常数，$\\alpha,\\beta$ 分别是 Gamma 分布的形状与速率参数，$\\nu,k$
是自由度。结论：这些分布的归一化常数都是 $\\Gamma$ 或 $B$ 的值，Beta
分布是伯努利参数的共轭先验（见
[贝叶斯统计](0074_数理统计_贝叶斯统计.md)）。

## 应用

  - 贝叶斯推断：Beta–二项、Gamma–泊松共轭
  - 狄利克雷分布的归一化常数是多变量 Beta 函数
  - 高维球体积：$V\_d=\\dfrac{\\pi^{d/2}}{\\Gamma(\\frac d2+1)}R^d$，其中 $d$
    为维数、$R$ 为半径，用来解释维数灾难
  - 数值计算常用 $\\ln\\Gamma$ 避免溢出

## Reference

  - Abramowitz & Stegun, *Handbook of Mathematical Functions*, Chapter 6
  - [Gamma function -
    Wikipedia](https://en.wikipedia.org/wiki/Gamma_function)
  - [Beta function -
    Wikipedia](https://en.wikipedia.org/wiki/Beta_function)
