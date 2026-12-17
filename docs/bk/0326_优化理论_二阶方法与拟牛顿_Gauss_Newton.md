-----

| Title     | 优化理论 二阶方法与拟牛顿 Gauss-Newton                          |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:44:27Z`                              |
| Updated @ | `2026-12-17T01:41:57Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/326) |

-----

# Gauss-Newton

高斯–牛顿法专门求解**非线性最小二乘**问题：先把残差线性化，再解一个线性最小二乘，避免计算二阶导数。它利用了目标函数的特殊结构，常比通用牛顿法更高效。牛顿法见
[牛顿法](0324_优化理论_二阶方法与拟牛顿_牛顿法.md)，最小二乘见 [最小二乘](0006_数理统计_回归分析_最小二乘进阶.md)。

## 问题

$$ \\min\_{\\boldsymbol\\theta}\\
f(\\boldsymbol\\theta)=\\frac12\\sum\_{i=1}^m
r\_i(\\boldsymbol\\theta)^2=\\frac12\\lVert\\mathbf{r}(\\boldsymbol\\theta)\\rVert^2
$$

其中 $\\mathbf{r}:\\mathbb{R}^n\\to\\mathbb{R}^m$ 是残差向量，如
$r\_i=y\_i-\\phi(\\mathbf{x}\_i;\\boldsymbol\\theta)$（观测与模型之差）。记雅可比
$J=\\frac{\\partial\\mathbf{r}}{\\partial\\boldsymbol\\theta}\\in\\mathbb{R}^{m\\times
n}$（见 [雅可比矩阵](0044_线性代数_Matrix_雅可比矩阵.md)）。梯度与 Hessian：

$$ \\nabla f=J^\\top\\mathbf{r},\\qquad\\nabla^2f=J^\\top
J+\\sum\_{i=1}^mr\_i,\\nabla^2r\_i $$

其中第二项含残差的二阶导，需要二阶信息且当残差较大时重要。

## Gauss–Newton 步

**忽略 Hessian 中的二阶项**，用 $J^\\top J$ 近似：

$$ J^\\top J,\\Delta\\boldsymbol\\theta=-J^\\top\\mathbf{r}\\
\\Longrightarrow\\ \\Delta\\boldsymbol\\theta=-(J^\\top
J)^{-1}J^\\top\\mathbf{r},\\qquad\\boldsymbol\\theta\\leftarrow\\boldsymbol\\theta+\\Delta\\boldsymbol\\theta
$$

其中右边是法方程。等价于：把残差线性化
$\\mathbf{r}(\\boldsymbol\\theta+\\Delta)\\approx\\mathbf{r}+J\\Delta$，求解线性最小二乘
$\\min\_\\Delta\\lVert\\mathbf{r}+J\\Delta\\rVert^2$（见
[伪逆](0043_线性代数_Matrix_伪逆.md)、[投影](0042_线性代数_投影.md)）。每步用 QR 或
SVD 求解，比解法方程数值更稳（见 [QR 分解](0130_线性代数_Matrix_矩阵分解_QR分解.md)）。

## 为什么好用

  - $J^\\top J$ 总是半正定，所以 GN 方向（$J$ 列满秩时）总是下降方向：$\\nabla
    f^\\top\\Delta=-\\lVert J\\Delta\\rVert^2\<0$
  - 不需要二阶导，只需一阶雅可比（可自动微分）
  - **零残差或小残差问题**（模型能很好拟合数据）：被忽略的项 $\\sum r\_i\\nabla^2r\_i\\approx0$，GN
    近似接近真实牛顿，几乎二次收敛；大残差或强非线性时退化为线性收敛，甚至发散

## 对比

| 方法                  | Hessian 近似             | 特点                                                                             |
| ------------------- | ---------------------- | ------------------------------------------------------------------------------ |
| 牛顿                  | 精确 $\\nabla^2f$        | 二次收敛，需二阶导，可能不正定                                                                |
| Gauss–Newton        | $J^\\top J$            | 仅一阶导，半正定；小残差时近似牛顿                                                              |
| Levenberg–Marquardt | $J^\\top J+\\lambda I$ | 加阻尼，保证全局收敛（见 [Levenberg-Marquardt](0327_优化理论_二阶方法与拟牛顿_Levenberg_Marquardt.md)） |
| 梯度下降                | $\\frac1\\eta I$       | 最简单，病态时慢                                                                       |

表中依次为方法、Hessian 近似与特点。结论：LM 是 GN 的鲁棒版本，在 $J^\\top J$ 奇异或初值较差时尤为重要。

## 例子：指数拟合

拟合 $y=ae^{bx}$，参数 $\\boldsymbol\\theta=(a,b)$，残差
$r\_i=y\_i-ae^{bx\_i}$，雅可比行 $\\bigl(-e^{bx\_i},\\
-ax\_ie^{bx\_i}\\bigr)$。从初值出发迭代：每步构造 $J,\\mathbf{r}$，解 $2\\times2$
的法方程更新 $a,b$，通常 5–10 步收敛，且不需要计算 $\\nabla^2r\_i$。

## 与其他概念的联系

  - **广义 Gauss–Newton（GGN）矩阵**：对
    $f=\\sum\\ell(\\phi\_i(\\theta))$（$\\ell$
    凸，如交叉熵），$G=J\_\\phi^\\top\\nabla^2\\ell,J\_\\phi$
    总是半正定，是神经网络二阶方法（K-FAC、Hessian-free）的曲率矩阵；对指数族模型它等于 Fisher
    信息矩阵（见 [Fisher 信息与 Cramer-Rao
    界](0290_数理统计_点估计_Fisher信息与Cramer_Rao界.md)）
  - **IRLS 与广义线性模型**：Fisher scoring 本质是 GN（见
    [广义线性模型](0298_数理统计_回归分析_广义线性模型.md)）
  - **统计推断**：$(J^\\top J)^{-1}\\sigma^2$ 近似参数估计的协方差（非线性回归的置信区间）

## 实践

  - 良好的初值至关重要；先用线性化/变换得到初值
  - 步长控制：线搜索（阻尼
    GN，$\\boldsymbol\\theta\\leftarrow\\boldsymbol\\theta+\\alpha\\Delta$，见
    [线搜索与 Armijo 条件](0314_优化理论_无约束优化_线搜索与Armijo条件.md)）或信赖域
  - $J^\\top J$ 病态时用 SVD/伪逆与正则；参数尺度差异大时先缩放
  - 稀疏雅可比（BA、SLAM）用稀疏 Cholesky/Schur 补加速（见
    [稀疏矩阵](0254_线性代数_Matrix_稀疏矩阵.md)）

## 应用

  - 非线性曲线拟合、系统辨识、参数估计
  - 计算机视觉：光束法平差（BA）、PnP 精化、ICP 点云配准、SLAM 后端优化
  - 机器人标定、GPS/定位解算（伪距方程）
  - 深度学习：最小二乘类目标（如 PINN、神经渲染）的二阶优化

## Reference

  - Nocedal & Wright, *Numerical Optimization*, Section 10.3
  - Björck, *Numerical Methods for Least Squares Problems*
  - [Gauss–Newton algorithm -
    Wikipedia](https://en.wikipedia.org/wiki/Gauss%E2%80%93Newton_algorithm)
