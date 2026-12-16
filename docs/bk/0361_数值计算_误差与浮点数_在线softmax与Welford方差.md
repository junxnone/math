-----

| Title     | 数值计算 误差与浮点数 在线softmax与Welford方差                     |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:03:33Z`                              |
| Updated @ | `2026-12-16T11:03:33Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/361) |

-----

# 在线 softmax 与 Welford 方差

流式数据（逐个到来、无法一次装入内存）的统计量需要**在线算法**：每来一个数据就更新，不必保存历史。Welford
算法在线、数值稳定地计算均值与方差；在线 softmax
则把同样的思想用于注意力，在不物化整行分数的情况下一次扫描完成
softmax，这是 FlashAttention 的关键。稳定求和见 [Kahan
求和](0359_数值计算_误差与浮点数_Kahan求和.md)。

## 朴素方差公式的问题

两遍法：先求均值 $\\bar x$，再求 $\\frac1n\\sum(x\_i-\\bar x)^2$——需要存储全部数据。单遍法
$\\mathrm{Var}=\\mathbb{E}\[x^2\]-(\\mathbb{E}x)^2$ 只需累加 $\\sum x$ 与
$\\sum x^2$，但当均值远大于标准差时，两项几乎相等，发生**灾难性抵消**，结果可能严重失真甚至为负（见
[灾难性抵消](0358_数值计算_误差与浮点数_灾难性抵消.md)）。例：数据
$10^9+{4,7,13,16}$，单遍法在 FP32 下得到错误甚至负的方差。

## Welford 算法

维护计数 $n$、均值 $\\mu\_n$、平方偏差和 $M\_n=\\sum\_{i\\le
n}(x\_i-\\mu\_n)^2$，来了新数据 $x\_n$：

$$
\\delta=x\_n-\\mu\_{n-1},\\qquad\\mu\_n=\\mu\_{n-1}+\\frac{\\delta}{n},\\qquad
M\_n=M\_{n-1}+\\delta,(x\_n-\\mu\_n) $$

其中 $\\delta$ 是新数据相对旧均值的偏差，$(x\_n-\\mu\_n)$
是相对新均值的偏差。方差：$\\sigma^2=\\frac{M\_n}{n}$（总体）或
$\\frac{M\_n}{n-1}$（样本，见
[偏差与方差](0289_数理统计_点估计_偏差与方差.md)）。更新式只含“小量”的乘积，**没有两个大数相减**，所以数值稳定。

**推导**：$\\mu\_n=\\frac{(n-1)\\mu\_{n-1}+x\_n}{n}$，展开 $M\_n-M\_{n-1}$
并代入即得（用
$x\_n-\\mu\_n=\\frac{n-1}{n}\\delta$）：$M\_n=M\_{n-1}+\\frac{n-1}{n}\\delta^2$，与上式等价。

## 合并两组（并行）：Chan 公式

两组数据 $(n\_A,\\mu\_A,M\_A)$、$(n\_B,\\mu\_B,M\_B)$ 的合并统计量：

$$ n=n\_A+n\_B,\\qquad\\mu=\\mu\_A+\\delta\\frac{n\_B}{n},\\qquad
M=M\_A+M\_B+\\delta^2\\frac{n\_An\_B}{n},\\qquad\\delta=\\mu\_B-\\mu\_A
$$

其中 $\\delta$ 是两组均值之差。可用于 MapReduce、多 GPU 同步 BatchNorm 的统计量合并（见
[并行归约](0380_数值计算_并行归约.md)）。

## 例子

数据 ${2,4,4,4,5,5,7,9}$（均值 5，总体方差
4）。逐个更新：$n=1$：$\\mu=2,M=0$；$n=2$：$\\delta=2$，$\\mu=3$，$M=0+2\\cdot(4-3)=2$；$n=3$：$\\delta=1$，$\\mu=3.33$，$M=2+1\\cdot(4-3.33)=2.67$；……最终
$\\mu=5$，$M=32$，$\\sigma^2=\\frac{32}{8}=4$ ✓。

## 在线 softmax

对一行分数 $s\_1,\\dots,s\_n$ 计算
$\\mathrm{softmax}(s)\_i=\\frac{e^{s\_i-m}}{\\ell}$，$m=\\max
s\_i$，$\\ell=\\sum\_je^{s\_j-m}$。稳定版需要先扫描一遍找最大值（见 [数值稳定的 softmax 与
log-sum-exp](0360_数值计算_误差与浮点数_数值稳定的softmax与log-sum-exp.md)）。**在线版本**一次扫描就同时维护运行最大值
$m\_k$ 与归一化因子 $\\ell\_k$：

$$
m\_k=\\max(m\_{k-1},s\_k),\\qquad\\ell\_k=\\ell\_{k-1},e^{m\_{k-1}-m\_k}+e^{s\_k-m\_k}
$$

其中 $m\_{k-1}-m\_k\\le0$：当最大值更新时，旧的和 $\\ell\_{k-1}$ 需要按
$e^{m\_{k-1}-m\_k}$ **重新缩放**到新的基准下。扫描结束得到
$m=m\_n,\\ell=\\ell\_n$，$\\mathrm{softmax}\_i=e^{s\_i-m\_n}/\\ell\_n$。这与
Welford 同属“递推更新充分统计量并在更新时修正基准”（均值的移动对应最大值的移动）。

## 与矩阵乘结合：FlashAttention

注意力 $O=\\mathrm{softmax}(QK^\\top)V$。把 $K,V$ 分块（每块 $B$
行），对一个查询行依次处理各块，同时维护输出的**未归一化**加权和
$\\mathbf{o}*k=\\sum*{j\\le k}e^{s\_j-m\_k}\\mathbf{v}\_j$：

$$
\\mathbf{o}*k=\\mathbf{o}*{k-1},e^{m\_{k-1}-m\_k}+e^{s\_k-m\_k},\\mathbf{v}\_k,\\qquad
O=\\frac{\\mathbf{o}\_n}{\\ell\_n} $$

其中 $\\mathbf{v}\_k$ 是对应的值向量，$\\mathbf{o}$ 是累积的输出（与 $\\ell$
一样随最大值变化而缩放）。这样**无需存储 $n\\times n$
的注意力矩阵**，显存从 $O(n^2)$ 降到 $O(n)$，并减少对 HBM 的读写（IO 感知，见
[分块矩阵](0220_线性代数_Matrix_分块矩阵.md)、[算术强度与
Roofline](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)），结果与标准注意力**精确一致**。

## 其他在线算法

| 统计量         | 在线更新                                                                                                                    |
| ----------- | ----------------------------------------------------------------------------------------------------------------------- |
| 均值          | $\\mu\_n=\\mu\_{n-1}+\\frac{x\_n-\\mu\_{n-1}}n$                                                                         |
| 协方差         | 类似 Welford：$C\_n=C\_{n-1}+\\frac{n-1}{n}(\\mathbf{x}-\\mu)(\\mathbf{x}-\\mu)^\\top$                                     |
| 指数滑动平均（EMA） | $\\bar x\\leftarrow(1-\\alpha)\\bar x+\\alpha x$（Adam、BatchNorm 动量，见 [Adam 与 AdamW](0320_优化理论_一阶方法与随机梯度_Adam与AdamW.md)） |
| 最小二乘（RLS）   | 秩 1 更新 $P$（Sherman–Morrison，见 [低秩加对角结构](0256_线性代数_Matrix_低秩加对角结构.md)）                                                   |
| 分位数         | P² 算法、t-digest 草图                                                                                                       |

表中依次为统计量与在线更新。BatchNorm 的运行均值/方差、训练日志中的滑动平均损失都用这类更新。

## 应用

  - BatchNorm/LayerNorm 的统计量计算（分布式、融合内核中常用 Welford）
  - 传感器流、日志监控的实时均值方差、A/B 测试的在线统计
  - Transformer 长序列训练/推理（FlashAttention、PagedAttention、Triton 内核）
  - 在线学习、增量 PCA

## Reference

  - Welford, B. P. (1962). Note on a method for calculating corrected
    sums of squares and products
  - Chan, Golub & LeVeque (1983). Algorithms for computing the sample
    variance
  - Milakov & Gimelshein (2018). Online normalizer calculation for
    softmax
  - Dao et al. (2022). FlashAttention: Fast and Memory-Efficient Exact
    Attention with IO-Awareness
  - [Algorithms for calculating variance -
    Wikipedia](https://en.wikipedia.org/wiki/Algorithms_for_calculating_variance)
