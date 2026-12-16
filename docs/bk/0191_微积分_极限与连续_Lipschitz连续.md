-----

| Title     | 微积分 极限与连续 Lipschitz连续                               |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T09:55:03Z`                              |
| Updated @ | `2026-12-16T09:55:03Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/191) |

-----

# Lipschitz 连续

Lipschitz
连续是比普通连续更强的“变化速度有上界”条件：输出的变化不超过输入变化的固定倍数。它是常微分方程解唯一性、优化算法收敛性分析以及神经网络稳定性的核心条件。连续性的基础见
[极限与连续](0049_微积分_极限与连续.md)。

## 定义

函数 $f:X\\to Y$ 是 $L$-Lipschitz 连续，当存在常数 $L\\ge0$，使得对所有 $x,y\\in X$：

$$ \\lVert f(x)-f(y)\\rVert\\le L,\\lVert x-y\\rVert $$

其中 $L$ 为 Lipschitz 常数，$\\lVert\\cdot\\rVert$ 为相应空间的范数（见
[范数](0011_线性代数_norm.md)）。几何意义：任意两点连线的斜率绝对值不超过
$L$，函数的图像始终落在一个“锥”之内。

## 与导数的关系

对一元可导函数：

$$ f\\ \\text{是 }L\\text{-Lipschitz}\\iff\\lvert f'(x)\\rvert\\le L\\ \\
\\forall x $$

其中 $f'$ 是导数。证明：由拉格朗日中值定理 $f(x)-f(y)=f'(\\xi)(x-y)$（见
[中值定理与泰勒公式](0051_微积分_中值定理与泰勒公式.md)）。多元情形，$L$
是雅可比矩阵范数的上界（见 [雅可比矩阵](0044_线性代数_Matrix_雅可比矩阵.md)）。

## 例子

| 函数                       | Lipschitz？ | 常数                         |
| ------------------------ | ---------- | -------------------------- |
| $\\sin x$                | 是          | $1$                        |
| $\\lvert x\\rvert$       | 是          | $1$（在 0 点不可导）              |
| $\\mathrm{ReLU}(x)$      | 是          | $1$                        |
| $x^2$ 在 $\\mathbb{R}$ 上  | 否          | 导数无界；在 $\[-M,M\]$ 上 $L=2M$ |
| $\\sqrt x$ 在 $\[0,1\]$ 上 | 否          | $x=0$ 附近导数趋于 $\\infty$     |

表中列出函数、是否 Lipschitz 与常数。结论：Lipschitz 连续一定一致连续，但可以不可导；反之，连续函数不一定
Lipschitz。

线性映射 $x\\mapsto Ax$ 的 Lipschitz 常数是矩阵的谱范数 $\\sigma\_{\\max}(A)$（见
[范数与条件数](0045_线性代数_Matrix_范数与条件数.md)）。

## 重要性质

  - 复合：$L\_1$-Lipschitz 与 $L\_2$-Lipschitz 的复合是 $L\_1L\_2$-Lipschitz，所以
    $n$ 层网络的常数不超过各层常数之积
  - 梯度 Lipschitz（$L$-光滑）：$\\lVert\\nabla f(x)-\\nabla f(y)\\rVert\\le
    L\\lVert x-y\\rVert$，保证梯度下降步长取 $1/L$ 时函数值单调下降（见
    [一阶方法与随机梯度](0081_优化理论_一阶方法与随机梯度.md)）

## 应用

  - **ODE**：Picard–Lindelöf 定理，$f(t,y)$ 关于 $y$ 为 Lipschitz 则初值问题解存在唯一（见
    [常微分方程](0057_微积分_常微分方程.md)）
  - **WGAN**：判别器被约束为 1-Lipschitz，以便使用 Wasserstein 距离的对偶形式
  - **鲁棒性**：Lipschitz 常数小意味着输入扰动对输出影响小；谱归一化用来控制它

## Reference

  - Nesterov, *Introductory Lectures on Convex Optimization*, Chapter 2
  - [Lipschitz continuity -
    Wikipedia](https://en.wikipedia.org/wiki/Lipschitz_continuity)
