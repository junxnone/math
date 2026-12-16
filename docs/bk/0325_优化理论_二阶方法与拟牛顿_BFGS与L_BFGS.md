-----

| Title     | 优化理论 二阶方法与拟牛顿 BFGS与L-BFGS                           |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:44:24Z`                              |
| Updated @ | `2026-12-16T10:44:24Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/325) |

-----

# BFGS 与 L-BFGS

BFGS 是最流行的拟牛顿法：不计算真实 Hessian，而是用相邻两次迭代的梯度变化**逐步构造
Hessian（的逆）的近似**，保持牛顿法的超线性收敛，同时每步只需梯度。L-BFGS
进一步只保存最近的几对向量，用于大规模问题。牛顿法见 [牛顿法](0324_优化理论_二阶方法与拟牛顿_牛顿法.md)。

## 割线条件

设 $\\mathbf{s}*k=\\mathbf{x}*{k+1}-\\mathbf{x}\_k$
为位移，$\\mathbf{y}*k=\\nabla f(\\mathbf{x}*{k+1})-\\nabla
f(\\mathbf{x}*k)$ 为梯度差。Hessian 近似 $B*{k+1}$ 应满足**割线方程**（对二次函数，真实 Hessian
精确满足）：

$$ B\_{k+1}\\mathbf{s}\_k=\\mathbf{y}\_k $$

其中 $B\_{k+1}$ 对称正定。它推广了一元的割线法：用差商
$\\frac{f'(x\_{k+1})-f'(x\_k)}{x\_{k+1}-x\_k}$ 近似 $f''$。可行解不唯一，选择“离
$B\_k$ 最近”的一个（加权 Frobenius 范数下），不同选择得到 DFP、BFGS、SR1 等（见 [Frobenius
范数与谱范数](0243_线性代数_Matrix_范数与条件数_Frobenius范数与谱范数.md)）。

## BFGS 更新

直接更新逆 Hessian 近似 $H\_k\\approx B\_k^{-1}$：

$$
H\_{k+1}=\\Bigl(I-\\rho\_k\\mathbf{s}\_k\\mathbf{y}\_k^\\top\\Bigr)H\_k\\Bigl(I-\\rho\_k\\mathbf{y}\_k\\mathbf{s}\_k^\\top\\Bigr)+\\rho\_k\\mathbf{s}\_k\\mathbf{s}\_k^\\top,\\qquad\\rho\_k=\\frac{1}{\\mathbf{y}\_k^\\top\\mathbf{s}\_k}
$$

其中 $I$ 是单位矩阵。每次更新是一个**秩 2 修正**（见 [Woodbury
公式](0256_线性代数_Matrix_低秩加对角结构.md) 的低秩更新思想），代价
$O(n^2)$。搜索方向 $\\mathbf{p}\_k=-H\_k\\nabla
f(\\mathbf{x}\_k)$，再用线搜索选步长。**保持正定的条件**是曲率条件
$\\mathbf{s}\_k^\\top\\mathbf{y}\_k\>0$，Wolfe 条件保证它成立（见 [线搜索与 Armijo
条件](0314_优化理论_无约束优化_线搜索与Armijo条件.md)）。初始 $H\_0=\\gamma I$，常取
$\\gamma=\\frac{\\mathbf{s}^\\top\\mathbf{y}}{\\mathbf{y}^\\top\\mathbf{y}}$
缩放。

## 收敛性

  - 全局：凸问题 + Wolfe 线搜索 + 强凸，全局收敛；非凸问题的全局性质较弱（可能需要特殊处理）
  - 局部：超线性
    $\\lim\\frac{\\lVert\\mathbf{x}\_{k+1}-\\mathbf{x}^*\\rVert}{\\lVert\\mathbf{x}\_k-\\mathbf{x}^*\\rVert}=0$，介于梯度下降（线性）与牛顿（二次）之间（见
    [收敛速率](0316_优化理论_无约束优化_收敛速率.md)）
  - 自校正：错误的 $H\_k$ 会在几步内被修正，对线搜索精度不敏感

## L-BFGS

不显式存储 $n\\times n$ 的 $H\_k$，只保留最近 $m$ 对
$(\\mathbf{s}\_i,\\mathbf{y}\_i)$（$m=5\\sim20$），用**双循环递归**计算
$H\_k\\mathbf{g}$：

1.  反向循环
    $i=k-1,\\dots,k-m$：$\\alpha\_i=\\rho\_i\\mathbf{s}\_i^\\top\\mathbf{q}$，$\\mathbf{q}\\leftarrow\\mathbf{q}-\\alpha\_i\\mathbf{y}\_i$（初始
    $\\mathbf{q}=\\nabla f$）
2.  乘以初始矩阵 $\\mathbf{r}=H\_k^0\\mathbf{q}$
3.  正向循环
    $i=k-m,\\dots,k-1$：$\\beta=\\rho\_i\\mathbf{y}\_i^\\top\\mathbf{r}$，$\\mathbf{r}\\leftarrow\\mathbf{r}+\\mathbf{s}\_i(\\alpha\_i-\\beta)$

其中 $\\rho\_i=1/(\\mathbf{y}\_i^\\top\\mathbf{s}\_i)$，结果
$\\mathbf{r}=H\_k\\nabla f$ 即搜索方向的负方向。

| 方法     | 存储       | 每步计算     | 收敛     | 适用                     |
| ------ | -------- | -------- | ------ | ---------------------- |
| 牛顿法    | $O(n^2)$ | $O(n^3)$ | 二次     | 小规模                    |
| BFGS   | $O(n^2)$ | $O(n^2)$ | 超线性    | 中小规模（$n\\lesssim10^4$） |
| L-BFGS | $O(mn)$  | $O(mn)$  | 线性/超线性 | 大规模（百万维）               |
| 梯度下降   | $O(n)$   | $O(n)$   | 线性     | 任意，但病态时慢               |

表中依次为方法、存储、每步计算、收敛与适用。结论：L-BFGS 是中大规模光滑无约束优化的首选（逻辑回归、CRF、神经风格迁移等）。

## 其他拟牛顿公式

  - **DFP**：BFGS 的对偶（更新 $B$ 而非 $H$），数值上一般不如 BFGS
  - **SR1**：对称秩 1 更新，可以逼近不定 Hessian，适合信赖域（见
    [信赖域](0315_优化理论_无约束优化_信赖域.md)）
  - **Broyden 族**：BFGS 与 DFP 的凸组合

## 实践要点

  - 梯度要准确（用自动微分或检查有限差分，见
    [自动微分](0152_数值计算_数值微分与积分_自动微分.md)）；噪声（随机梯度）会破坏割线信息，小批量版本需要特殊处理（如
    oBFGS、变量批量）
  - 线搜索：强 Wolfe（$c\_1=10^{-4},c\_2=0.9$），初始步长 1
  - 停止准则：$\\lVert\\nabla f\\rVert\_\\infty\<\\epsilon$ 或相对下降小
  - 带边界约束用 L-BFGS-B（SciPy `L-BFGS-B`）

## 应用

  - 逻辑回归、条件随机场、最大熵模型的参数估计（见 [逻辑回归](0297_数理统计_回归分析_逻辑回归.md)、[最大似然估计
    MLE](0287_数理统计_点估计_最大似然估计.md)）
  - 科学计算：分子几何优化、数据同化
  - 深度学习中的小模型或全批量训练、风格迁移、物理信息神经网络（PINN）精调

## Reference

  - Nocedal (1980). Updating quasi-Newton matrices with limited storage
  - Nocedal & Wright, *Numerical Optimization*, Chapters 6–7
  - [BFGS -
    Wikipedia](https://en.wikipedia.org/wiki/Broyden%E2%80%93Fletcher%E2%80%93Goldfarb%E2%80%93Shanno_algorithm)
