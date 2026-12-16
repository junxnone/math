-----

| Title     | 优化理论 一阶方法与随机梯度 Momentum与Nesterov                    |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:43:52Z`                              |
| Updated @ | `2026-12-16T10:43:52Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/318) |

-----

# Momentum 与 Nesterov

动量（Momentum）让更新方向累积历史梯度，像一个带惯性的小球在损失曲面上滚动：在持续一致的方向上加速，在来回振荡的方向上互相抵消。Nesterov
加速梯度更进一步，用“向前看一步”的梯度，并在凸光滑问题上达到理论最优的收敛速率。基础见
[梯度下降](0317_优化理论_一阶方法与随机梯度_梯度下降.md)。

## 经典动量（Polyak 重球法）

$$ \\mathbf{v}\_{k+1}=\\beta,\\mathbf{v}\_k+\\nabla
f(\\mathbf{x}*k),\\qquad\\mathbf{x}*{k+1}=\\mathbf{x}*k-\\eta,\\mathbf{v}*{k+1}
$$

其中 $\\mathbf{v}$ 是速度（梯度的指数滑动累积），$\\beta\\in\[0,1)$ 是动量系数（常取
$0.9$），$\\eta$ 是学习率。展开：$\\mathbf{v}*k=\\sum*{i\\ge0}\\beta^i\\nabla
f(\\mathbf{x}\_{k-i})$，是过去梯度的加权和；稳定方向上有效步长放大约 $\\frac1{1-\\beta}$
倍（$\\beta=0.9$ 时约 10 倍），振荡方向上因为正负抵消而被抑制。

## Nesterov 加速梯度（NAG）

$$
\\mathbf{y}\_k=\\mathbf{x}*k+\\beta,(\\mathbf{x}*k-\\mathbf{x}*{k-1}),\\qquad\\mathbf{x}*{k+1}=\\mathbf{y}\_k-\\eta,\\nabla
f(\\mathbf{y}\_k) $$

其中 $\\mathbf{y}\_k$ 是“预测点”（沿动量方向先走一步）。区别：经典动量在当前点求梯度，NAG
在**预测点**求梯度，相当于对动量带来的位置变化做校正，对即将冲过头的情形能提前刹车。等价的深度学习写法：$\\mathbf{v}\\leftarrow\\beta\\mathbf{v}+\\nabla
f(\\mathbf{x}-\\eta\\beta\\mathbf{v})$。

## 理论加速

对 $L$-光滑的凸函数，取 $\\beta\_k=\\frac{k-1}{k+2}$（或 $\\theta$ 序列）：

$$
f(\\mathbf{x}\_k)-f^*\\le\\frac{2L\\lVert\\mathbf{x}\_0-\\mathbf{x}^*\\rVert^2}{(k+1)^2}=O\\Bigl(\\frac1{k^2}\\Bigr)
$$

其中 $f^\*$ 是最优值。普通梯度下降只有 $O(1/k)$。对 $\\mu$-强凸、$L$-光滑函数，取常数动量
$\\beta=\\frac{\\sqrt\\kappa-1}{\\sqrt\\kappa+1}$（$\\kappa=L/\\mu$）：

$$ \\lVert\\mathbf{x}\_k-\\mathbf{x}^\*\\rVert^2\\le
C\\Bigl(1-\\frac1{\\sqrt\\kappa}\\Bigr)^k $$

迭代数从 $O(\\kappa\\ln\\frac1\\epsilon)$ 降到
$O(\\sqrt\\kappa\\ln\\frac1\\epsilon)$。Nemirovski 下界表明这是一阶方法的最优速率（见
[强凸与光滑](0311_优化理论_凸集与凸函数_强凸与光滑.md)、[收敛速率](0316_优化理论_无约束优化_收敛速率.md)）。注意：经典重球法只对二次函数保证加速，一般凸函数上
Nesterov 才保证。

## 二次函数上的直观

对 $f=\\frac12\\mathbf{x}^\\top A\\mathbf{x}$，在 $A$
的特征向量方向上，动量迭代是二阶线性递推（质量–弹簧–阻尼系统）：

$$ x\_{k+1}=(1+\\beta-\\eta\\lambda)x\_k-\\beta x\_{k-1} $$

其中 $\\lambda$ 是该方向的特征值。特征根的模为 $\\sqrt\\beta$
当且仅当处于“临界/欠阻尼”区域，此时所有方向的收敛率都是
$\\sqrt\\beta$，与 $\\lambda$ 无关——因此对条件数不再敏感（见
[特征值与特征向量](0036_线性代数_特征值与特征向量.md)、[线性常微分方程组](0207_微积分_常微分方程_线性常微分方程组.md)）。

## 连续时间极限

动量 GD 是二阶
ODE（重球摩擦系统）$\\ddot{\\mathbf{x}}+\\gamma\\dot{\\mathbf{x}}+\\nabla
f(\\mathbf{x})=0$ 的离散化：粒子在势能 $f$ 中运动，受阻尼 $\\gamma$。Nesterov 对应阻尼随时间衰减
$\\frac3t\\dot{\\mathbf{x}}$ 的 ODE（Su–Boyd–Candès）。这与
[稳定性与相图](0208_微积分_常微分方程_稳定性与相图.md) 中阻尼振子的分析一致。

## 与随机梯度

SGD 加动量：$\\mathbf{v}$ 对小批量梯度做指数滑动平均，等效增大批量以减小噪声方差，同时加速平坦方向的行进。实践中：

| 设置          | 典型值                           | 说明               |
| ----------- | ----------------------------- | ---------------- |
| $\\beta$    | $0.9$（有时 $0.99$）              | 越大惯性越强，需配合更小的学习率 |
| $\\eta$     | 与 $\\frac{1}{1-\\beta}$ 成反比缩放 | 动量放大了有效学习率       |
| Nesterov 开关 | PyTorch `nesterov=True`       | 通常略优或相当          |

表中依次为设置、典型值与说明。结论：SGD + 动量（0.9）仍是训练卷积网络（ResNet 等）的强基线，泛化常优于 Adam（见 [Adam
与 AdamW](0320_优化理论_一阶方法与随机梯度_Adam与AdamW.md)）。

## 例子

$f(x,y)=x^2+100y^2$：纯 GD 需要小学习率避免 $y$ 方向发散，$x$ 方向进展极慢；加动量后 $y$
方向的正负梯度互相抵消，$x$ 方向的速度逐渐累积，可使用更大的步长，迭代数大幅减少。

## 局限

  - 增加一个超参数；动量太大会冲过极小点，引起振荡
  - 对非光滑、非凸问题，没有通用的加速保证（经验上依然有效）
  - 重启策略：函数值上升或梯度与动量方向冲突时重置动量（自适应重启）可恢复单调性

## Reference

  - Polyak (1964). Some methods of speeding up the convergence of
    iteration methods
  - Nesterov (1983). A method for solving the convex programming problem
    with convergence rate $O(1/k^2)$
  - Sutskever et al. (2013). On the importance of initialization and
    momentum in deep learning
  - [Gradient descent: Momentum -
    Wikipedia](https://en.wikipedia.org/wiki/Gradient_descent#Momentum_or_heavy_ball_method)
