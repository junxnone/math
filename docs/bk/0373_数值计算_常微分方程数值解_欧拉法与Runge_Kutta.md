-----

| Title     | 数值计算 常微分方程数值解 欧拉法与Runge-Kutta                       |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:04:11Z`                              |
| Updated @ | `2026-12-16T11:04:11Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/373) |

-----

# 欧拉法与 Runge-Kutta

常微分方程的初值问题 $y'=f(t,y)$ 大多没有解析解，需要数值积分：从 $y(t\_0)=y\_0$ 出发，一步步地推进到
$t\_1,t\_2,\\dots$。欧拉法最简单，Runge–Kutta 系列方法通过在步内多次估计斜率，用更高的精度推进。ODE
数值解总览见 [常微分方程数值解](0112_数值计算_常微分方程数值解.md)。

## 问题

$$ \\frac{dy}{dt}=f(t,y),\\quad y(t\_0)=y\_0,\\qquad t\_n=t\_0+nh $$

其中 $h$ 是步长，$y\_n\\approx y(t\_n)$。关键：每步用 $f$ 在若干点的值构造增量（见
[常微分方程](0057_微积分_常微分方程.md)）。

## 显式欧拉法

$$ y\_{n+1}=y\_n+h,f(t\_n,y\_n) $$

来源于 $y(t+h)=y+hy'+\\frac{h^2}2y''+\\cdots$ 取到一阶项（见
[中值定理与泰勒公式](0051_微积分_中值定理与泰勒公式.md)）。**局部截断误差**
$O(h^2)$（单步），**全局误差** $O(h)$（一阶方法）：步长减半，误差约减半。例：$y'=y$，$y(0)=1$（真解
$e^t$），$h=0.1$ 走 10 步到 $t=1$：$y\_{10}=(1.1)^{10}=2.594$，而 $e=2.718$（误差
$4.6%$）。

隐式（后向）欧拉：$y\_{n+1}=y\_n+hf(t\_{n+1},y\_{n+1})$，每步要解（非线性）方程，但**稳定性好**（见
[刚性方程](0374_数值计算_常微分方程数值解_刚性方程.md)）。改进欧拉（Heun）与中点法是二阶方法。

## Runge–Kutta 方法

$s$ 级显式 RK：

$$ y\_{n+1}=y\_n+h\\sum\_{i=1}^sb\_ik\_i,\\qquad
k\_i=f\\Bigl(t\_n+c\_ih,\\ y\_n+h\\sum\_{j\<i}a\_{ij}k\_j\\Bigr) $$

其中 $k\_i$ 是步内第 $i$ 个斜率估计，系数 $(a\_{ij},b\_i,c\_i)$ 由阶条件（使泰勒展开匹配到
$h^p$）决定，通常用 **Butcher 表**表示。把区间内多个斜率加权平均，比只用起点斜率更准。

**经典四阶 RK4**：

$$ \\begin{aligned} k\_1&=f(t\_n,y\_n),\&k\_2&=f\\bigl(t\_n+\\tfrac
h2,\\ y\_n+\\tfrac h2k\_1\\bigr)\\ k\_3&=f\\bigl(t\_n+\\tfrac h2,\\
y\_n+\\tfrac h2k\_2\\bigr),\&k\_4&=f\\bigl(t\_n+h,\\ y\_n+hk\_3\\bigr)\\
y\_{n+1}&=y\_n+\\tfrac h6\\bigl(k\_1+2k\_2+2k\_3+k\_4\\bigr)
\\end{aligned} $$

其中 $k\_1$ 是起点斜率，$k\_2,k\_3$ 是中点斜率（两次估计），$k\_4$ 是终点斜率；权重
$\\frac16,\\frac26,\\frac26,\\frac16$ 类似 Simpson 公式（见
[数值微分与积分](0111_数值计算_数值微分与积分.md)）。局部误差 $O(h^5)$，全局
$O(h^4)$：步长减半，误差减为 $\\frac1{16}$。同一例 $y'=y$，$h=0.1$ 的 RK4：每步乘因子
$1+h+\\frac{h^2}2+\\frac{h^3}6+\\frac{h^4}{24}=1.1051708$，10 步得
$2.718279$，与 $e=2.718282$ 仅差 $3\\times10^{-6}$。

## 精度与代价

| 方法                  | 阶         | 每步 $f$ 求值    | 全局误差           |
| ------------------- | --------- | ------------ | -------------- |
| 欧拉                  | 1         | 1            | $O(h)$         |
| 中点 / Heun           | 2         | 2            | $O(h^2)$       |
| RK4                 | 4         | 4            | $O(h^4)$       |
| Dormand–Prince RK45 | 5（嵌入 4 阶） | 6（FSAL 实际 6） | $O(h^5)$，带误差估计 |

表中依次为方法、阶、每步求值次数与全局误差。结论：RK4 的“精度/代价”比很好；$s\>4$ 阶的显式 RK 需要 $s+1$
级甚至更多（Butcher 障碍）。

## 自适应步长

嵌入式 RK 对同一步同时算出 $p$ 阶与 $p-1$ 阶两个结果 $y\_{n+1},\\hat y\_{n+1}$，其差估计局部误差
$\\mathrm{err}=\\lvert y\_{n+1}-\\hat y\_{n+1}\\rvert$。步长控制：

$$ h\_{\\mathrm{new}}=h\\cdot\\min\\Bigl(\\eta\_{\\max},\\
\\max\\bigl(\\eta\_{\\min},\\
0.9\\bigl(\\tfrac{\\mathrm{tol}}{\\mathrm{err}}\\bigr)^{1/(p+1)}\\bigr)\\Bigr)
$$

其中 $\\mathrm{tol}$ 是容许误差，$0.9$ 是安全系数。$\\mathrm{err}\>\\mathrm{tol}$
时拒绝这一步并缩小步长。SciPy 的 `solve_ivp`（`RK45`、`DOP853`）、Matlab
`ode45` 的实现。变化平缓处步长大，快速变化处步长自动变小。

## 稳定性

对测试方程 $y'=\\lambda y$（$\\mathrm{Re}\\lambda\<0$，解衰减），方法的一步映射
$y\_{n+1}=R(z)y\_n$，$z=h\\lambda$。**绝对稳定域** ${z:\\lvert
R(z)\\rvert\\le1}$。欧拉：$R=1+z$，稳定域是圆心 $-1$ 半径 1 的圆，要求
$h\<\\frac{2}{\\lvert\\lambda\\rvert}$；RK4 稳定域更大（实轴上约到
$-2.78$）。步长受稳定性限制，而不仅是精度（见
[稳定性与相图](0208_微积分_常微分方程_稳定性与相图.md)、[线性常微分方程组](0207_微积分_常微分方程_线性常微分方程组.md)）。

## 方程组与高阶方程

向量形式 $\\mathbf{y}'=\\mathbf{f}(t,\\mathbf{y})$
原样适用；高阶方程化为一阶：$y''=f(t,y,y')$，令
$\\mathbf{u}=(y,y')$。例：谐振子 $\\ddot x=-\\omega^2x$ 化为
$(x,v)'=(v,-\\omega^2x)$。**辛积分器**（Störmer–Verlet /
leapfrog）用于哈密顿系统，长期保持能量近似守恒，RK4
则会产生能量漂移，分子动力学与 HMC 采样用 leapfrog（见 [Langevin
动力学](0280_概率论_随机过程初步_布朗运动与伊藤积分_Langevin动力学.md)）。

## 与神经网络

  - **残差网络与欧拉法**：$\\mathbf{h}\_{t+1}=\\mathbf{h}\_t+f(\\mathbf{h}\_t)$
    就是 $\\dot{\\mathbf{h}}=f(\\mathbf{h})$ 的前向欧拉离散；更高阶 RK
    对应的网络结构（RK-Net）
  - **神经 ODE**：用 ODE 求解器（RK45、dopri5）作为网络的“层”，用伴随方法反向传播（见
    [计算图与反向传播](0371_数值计算_数值微分与积分_自动微分_计算图与反向传播.md)）
  - 扩散模型的采样器（DDIM = 欧拉；DPM-Solver、Heun 采样器是高阶方法，见 [随机微分方程
    SDE](0279_概率论_随机过程初步_布朗运动与伊藤积分_随机微分方程SDE.md)）

## 应用

  - 科学与工程仿真：天体力学、化学动力学、电路、流行病 SIR 模型
  - 控制系统仿真、生物种群模型、机器人动力学
  - 求解 PDE 的“线方法”（先空间离散成 ODE 再时间积分，见
    [有限差分法](0375_数值计算_常微分方程数值解_有限差分法.md)）

## Reference

  - Butcher, *Numerical Methods for Ordinary Differential Equations*
  - Hairer, Nørsett & Wanner, *Solving Ordinary Differential Equations
    I*
  - [Runge–Kutta methods -
    Wikipedia](https://en.wikipedia.org/wiki/Runge%E2%80%93Kutta_methods)
  - [Euler method -
    Wikipedia](https://en.wikipedia.org/wiki/Euler_method)
