-----

| Title     | 概率论 随机过程初步 马尔可夫决策过程 Bellman方程                       |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:23:01Z`                              |
| Updated @ | `2026-12-16T10:23:01Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/278) |

-----

# Bellman 方程

Bellman 方程把“一个状态的长期价值”递归地写成“即时奖励 + 后继状态的折扣价值”。它是动态规划与强化学习的核心方程。马尔可夫决策过程见
[马尔可夫决策过程](0143_概率论_随机过程初步_马尔可夫决策过程.md)。

## 设定

MDP 由 $(\\mathcal{S},\\mathcal{A},P,r,\\gamma)$ 给出：状态集、动作集、转移概率
$P(s'\\mid s,a)$、奖励 $r(s,a)$、折扣因子 $\\gamma\\in\[0,1)$。策略 $\\pi(a\\mid
s)$ 给出每个状态下选动作的概率。回报 $G\_t=\\sum\_{k=0}^\\infty\\gamma^kr\_{t+k}$。

## 价值函数与 Bellman 期望方程

$$ V^\\pi(s)=\\mathbb{E}*\\pi\[G\_t\\mid s\_t=s\]=\\sum\_a\\pi(a\\mid
s)\\Bigl\[r(s,a)+\\gamma\\sum*{s'}P(s'\\mid s,a)V^\\pi(s')\\Bigr\] $$

其中：

  - $V^\\pi(s)$：从状态 $s$ 出发遵循策略 $\\pi$ 的期望回报（状态价值）
  - 方括号内是“动作 $a$ 的价值”：即时奖励加折扣后的下一状态价值的期望
  - 动作价值：$Q^\\pi(s,a)=r(s,a)+\\gamma\\sum\_{s'}P(s'\\mid
    s,a)V^\\pi(s')$，$V^\\pi(s)=\\sum\_a\\pi(a\\mid s)Q^\\pi(s,a)$

推导：把 $G\_t=r\_t+\\gamma G\_{t+1}$ 代入，用全期望公式展开（见
[条件期望](0268_概率论_期望方差与矩_条件期望.md)）。

## 矩阵形式

固定策略 $\\pi$ 时，$V^\\pi$ 满足线性方程组：

$$ \\mathbf{v}=\\mathbf{r}*\\pi+\\gamma P*\\pi\\mathbf{v}\\
\\Longrightarrow\\ \\mathbf{v}=(I-\\gamma P\_\\pi)^{-1}\\mathbf{r}\_\\pi
$$

其中 $\\mathbf{v}\\in\\mathbb{R}^{\\lvert\\mathcal{S}\\rvert}$
是所有状态的价值，$P\_\\pi$ 是策略诱导的状态转移矩阵（行和为 1，见
[平稳分布](0276_概率论_随机过程初步_马尔可夫过程进阶_平稳分布.md)），$\\mathbf{r}*\\pi$
是平均即时奖励。由于 $\\gamma\<1$ 且 $\\lVert P*\\pi\\rVert\_\\infty=1$，$I-\\gamma
P\_\\pi$ 可逆（Neumann 级数 $\\sum\\gamma^kP\_\\pi^k$ 收敛，见
[线性方程组](0035_线性代数_线性方程组.md)）。

## Bellman 最优方程

最优价值 $V^\*(s)=\\max\_\\pi V^\\pi(s)$ 满足：

$$ V^*(s)=\\max\_a\\Bigl\[r(s,a)+\\gamma\\sum\_{s'}P(s'\\mid
s,a)V^*(s')\\Bigr\],\\qquad Q^*(s,a)=r(s,a)+\\gamma\\sum\_{s'}P(s'\\mid
s,a)\\max\_{a'}Q^*(s',a') $$

其中 $\\max$
取代了对策略的平均。最优策略为贪心：$\\pi^*(s)=\\arg\\max\_aQ^*(s,a)$。这是**非线性**方程（因为
$\\max$）。

## 压缩映射与算法

定义 Bellman 最优算子 $(\\mathcal{T}V)(s)=\\max\_a\[\\dots\]$，它是 $\\gamma$-压缩：

$$
\\lVert\\mathcal{T}V-\\mathcal{T}V'\\rVert\_\\infty\\le\\gamma,\\lVert
V-V'\\rVert\_\\infty $$

其中 $\\lVert\\cdot\\rVert\_\\infty$ 是上确界范数。由 Banach 不动点定理，$V^\*$ 存在且唯一，迭代
$V\_{k+1}=\\mathcal{T}V\_k$ 以几何速率 $\\gamma^k$ 收敛（见 [Lipschitz
连续](0191_微积分_极限与连续_Lipschitz连续.md)，压缩即 Lipschitz 常数 $\<1$）。

| 算法         | 思路                                                                 | 说明                                                             |
| ---------- | ------------------------------------------------------------------ | -------------------------------------------------------------- |
| 价值迭代       | 反复应用 $\\mathcal{T}$                                                | 每轮 $O(\\lvert\\mathcal{S}\\rvert^2\\lvert\\mathcal{A}\\rvert)$ |
| 策略迭代       | 策略评估（解线性方程）+ 贪心改进                                                  | 迭代次数少，每次求解较贵                                                   |
| Q-learning | 用采样近似 $\\mathcal{T}$：$Q\\leftarrow Q+\\alpha(r+\\gamma\\max Q'-Q)$ | 无需模型，离策略                                                       |
| TD / SARSA | 用 $r+\\gamma V(s')$ 作为目标                                           | 在线、单步更新                                                        |
| DQN        | 用神经网络逼近 $Q$                                                        | 加经验回放与目标网络                                                     |

表中列出算法、思路与说明。结论：这些强化学习算法都是 Bellman 方程的不同求解/逼近方式，$r+\\gamma V(s')-V(s)$
称为 TD 误差。

## 例子

两状态 MDP，固定策略下
$P=\\begin{pmatrix}0.5&0.5\\0.2&0.8\\end{pmatrix}$，$\\mathbf{r}=(1,0)^\\top$，$\\gamma=0.9$：

$$
\\mathbf{v}=(I-0.9P)^{-1}\\mathbf{r}=\\begin{pmatrix}0.55&-0.45\\-0.18&0.28\\end{pmatrix}^{-1}\\begin{pmatrix}1\\0\\end{pmatrix}\\approx\\begin{pmatrix}3.17\\2.04\\end{pmatrix}
$$

其中矩阵的逆用二阶公式计算（行列式 $0.55\\times0.28-0.45\\times0.18=0.073$）。

## 应用

  - 强化学习的所有基于价值的方法、策略梯度中的优势函数 $A=Q-V$
  - 动态规划：最短路径（Bellman–Ford 即 Bellman 方程的图版本，见
    [最短路径](0115_图论_最短路径.md)）、背包、编辑距离（见
    [动态规划](0010_离散数学_递推与生成函数_动态规划进阶.md)）
  - 运筹与金融：最优停止、期权定价、库存控制
  - 连续时间：Hamilton–Jacobi–Bellman 方程

## Reference

  - Sutton & Barto, *Reinforcement Learning: An Introduction*, Chapter
    3–4
  - Bellman, R. (1957). *Dynamic Programming*
  - [Bellman equation -
    Wikipedia](https://en.wikipedia.org/wiki/Bellman_equation)
