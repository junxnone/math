-----

| Title     | 机器学习 训练 参数初始化XavierHe                               |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-17T01:13:34Z`                              |
| Updated @ | `2026-12-17T01:13:34Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/428) |

-----

# 参数初始化 Xavier He

神经网络的初始权重决定训练一开始信号能否顺利前传、梯度能否顺利反传。初始化过大，激活与梯度逐层放大而爆炸；过小则逐层缩小而消失。**Xavier（Glorot）初始化**与
**He 初始化**通过保持各层方差不变来解决这一问题，是现代深度学习的默认选择。相关问题见
[梯度消失与爆炸](0430_机器学习_训练_梯度消失与爆炸.md)，期望与方差见
[期望、方差与协方差](0064_概率论_期望方差与矩.md)。

## 问题：方差如何逐层传播

考虑一层线性变换 $y=\\sum\_{j=1}^{n\_{in}}w\_jx\_j$，权重 $w\_j$ 独立同分布、均值 0、方差
$\\mathrm{Var}(w)$，输入 $x\_j$ 独立、均值 0、方差 $\\mathrm{Var}(x)$。则

$$
\\mathrm{Var}(y)=\\sum\_{j=1}^{n\_{in}}\\mathrm{Var}(w\_jx\_j)=n\_{in},\\mathrm{Var}(w),\\mathrm{Var}(x)
$$

其中 $n\_{in}$ 是该层的输入单元数（扇入）。每过一层方差乘以 $n\_{in}\\mathrm{Var}(w)$。堆叠 $L$
层后输出方差为
$\\bigl(n\_{in}\\mathrm{Var}(w)\\bigr)^L\\mathrm{Var}(x)$：若因子大于 1
则指数爆炸，小于 1 则指数衰减。目标：令 $n\_{in}\\mathrm{Var}(w)=1$。

反向同理：梯度对输入的方差
$\\mathrm{Var}(\\delta\_{in})=n\_{out}\\mathrm{Var}(w)\\mathrm{Var}(\\delta\_{out})$（扇出
$n\_{out}$）。前向和反向都稳定需要 $\\mathrm{Var}(w)=\\frac1{n\_{in}}$ 与
$\\frac1{n\_{out}}$，折中取调和平均。

## Xavier / Glorot 初始化

适用于关于 0 对称、在 0 附近近似线性的激活（tanh、sigmoid 的线性段、线性层）：

$$ \\mathrm{Var}(w)=\\frac{2}{n\_{in}+n\_{out}},\\qquad
W\\sim\\mathcal{N}\!\\Bigl(0,\\frac{2}{n\_{in}+n\_{out}}\\Bigr)\\
\\text{或}\\
U\\Bigl\[-\\sqrt{\\tfrac{6}{n\_{in}+n\_{out}}},\\sqrt{\\tfrac{6}{n\_{in}+n\_{out}}}\\Bigr\]
$$

其中均匀分布 $U\[-a,a\]$ 的方差是 $\\frac{a^2}{3}$，令其等于
$\\frac{2}{n\_{in}+n\_{out}}$ 得
$a=\\sqrt{6/(n\_{in}+n\_{out})}$（均匀分布的方差见
[均匀分布与指数分布](0264_概率论_常见分布_均匀分布与指数分布.md)）。

## He / Kaiming 初始化

ReLU 把一半的输入置 0，使后一层输入的二阶矩只剩一半：设 $z$ 关于 0 对称，$a=\\max(0,z)$，则
$\\mathbb{E}\[a^2\]=\\frac12\\mathrm{Var}(z)$。于是

$$
\\mathrm{Var}(z^{(l)})=n\_{in}\\mathrm{Var}(w)\\cdot\\tfrac12\\mathrm{Var}(z^{(l-1)})\\
\\Rightarrow\\ \\mathrm{Var}(w)=\\frac{2}{n\_{in}},\\qquad
W\\sim\\mathcal{N}\\bigl(0,\\tfrac2{n\_{in}}\\bigr) $$

其中因子 2 补偿 ReLU 丢掉的一半能量。对 Leaky ReLU（负斜率
$a$）：$\\mathrm{Var}(w)=\\frac{2}{(1+a^2)n\_{in}}$。

| 激活                | 推荐初始化               | $\\mathrm{Var}(w)$            |
| ----------------- | ------------------- | ----------------------------- |
| tanh / 线性         | Xavier              | $\\frac{2}{n\_{in}+n\_{out}}$ |
| ReLU / Leaky ReLU | He                  | $\\frac2{n\_{in}}$            |
| SELU              | LeCun 正态            | $\\frac1{n\_{in}}$（配合自归一化性质）  |
| 注意力投影、Transformer | 小方差正态（如 0.02）或按层数缩放 | 残差分支输出再除 $\\sqrt{2L}$         |

表中依次为激活函数、推荐初始化与方差。

## 其他要点

  - **偏置**初始化为 0；BN 的 $\\gamma=1,\\beta=0$（见
    [归一化的数学](0429_机器学习_训练_归一化的数学BNLN.md)）；残差分支最后一层可初始化为
    0，使网络起始为恒等映射
  - **不能全零初始化**：同层神经元对称，梯度相同，永远无法分化（对称破缺需要随机性）
  - **正交初始化**：用随机正交矩阵（对随机高斯矩阵做 QR，见 [QR
    算法](0376_数值计算_特征值数值算法_QR算法.md)），使线性网络的所有奇异值为
    1，深层 RNN 与线性网络中保持范数，**动力学等距**（见 [正交矩阵](0218_线性代数_向量空间_正交补.md)）
  - **LSUV / 数据依赖初始化**：用一批数据逐层调整缩放，使各层输出方差为 1
  - **预训练**初始化优于随机初始化（迁移学习）；LoRA 中 $B=0$（见 [低秩分解
    LoRA](0436_机器学习_压缩_低秩分解LoRA.md)）

## 例子

一个 10 层的 ReLU 网络，每层宽 512。若 $W\\sim\\mathcal{N}(0,0.01^2)$，则
$n\_{in}\\mathrm{Var}(w)/2=512\\times10^{-4}/2=0.0256$，10 层后方差缩小
$0.0256^{10}\\approx10^{-16}$，激活消失；若用 He 初始化（$\\mathrm{Var}=2/512$），因子为
1，方差稳定。

## 应用

所有深度网络的默认设置（PyTorch 的
`nn.init.xavier_uniform_`、`kaiming_normal_`）；训练超深网络（ResNet、Transformer
的 Fixup、T-Fixup、DeepNorm）；神经正切核与“平均场”理论分析初始化的临界性。

## Reference

  - Glorot & Bengio (2010). Understanding the difficulty of training
    deep feedforward neural networks
  - He et al. (2015). Delving Deep into Rectifiers
  - Saxe et al. (2014). Exact solutions to the nonlinear dynamics of
    learning in deep linear networks
  - [Weight initialization -
    Wikipedia](https://en.wikipedia.org/wiki/Weight_initialization)
