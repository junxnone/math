-----

| Title     | Math 不等式AM-GM柯西                                     |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T09:48:31Z`                              |
| Updated @ | `2026-12-16T09:48:31Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/184) |

-----

# 不等式 AM-GM 柯西

不等式给出量与量之间的上下界，是分析、优化与概率中估计误差、证明收敛的常用工具。本文介绍最基本的三个：算术–几何平均（AM-GM）、柯西–施瓦茨、三角不等式。

## AM-GM 不等式

对非负实数 $x\_1,\\dots,x\_n$：

$$ \\frac{x\_1+x\_2+\\cdots+x\_n}{n}\\ \\ge\\
\\sqrt\[n\]{x\_1x\_2\\cdots x\_n} $$

其中左边是算术平均，右边是几何平均，等号当且仅当 $x\_1=\\cdots=x\_n$。二元情形
$\\frac{a+b}{2}\\ge\\sqrt{ab}$ 来自 $(\\sqrt a-\\sqrt
b)^2\\ge0$。应用：周长固定的矩形，正方形面积最大；$x\>0$ 时
$x+\\frac1x\\ge2$。

一般形式（加权）由对数的凹性（詹森不等式）得到：

$$ \\sum\_i\\lambda\_ix\_i\\ \\ge\\
\\prod\_ix\_i^{\\lambda\_i},\\qquad\\lambda\_i\\ge0,\\
\\sum\_i\\lambda\_i=1 $$

其中 $\\lambda\_i$ 是权重。

## 柯西–施瓦茨不等式

对向量 $\\mathbf{u},\\mathbf{v}\\in\\mathbb{R}^n$：

$$
\\Bigl(\\sum\_{i=1}^nu\_iv\_i\\Bigr)^2\\le\\Bigl(\\sum\_{i=1}^nu\_i^2\\Bigr)\\Bigl(\\sum\_{i=1}^nv\_i^2\\Bigr),\\qquad\\text{即}\\
\\lvert\\langle\\mathbf{u},\\mathbf{v}\\rangle\\rvert\\le\\lVert\\mathbf{u}\\rVert,\\lVert\\mathbf{v}\\rVert
$$

其中 $\\langle\\mathbf{u},\\mathbf{v}\\rangle=\\sum\_iu\_iv\_i$
是内积，$\\lVert\\cdot\\rVert$ 是欧氏范数。等号当且仅当
$\\mathbf{u},\\mathbf{v}$ 线性相关。证明思路：对任意实数
$t$，$\\lVert\\mathbf{u}-t\\mathbf{v}\\rVert^2\\ge0$ 是关于 $t$
的二次式，判别式不大于 0 即得（见 [范数](0011_线性代数_norm.md)）。

积分与期望形式：$\\bigl(\\int fg\\bigr)^2\\le\\int f^2\\int
g^2$，$\\bigl(\\mathbb{E}\[XY\]\\bigr)^2\\le\\mathbb{E}\[X^2\],\\mathbb{E}\[Y^2\]$。由此可得相关系数
$\\lvert\\rho\\rvert\\le1$（见 [多维随机变量与协方差](0065_概率论_多维随机变量与协方差.md)）。

## 三角不等式

$$ \\lvert a+b\\rvert\\le\\lvert a\\rvert+\\lvert
b\\rvert,\\qquad\\lVert\\mathbf{u}+\\mathbf{v}\\rVert\\le\\lVert\\mathbf{u}\\rVert+\\lVert\\mathbf{v}\\rVert
$$

其中 $a,b$ 为实数（或复数），$\\mathbf{u},\\mathbf{v}$ 为向量。含义：两边之和不小于第三边。变形
$\\bigl\\lvert\\lvert a\\rvert-\\lvert b\\rvert\\bigr\\rvert\\le\\lvert
a-b\\rvert$ 常用于估计误差。向量版本可由柯西–施瓦茨推出。

## 常用技巧

  - 平方非负：$(a-b)^2\\ge0$ 是许多不等式的起点
  - 凸函数的詹森不等式 $f(\\mathbb{E}X)\\le\\mathbb{E}f(X)$（$f$ 凸）（见
    [凸集与凸函数](0077_优化理论_凸集与凸函数.md)）
  - 放缩：用更简单的量替换，再取极限（$\\varepsilon$–$\\delta$ 论证）
  - 取等条件：每个不等式都要检查等号能否取到，用于求最值

## 应用

  - 求最值：$ab\\le\\frac{a^2+b^2}2$；固定乘积的最小和
  - 证明收敛与稳定性、估计算法误差界（见 [概率不等式](0137_概率论_期望方差与矩_概率不等式.md)）
  - 余弦相似度取值在 $\[-1,1\]$ 由柯西–施瓦茨保证

## Reference

  - Steele, *The Cauchy–Schwarz Master Class*
  - [Inequality of arithmetic and geometric means -
    Wikipedia](https://en.wikipedia.org/wiki/Inequality_of_arithmetic_and_geometric_means)
  - [Cauchy–Schwarz inequality -
    Wikipedia](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality)
