-----

| Title     | 概率论 期望方差与矩 概率不等式 集中不等式Hoeffding                     |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:18:15Z`                              |
| Updated @ | `2026-12-16T10:18:15Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/271) |

-----

# 集中不等式 Hoeffding

集中不等式回答：随机变量（尤其是和或平均）以多大概率偏离它的期望？Hoeffding
不等式给出有界独立变量之和偏离均值的**指数级**尾界，是机器学习泛化理论的基本工具。基础的概率不等式见
[概率不等式](0137_概率论_期望方差与矩_概率不等式.md)。

## Hoeffding 不等式

设 $X\_1,\\dots,X\_n$ 独立，$X\_i\\in\[a\_i,b\_i\]$
几乎必然，$S\_n=\\sum\_iX\_i$，则对任意 $t\>0$：

$$ P\\bigl(S\_n-\\mathbb{E}S\_n\\ge
t\\bigr)\\le\\exp\\Bigl(-\\frac{2t^2}{\\sum\_{i=1}^n(b\_i-a\_i)^2}\\Bigr)
$$

其中 $\[a\_i,b\_i\]$ 是第 $i$ 个变量的取值范围，$t$ 是偏离量。双侧：$P(\\lvert
S\_n-\\mathbb{E}S\_n\\rvert\\ge t)\\le2\\exp(\\cdot)$。

对样本均值 $\\bar X=\\frac1n\\sum X\_i$，$X\_i\\in\[0,1\]$，$\\mathbb{E}\\bar
X=\\mu$：

$$ P\\bigl(\\lvert\\bar
X-\\mu\\rvert\\ge\\epsilon\\bigr)\\le2e^{-2n\\epsilon^2} $$

其中 $\\epsilon\>0$ 是允许的误差。尾概率随样本数 $n$ **指数**衰减，远强于 Chebyshev 的
$\\frac{\\sigma^2}{n\\epsilon^2}$（见 [概率不等式](0137_概率论_期望方差与矩_概率不等式.md)）。

## 证明思路（Chernoff 方法）

对任意 $\\lambda\>0$，由 Markov 不等式：

$$ P(S\_n-\\mathbb{E}S\_n\\ge t)\\le e^{-\\lambda
t},\\mathbb{E}\\bigl\[e^{\\lambda(S\_n-\\mathbb{E}S\_n)}\\bigr\]=e^{-\\lambda
t}\\prod\_i\\mathbb{E}\\bigl\[e^{\\lambda(X\_i-\\mathbb{E}X\_i)}\\bigr\]
$$

其中最后一个等号用了独立性（矩母函数乘积，见
[矩母函数与特征函数](0269_概率论_期望方差与矩_矩母函数与特征函数.md)）。**Hoeffding
引理**：对均值为 0 且 $X\\in\[a,b\]$ 的变量，$\\mathbb{E}\[e^{\\lambda X}\]\\le
e^{\\lambda^2(b-a)^2/8}$（用 [Jensen 不等式](0270_概率论_期望方差与矩_Jensen不等式.md)
的凸性证明）。代入后对 $\\lambda$ 取最优值
$\\lambda=\\frac{4t}{\\sum(b\_i-a\_i)^2}$ 得到结论。

## 例子：估计硬币偏置

抛硬币 $n$ 次，要使估计的频率与真实概率 $p$ 的误差 $\\epsilon=0.05$ 以内、置信度 $1-\\delta=0.95$：

$$ 2e^{-2n\\epsilon^2}\\le\\delta\\ \\Rightarrow\\
n\\ge\\frac{\\ln(2/\\delta)}{2\\epsilon^2}=\\frac{\\ln40}{2\\times0.0025}\\approx738
$$

其中 $\\delta=0.05$ 是失败概率。样本复杂度为
$O(\\epsilon^{-2}\\ln\\frac1\\delta)$，只依赖于精度和置信度，与总体分布细节无关。

## 其他常用的集中不等式

| 不等式             | 适用条件              | 特点                                          |
| --------------- | ----------------- | ------------------------------------------- |
| Hoeffding       | 有界独立变量            | 只用范围，不用方差，尾界 $e^{-2t^2/\\sum(b\_i-a\_i)^2}$ |
| Chernoff        | 独立伯努利/有界，相对偏差     | 乘性界 $e^{-\\delta^2\\mu/3}$，稀有事件更紧           |
| Bernstein       | 有界且已知方差           | 利用方差，小方差时比 Hoeffding 紧                      |
| Azuma–Hoeffding | 鞅差有界              | 去掉独立性，适用于依赖序列                               |
| McDiarmid       | 函数对每个变量变化有界（有界差分） | 适用于一般函数 $f(X\_1,\\dots,X\_n)$               |
| 次高斯尾            | 次高斯变量             | 统一视角，尾比高斯更轻                                 |

表中列出常用不等式的适用条件和特点。结论：变量有界用 Hoeffding；知道方差时用 Bernstein；非和形式的函数用
McDiarmid。

## 在学习理论中的角色

对单个固定假设 $h$，经验风险 $\\hat R(h)$ 是 $n$ 个有界损失的平均，所以 $P(\\lvert\\hat
R(h)-R(h)\\rvert\\ge\\epsilon)\\le2e^{-2n\\epsilon^2}$。对有限假设类
$\\mathcal{H}$ 做联合界：

$$ P\\Bigl(\\sup\_{h\\in\\mathcal{H}}\\lvert\\hat
R(h)-R(h)\\rvert\\ge\\epsilon\\Bigr)\\le2\\lvert\\mathcal{H}\\rvert
e^{-2n\\epsilon^2} $$

其中 $\\lvert\\mathcal{H}\\rvert$ 是假设个数。因此泛化误差
$\\lesssim\\sqrt{\\frac{\\ln\\lvert\\mathcal{H}\\rvert+\\ln(1/\\delta)}{2n}}$，这是
PAC 学习的出发点。

## 应用

  - 泛化界、PAC 学习、VC 理论、Rademacher 复杂度
  - 多臂老虎机：UCB 算法的置信上界来自 Hoeffding
  - A/B 测试与蒙特卡洛积分的样本量设计
  - 随机算法分析：哈希、随机投影的误差概率（见 [随机投影](0242_线性代数_PCA_随机投影.md)）

## Reference

  - Hoeffding, W. (1963). Probability inequalities for sums of bounded
    random variables
  - Vershynin, *High-Dimensional Probability*, Chapter 2
  - [Hoeffding's inequality -
    Wikipedia](https://en.wikipedia.org/wiki/Hoeffding%27s_inequality)
