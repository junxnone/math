-----

| Title     | 概率论 随机过程初步 布朗运动与伊藤积分 Langevin动力学                    |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:23:07Z`                              |
| Updated @ | `2026-12-17T01:26:13Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/280) |

-----

# Langevin 动力学

Langevin 动力学是“梯度下降加噪声”的连续时间模型：粒子在势能的梯度作用下运动，同时受到热噪声的随机扰动。它的平稳分布恰好是
Boltzmann 分布 $p\\propto e^{-U/T}$，因此既是物理中布朗运动的模型，也是机器学习中采样算法（Langevin
MCMC、SGLD）和扩散模型的基础。SDE 基础见 [随机微分方程
SDE](0279_概率论_随机过程初步_布朗运动与伊藤积分_随机微分方程SDE.md)。

## 过阻尼 Langevin 方程

$$ dX\_t=-\\nabla U(X\_t),dt+\\sqrt{2T},dW\_t $$

其中：

  - $X\_t\\in\\mathbb{R}^d$：粒子位置（或模型参数）
  - $U(x)$：势能函数（如负对数后验 $-\\ln p(x)$），$-\\nabla U$ 是力，把粒子拉向低能量处（见
    [梯度与方向导数](0009_微积分_多元函数微分_梯度与方向导数进阶.md)）
  - $T\>0$：温度，决定噪声强度；$W\_t$ 是 $d$ 维布朗运动（见
    [布朗运动与伊藤积分](0141_概率论_随机过程初步_布朗运动与伊藤积分.md)）

$T\\to0$ 时退化为梯度流 $\\dot x=-\\nabla U$；噪声使粒子能越过势垒，探索多个极小点。

## 平稳分布

其概率密度满足 Fokker–Planck 方程：

$$ \\partial\_tp=\\nabla\\cdot\\bigl(p,\\nabla U\\bigr)+T,\\Delta p $$

其中 $\\Delta=\\nabla^2$ 是拉普拉斯算子（见 [Fokker-Planck
方程](0281_概率论_随机过程初步_布朗运动与伊藤积分_Fokker_Planck方程.md)）。令
$\\partial\_tp=0$，得平稳解：

$$ p\_\\infty(x)=\\frac{1}{Z},e^{-U(x)/T},\\qquad Z=\\int e^{-U(x)/T}dx
$$

其中 $Z$ 是配分函数（归一化常数）。验证：把 $p\_\\infty$ 代入，$\\nabla p\_\\infty=-\\frac1T
p\_\\infty\\nabla U$，使 $p\\nabla U+T\\nabla p=0$，概率流为零（细致平衡）。所以**只要知道
$\\nabla U=-\\nabla\\ln p$（得分函数），就能从未归一化的分布采样**，不需要 $Z$（见
[平稳分布](0276_概率论_随机过程初步_马尔可夫过程进阶_平稳分布.md)）。

## 欠阻尼 Langevin（含动量）

$$ dx=v,dt,\\qquad dv=-\\nabla U(x),dt-\\gamma v,dt+\\sqrt{2\\gamma
T},dW\_t $$

其中 $v$ 是速度，$\\gamma$ 是摩擦系数（涨落–耗散关系：噪声强度与摩擦成对）。平稳分布是 $p(x,v)\\propto
e^{-U(x)/T-\\lvert v\\rvert^2/(2T)}$：位置 Boltzmann、速度 Maxwell。它是
Hamiltonian Monte Carlo、带动量的 SGD 的连续时间极限（见
[一阶方法与随机梯度](0081_优化理论_一阶方法与随机梯度.md)）。

## 离散化：ULA 与 MALA

Euler–Maruyama 离散化（未调整的 Langevin 算法，ULA）：

$$ x\_{k+1}=x\_k-\\eta,\\nabla U(x\_k)+\\sqrt{2\\eta
T};\\xi\_k,\\qquad\\xi\_k\\sim\\mathcal{N}(0,I) $$

其中 $\\eta$ 是步长，$\\xi\_k$ 是标准正态噪声。离散化引入偏差，平稳分布略偏离 $p\_\\infty$。**MALA**
再加 Metropolis–Hastings 接受/拒绝步修正，使目标分布严格不变（见 [MCMC
采样](0145_数理统计_贝叶斯统计_MCMC采样.md)）。

## 随机梯度 Langevin（SGLD）

用小批量梯度 $\\nabla\\tilde U$ 替代全梯度，并让步长 $\\eta\_k\\to0$，得到贝叶斯后验采样：

$$ \\theta\_{k+1}=\\theta\_k-\\eta\_k\\nabla\\tilde
U(\\theta\_k)+\\sqrt{2\\eta\_k},\\xi\_k $$

其中 $U(\\theta)=-\\ln p(\\theta)-\\sum\_i\\ln p(x\_i\\mid\\theta)$
是负对数后验。早期步长大时像 SGD 优化，后期噪声主导转为采样，一份代码同时给出点估计与不确定性（见
[贝叶斯统计](0074_数理统计_贝叶斯统计.md)）。

## 收敛性

对强凸且光滑的 $U$（见 [函数凹凸性与拐点](0190_微积分_导数与微分_函数凹凸性与拐点.md)），Langevin
过程指数收敛到平稳分布，速率由 $U$ 的强凸系数决定；非凸势有多个势阱时，跨越势垒的时间按
Arrhenius/Kramers 定律 $\\sim e^{\\Delta U/T}$ 增长，低温下混合很慢。

## 应用

  - **采样**：后验推断、能量模型的采样、分子动力学
  - **扩散模型**：得分匹配 + Langevin 采样；反向扩散过程用 $\\nabla\\ln p\_t$ 作为漂移（见
    [最优传输](0151_优化理论_线性规划_最优传输.md) 中 Wasserstein 梯度流的视角：Langevin
    是 KL 散度的 Wasserstein 梯度流）
  - **非凸优化**：噪声帮助逃离鞍点与浅局部极小（见 [非凸优化](0083_优化理论_非凸优化.md)）
  - 模拟退火：让 $T$ 缓慢下降（见 [模拟退火](0014_优化理论_非凸优化_模拟退火进阶.md)）

## Reference

  - Welling & Teh (2011). Bayesian Learning via Stochastic Gradient
    Langevin Dynamics
  - Roberts & Tweedie (1996). Exponential convergence of Langevin
    distributions
  - [Langevin dynamics -
    Wikipedia](https://en.wikipedia.org/wiki/Langevin_dynamics)
