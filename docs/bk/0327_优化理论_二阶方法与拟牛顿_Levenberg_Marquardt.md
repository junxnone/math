-----

| Title     | 优化理论 二阶方法与拟牛顿 Levenberg-Marquardt                   |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:44:30Z`                              |
| Updated @ | `2026-12-16T10:44:30Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/327) |

-----

# Levenberg-Marquardt

Levenberg–Marquardt（LM）算法是非线性最小二乘的标准求解器：在 Gauss–Newton 的法方程里加一个**阻尼项**
$\\lambda I$，在“高斯–牛顿”与“梯度下降”之间自适应切换，兼顾二次收敛的速度与梯度法的稳健。Gauss–Newton 见
[Gauss-Newton](0326_优化理论_二阶方法与拟牛顿_Gauss-Newton.md)。

## 更新公式

对
$f(\\boldsymbol\\theta)=\\frac12\\lVert\\mathbf{r}(\\boldsymbol\\theta)\\rVert^2$，雅可比
$J$：

$$ \\bigl(J^\\top J+\\lambda
I\\bigr),\\Delta\\boldsymbol\\theta=-J^\\top\\mathbf{r} $$

其中 $\\lambda\\ge0$ 是阻尼参数，$I$ 是单位矩阵。Marquardt
的改进把单位矩阵换成对角：$\\bigl(J^\\top
J+\\lambda,\\mathrm{diag}(J^\\top
J)\\bigr)\\Delta\\boldsymbol\\theta=-J^\\top\\mathbf{r}$，使阻尼对参数尺度不敏感。

  - $\\lambda\\to0$：退化为 Gauss–Newton，二次（或快速）收敛
  - $\\lambda\\to\\infty$：$\\Delta\\boldsymbol\\theta\\approx-\\frac1\\lambda
    J^\\top\\mathbf{r}$，是步长为 $1/\\lambda$ 的梯度下降，保守但总是下降
  - $J^\\top J+\\lambda I$ 对 $\\lambda\>0$ **总是正定**，即使 $J$ 秩亏也可解（见
    [对称正定与二次型](0041_线性代数_Matrix_对称正定与二次型.md)）

## 为什么有效

两种解释：

1.  **信赖域视角**：LM 步是信赖域子问题
    $\\min\\frac12\\lVert\\mathbf{r}+J\\mathbf{p}\\rVert^2$ s.t.
    $\\lVert\\mathbf{p}\\rVert\\le\\Delta$ 的解，$\\lambda$ 是球约束的拉格朗日乘子，与半径
    $\\Delta$ 一一对应（$\\lambda$ 越大 $\\Delta$ 越小，见
    [信赖域](0315_优化理论_无约束优化_信赖域.md)）
2.  **正则化视角**：等价于解
    $\\min\_\\Delta\\lVert\\mathbf{r}+J\\Delta\\rVert^2+\\lambda\\lVert\\Delta\\rVert^2$，即**岭回归**形式，抑制
    $J^\\top J$ 小特征值方向上的大步（见 [岭回归与
    Lasso](0296_数理统计_回归分析_岭回归与Lasso.md)）。用
    SVD：$\\Delta=-\\sum\_i\\frac{\\sigma\_i}{\\sigma\_i^2+\\lambda}(\\mathbf{u}\_i^\\top\\mathbf{r})\\mathbf{v}\_i$，小奇异值方向被抑制

## 阻尼参数的更新

用增益比 $\\rho$ 衡量线性模型的预测质量：

$$
\\rho=\\frac{f(\\boldsymbol\\theta)-f(\\boldsymbol\\theta+\\Delta)}{\\tfrac12\\Delta^\\top\\bigl(\\lambda\\Delta-J^\\top\\mathbf{r}\\bigr)}
$$

其中分子是实际下降，分母是模型预测的下降（简化形式）。

| $\\rho$              | 含义            | 动作                                                                                                                        |
| -------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| $\>0$（如 $\>10^{-3}$） | 步成功           | 接受 $\\boldsymbol\\theta\\leftarrow\\boldsymbol\\theta+\\Delta$，减小阻尼 $\\lambda\\leftarrow\\lambda/\\nu$（如 $\\nu=3\\sim10$） |
| $\\le0$              | 函数值上升，线性模型不可靠 | 拒绝该步，增大阻尼 $\\lambda\\leftarrow\\nu\\lambda$ 重新求解                                                                          |

表中依次为增益比的范围、含义与动作。结论：远离解时 $\\lambda$ 大，像梯度下降般稳健；接近解时 $\\lambda$
小，像高斯–牛顿般快速。初始 $\\lambda\_0=\\tau\\max\_i(J^\\top
J)\_{ii}$，$\\tau\\sim10^{-3}$。

## 例子

最小化 Rosenbrock 型残差 $r\_1=10(y-x^2)$，$r\_2=1-x$ 从 $(-1.2,1)$：GN 从该初值可能因
$J$ 病态而走偏；LM 初期以大 $\\lambda$ 沿负梯度前进，进入谷底后 $\\lambda$ 迅速减小，约 20 步达到
$(1,1)$。在曲线拟合中它通常比纯梯度下降快几个数量级，比纯 GN 稳健得多。

## 局限与改进

  - 对大规模稀疏问题：解 $(J^\\top J+\\lambda I)$ 需稀疏 Cholesky 或
    PCG（共轭梯度，Hessian-free），见
    [稀疏矩阵](0254_线性代数_Matrix_稀疏矩阵.md)
  - 对非最小二乘形式的目标不适用（可用信赖域牛顿）
  - 对异常值敏感：配合鲁棒核函数（Huber、Cauchy），即加权最小二乘迭代（见 [鲁棒核函数 Huber
    Cauchy](0328_优化理论_二阶方法与拟牛顿_鲁棒核函数.md)）
  - 阻尼更新策略有多种（Nielsen、Moré 的信赖域形式），库实现各异

## 实现

  - SciPy：`least_squares(method='lm')`（MINPACK）；`trf`、`dogbox` 支持边界
  - Ceres Solver、g2o、GTSAM：视觉 SLAM 与 BA 中的主要后端，利用 Schur 补加速
  - 小问题直接用法方程 $J^\\top J$；病态时用增广系统 $\\begin{pmatrix}J\\\\sqrt\\lambda
    I\\end{pmatrix}\\Delta=-\\begin{pmatrix}\\mathbf{r}\\0\\end{pmatrix}$
    的 QR（避免平方条件数，见 [范数与条件数](0045_线性代数_Matrix_范数与条件数.md)）

## 应用

  - 非线性回归与曲线拟合、传感器标定、系统辨识
  - 计算机视觉：相机标定（Zhang 方法的非线性精化）、光束法平差、PnP
  - 神经网络小规模训练（历史上 LM 用于小型 MLP，二阶训练）
  - 反演问题与数据同化中的正则化非线性反演

## Reference

  - Levenberg (1944); Marquardt (1963). An algorithm for least-squares
    estimation of nonlinear parameters
  - Moré, J. (1978). The Levenberg–Marquardt algorithm: Implementation
    and theory
  - [Levenberg–Marquardt algorithm -
    Wikipedia](https://en.wikipedia.org/wiki/Levenberg%E2%80%93Marquardt_algorithm)
