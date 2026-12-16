-----

| Title     | 概率论 随机过程初步 布朗运动与伊藤积分 Fokker-Planck方程                |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:23:10Z`                              |
| Updated @ | `2026-12-16T10:23:10Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/281) |

-----

# Fokker-Planck 方程

Fokker–Planck
方程描述随机微分方程的解的**概率密度**如何随时间演化：从“追踪一条随机路径”转为“追踪整个分布”，把随机问题变成确定性的偏微分方程。随机微分方程见
[随机微分方程 SDE](0279_概率论_随机过程初步_布朗运动与伊藤积分_随机微分方程SDE.md)。

## 方程

对一维 SDE $dX\_t=\\mu(X\_t,t),dt+\\sigma(X\_t,t),dW\_t$，$X\_t$ 的密度
$p(x,t)$ 满足：

$$ \\frac{\\partial p}{\\partial t}=-\\frac{\\partial}{\\partial
x}\\bigl\[\\mu(x,t),p\\bigr\]+\\frac12\\frac{\\partial^2}{\\partial
x^2}\\bigl\[\\sigma^2(x,t),p\\bigr\] $$

其中：

  - $-\\partial\_x(\\mu p)$：漂移项（对流），表示概率被确定性力“输运”
  - $\\frac12\\partial\_{xx}(\\sigma^2p)$：扩散项，表示噪声使分布变宽、变平坦
  - 初始条件 $p(x,0)=p\_0(x)$ 是 $X\_0$ 的分布

高维形式：$\\partial\_tp=-\\nabla\\cdot(\\boldsymbol\\mu
p)+\\frac12\\sum\_{ij}\\partial\_i\\partial\_j\\bigl\[(\\sigma\\sigma^\\top)\_{ij}p\\bigr\]$。它也称为前向
Kolmogorov 方程。

## 守恒形式

写成连续性方程：

$$ \\partial\_tp+\\partial\_xJ=0,\\qquad J=\\mu
p-\\tfrac12\\partial\_x(\\sigma^2p) $$

其中 $J$ 是概率流。概率总量守恒：$\\frac{d}{dt}\\int
p,dx=-\[J\]\_{-\\infty}^{\\infty}=0$（边界无流出，见
[散度定理与斯托克斯定理](0206_微积分_曲线曲面积分与场论_散度定理与斯托克斯定理.md)）。平稳状态下
$\\partial\_tp=0$，一维时 $J=0$（零流）。

## 推导思路

对任意光滑检验函数 $\\varphi(x)$，由伊藤引理（见 [随机微分方程
SDE](0279_概率论_随机过程初步_布朗运动与伊藤积分_随机微分方程SDE.md)）：

$$
\\frac{d}{dt}\\mathbb{E}\[\\varphi(X\_t)\]=\\mathbb{E}\\Bigl\[\\mu\\varphi'+\\tfrac12\\sigma^2\\varphi''\\Bigr\]
$$

其中右边是“生成元”
$\\mathcal{L}\\varphi=\\mu\\varphi'+\\frac12\\sigma^2\\varphi''$
作用的期望。用分部积分把导数从 $\\varphi$ 移到 $p$ 上，得到
$\\int\\varphi,\\partial\_tp,dx=\\int\\varphi,\\mathcal{L}^*p,dx$，其中
$\\mathcal{L}^*$ 是伴随算子，这就是 Fokker–Planck 方程（见
[换元积分与分部积分](0192_微积分_积分_换元积分与分部积分.md)）。

## 例子

**布朗运动**（$\\mu=0$，$\\sigma$
常数，$D=\\sigma^2/2$）：$\\partial\_tp=D,\\partial\_{xx}p$，即热方程，解为高斯
$p=\\frac{1}{\\sqrt{4\\pi Dt}}e^{-x^2/4Dt}$（见
[热方程与扩散](0209_微积分_偏微分方程初步_热方程与扩散.md)）。

**Ornstein–Uhlenbeck 过程**（$\\mu=-\\theta x$，$\\sigma$ 常数）：令
$\\partial\_tp=0$ 与 $J=0$，得 $\\theta xp+\\frac{\\sigma^2}{2}p'=0$，平稳解
$p\_\\infty\\propto e^{-\\theta x^2/\\sigma^2}$，即
$\\mathcal{N}\\bigl(0,\\frac{\\sigma^2}{2\\theta}\\bigr)$。

**梯度流（Langevin）**：$\\mu=-U'(x)$，$\\sigma^2=2T$，平稳解 $p\_\\infty\\propto
e^{-U/T}$（见 [Langevin 动力学](0280_概率论_随机过程初步_布朗运动与伊藤积分_Langevin动力学.md)）。

## 与 Wasserstein 梯度流

当漂移是势的梯度 $\\boldsymbol\\mu=-\\nabla U$，$\\sigma^2=2T$：

$$ \\partial\_tp=\\nabla\\cdot(p\\nabla U)+T\\Delta
p=\\nabla\\cdot\\Bigl(p,\\nabla\\frac{\\delta F}{\\delta
p}\\Bigr),\\qquad F\[p\]=\\int Up,dx+T\\int p\\ln p,dx $$

其中 $F$ 是自由能（能量项 + 熵项）。Jordan–Kinderlehrer–Otto 定理指出：Fokker–Planck
方程是自由能在 2-Wasserstein 度量下的梯度流（见 [Wasserstein
距离](0168_信息论_互信息与KL散度_Wasserstein距离.md)、[最优传输](0151_优化理论_线性规划_最优传输.md)）。自由能的下降对应
KL 散度 $D\_{\\mathrm{KL}}(p\\Vert p\_\\infty)$ 的单调减小（H 定理）。

## 数值求解

  - **有限差分/有限体积**：把空间离散，保持概率非负和守恒（见 [偏微分方程](0153_微积分_偏微分方程初步.md)）
  - **蒙特卡洛**：直接模拟大量 SDE 样本，更适合高维
  - **谱方法**：用本征函数展开，$p=\\sum c\_k(t)\\phi\_k(x)$，每个模态以速率 $\\lambda\_k$
    衰减（见 [常微分方程](0057_微积分_常微分方程.md) 的分离变量）

## 应用

  - 统计物理：非平衡态、布朗粒子、化学反应动力学
  - 扩散生成模型：前向过程的边缘分布演化；概率流 ODE 与 Fokker–Planck 方程保持相同的边缘分布
  - 金融：Black–Scholes 方程是其变形；波动率模型的密度演化
  - 神经科学：神经元膜电位的扩散模型；种群动力学

## Reference

  - Risken, *The Fokker-Planck Equation*
  - Pavliotis, *Stochastic Processes and Applications*
  - [Fokker–Planck equation -
    Wikipedia](https://en.wikipedia.org/wiki/Fokker%E2%80%93Planck_equation)
