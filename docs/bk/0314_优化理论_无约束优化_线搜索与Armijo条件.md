-----

| Title     | 优化理论 无约束优化 线搜索与Armijo条件                             |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:43:39Z`                              |
| Updated @ | `2026-12-17T01:26:33Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/314) |

-----

# 线搜索与 Armijo 条件

线搜索（line search）是迭代优化算法中确定“沿搜索方向走多远”的步骤。给定当前点与下降方向，选取一个步长
$\\alpha$，既要让函数值有足够的下降，又不能走得太保守。无约束优化概述见
[无约束优化](0078_优化理论_无约束优化.md)。

## 设定

迭代 $\\mathbf{x}\_{k+1}=\\mathbf{x}\_k+\\alpha\_k\\mathbf{p}\_k$，其中
$\\mathbf{p}\_k$ 是下降方向（满足 $\\nabla
f(\\mathbf{x}\_k)^\\top\\mathbf{p}\_k\<0$，如 $-\\nabla f$
或牛顿方向），$\\alpha\_k\>0$ 是步长。定义一元函数
$\\varphi(\\alpha)=f(\\mathbf{x}\_k+\\alpha\\mathbf{p}*k)$，线搜索就是求解（近似）$\\min*{\\alpha\>0}\\varphi(\\alpha)$，其导数
$\\varphi'(0)=\\nabla f(\\mathbf{x}\_k)^\\top\\mathbf{p}\_k\<0$。

精确线搜索太昂贵，实际只需要满足一些**充分条件**。

## Armijo（充分下降）条件

$$ f(\\mathbf{x}\_k+\\alpha\\mathbf{p}\_k)\\le
f(\\mathbf{x}\_k)+c\_1,\\alpha,\\nabla
f(\\mathbf{x}\_k)^\\top\\mathbf{p}\_k,\\qquad c\_1\\in(0,1) $$

其中 $c\_1$ 通常取很小的值，如 $10^{-4}$。右边是过 $\\varphi(0)$、斜率为 $c\_1\\varphi'(0)$
的直线：要求函数值下降不少于线性预测下降的 $c\_1$ 倍。仅靠 Armijo
条件，太小的步长总是满足，会导致停滞，所以要配合“步长不能太小”的机制。

## 回溯线搜索

最常用的做法：从较大的初始步长（如 $\\alpha=1$）出发，反复缩小直到满足 Armijo：

1.  取 $\\alpha\\leftarrow\\alpha\_0$，缩减因子 $\\rho\\in(0,1)$（如 $0.5$）
2.  当
    $f(\\mathbf{x}+\\alpha\\mathbf{p})\>f(\\mathbf{x})+c\_1\\alpha\\nabla
    f^\\top\\mathbf{p}$ 时，令 $\\alpha\\leftarrow\\rho\\alpha$
3.  返回 $\\alpha$

由于 $\\varphi'(0)\<0$，只要 $\\alpha$ 足够小，Armijo
必然成立，所以回溯在有限步内终止。简单、鲁棒，是梯度下降与牛顿法的标配。

## Wolfe 条件

在 Armijo 之外增加**曲率条件**，排除过短的步长：

$$ \\nabla
f(\\mathbf{x}\_k+\\alpha\\mathbf{p}\_k)^\\top\\mathbf{p}\_k\\ge
c\_2,\\nabla
f(\\mathbf{x}\_k)^\\top\\mathbf{p}\_k,\\qquad0\<c\_1\<c\_2\<1 $$

其中 $c\_2$ 常取 $0.9$（拟牛顿法）或
$0.1$（共轭梯度）。含义：新点的方向导数已经显著变平缓（负得没有那么厉害），说明继续沿这个方向走收益不大。**强
Wolfe 条件**要求 $\\lvert\\nabla
f(\\mathbf{x}\_k+\\alpha\\mathbf{p}\_k)^\\top\\mathbf{p}\_k\\rvert\\le
c\_2\\lvert\\nabla f(\\mathbf{x}\_k)^\\top\\mathbf{p}\_k\\rvert$，使步长接近
$\\varphi$ 的驻点。

| 条件           | 作用        | 保证                    |
| ------------ | --------- | --------------------- |
| Armijo（充分下降） | 防止步长过大    | 函数值充分下降               |
| 曲率条件         | 防止步长过小    | 步长不会退化到 0             |
| 强 Wolfe      | 步长接近一维极小点 | 共轭梯度法的收敛性             |
| Goldstein    | 以下界替代曲率条件 | 不需要梯度信息，但拟牛顿法中可能排除极小点 |

表中依次为条件、作用与保证。在 Wolfe 条件下，BFGS 的曲率条件 $\\mathbf{s}^\\top\\mathbf{y}\>0$
自动满足，保证拟牛顿矩阵保持正定（见 [BFGS 与
L-BFGS](0325_优化理论_二阶方法与拟牛顿_BFGS与L_BFGS.md)）。

## 收敛性（Zoutendijk 定理）

若 $f$ 下有界且梯度 Lipschitz，步长满足 Wolfe 条件，$\\theta\_k$ 是 $\\mathbf{p}\_k$ 与
$-\\nabla f(\\mathbf{x}\_k)$ 的夹角：

$$ \\sum\_{k\\ge0}\\cos^2\\theta\_k,\\lVert\\nabla
f(\\mathbf{x}\_k)\\rVert^2\<\\infty $$

其中 $\\cos\\theta\_k=\\frac{-\\nabla f^\\top\\mathbf{p}}{\\lVert\\nabla
f\\rVert\\lVert\\mathbf{p}\\rVert}$。因此只要搜索方向与负梯度的夹角远离
$90^\\circ$（$\\cos\\theta\_k\\ge\\delta\>0$），就有 $\\lVert\\nabla
f(\\mathbf{x}\_k)\\rVert\\to0$：全局收敛到驻点（见 [Lipschitz
连续](0191_微积分_极限与连续_Lipschitz连续.md)、[强凸与光滑](0311_优化理论_凸集与凸函数_强凸与光滑.md)）。

## 例子

二次函数 $f(x)=\\frac12ax^2$，$x\_k=1$，方向
$p=-ax\_k=-a$，$\\varphi(\\alpha)=\\frac12a(1-a\\alpha)^2$。精确步长
$\\alpha=1/a$（一步到极小点）。若取 $\\alpha\_0=3/a$，则
$\\varphi(\\alpha\_0)=2a\>\\varphi(0)=\\frac a2$，违反 Armijo；回溯一次
$\\alpha=1.5/a$ 得 $\\varphi=\\frac a8$，满足条件，函数值下降。

## 实际使用

  - 深度学习中很少做线搜索（随机梯度噪声，评估代价高），用学习率调度（见
    [学习率调度](0321_优化理论_一阶方法与随机梯度_学习率调度.md)）；确定性问题（逻辑回归、物理仿真、拟牛顿）几乎总会使用
  - 初始步长：牛顿/拟牛顿取 $\\alpha\_0=1$；梯度法可用上一步步长的外推
  - 与信赖域方法是互补的全局化策略（见 [信赖域](0315_优化理论_无约束优化_信赖域.md)）
  - 多项式插值（二次/三次）可更高效地选择下一个试探步长

## Reference

  - Nocedal & Wright, *Numerical Optimization*, Chapter 3
  - Armijo, L. (1966). Minimization of functions having Lipschitz
    continuous first partial derivatives
  - [Backtracking line search -
    Wikipedia](https://en.wikipedia.org/wiki/Backtracking_line_search)
  - [Wolfe conditions -
    Wikipedia](https://en.wikipedia.org/wiki/Wolfe_conditions)
