-----

| Title     | 数值计算 误差与浮点数 数值稳定的softmax与log-sum-exp                |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:03:30Z`                              |
| Updated @ | `2026-12-16T11:03:30Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/360) |

-----

# 数值稳定的 softmax 与 log-sum-exp

softmax 与
log-sum-exp（LSE）涉及指数运算，直接按公式计算会在输入较大或较小时**上溢或下溢**。通过减去最大值的平移技巧可以让计算稳定，这是所有深度学习框架实现
softmax 与交叉熵的标准做法。指数与对数见 [指数与对数](0181_Math_指数与对数.md)。

## 定义与问题

$$
\\mathrm{softmax}(\\mathbf{x})\_i=\\frac{e^{x\_i}}{\\sum\_je^{x\_j}},\\qquad\\mathrm{LSE}(\\mathbf{x})=\\ln\\sum\_je^{x\_j}
$$

其中 $\\mathbf{x}\\in\\mathbb{R}^n$ 是 logits。浮点问题：

  - **上溢**：$e^{x}$ 在 $x\>88$（FP32）、$x\>709$（FP64）、$x\>11$（FP16，最大值
    65504）时变成 `inf`，结果 `inf/inf = NaN`
  - **下溢**：$x\<-103$（FP32）时 $e^x=0$；若所有 $x\_j$ 都很负，分母为 0，除零，得到 NaN；LSE 取
    $\\ln0=-\\infty$

## 平移不变性与稳定公式

softmax 对输入平移不变：对任意常数 $m$，

$$
\\frac{e^{x\_i}}{\\sum\_je^{x\_j}}=\\frac{e^{x\_i-m}}{\\sum\_je^{x\_j-m}},\\qquad\\mathrm{LSE}(\\mathbf{x})=m+\\ln\\sum\_je^{x\_j-m}
$$

其中取 $m=\\max\_jx\_j$。平移后每个指数 $e^{x\_j-m}\\in(0,1\]$，**不会上溢**，且最大项恰为
1，所以分母 $\\ge1$，**不会下溢到 0**（其他项下溢到 0 是无害的，本来就可忽略）。

例：$\\mathbf{x}=(1000,1001,1002)$。直接计算 $e^{1000}=\\infty$，得 NaN。平移
$m=1002$：$e^{-2},e^{-1},e^0=0.135,0.368,1$，求和 $1.503$，softmax
$=(0.090,0.245,0.665)$；$\\mathrm{LSE}=1002+\\ln1.503=1002.41$。

## 稳定的 log-softmax 与交叉熵

分类损失需要 $\\ln p\_y=x\_y-\\mathrm{LSE}(\\mathbf{x})$：

$$ \\ln\\mathrm{softmax}(\\mathbf{x})\_i=x\_i-m-\\ln\\sum\_je^{x\_j-m}
$$

**不要**先算 softmax 再取对数（softmax 值下溢为 0 时 $\\ln0=-\\infty$）。交叉熵 $L=-\\ln
p\_y=\\mathrm{LSE}(\\mathbf{x})-x\_y$，直接由 LSE 计算，梯度
$\\mathbf{p}-\\mathbf{e}\_y$ 同样稳定（见
[交叉熵与损失函数](0087_信息论_交叉熵与损失函数.md)、[常见层的梯度
Linear Softmax
LayerNorm](0250_线性代数_Matrix_矩阵微积分_常见层的梯度.md)）。框架函数：`torch.logsumexp`、`F.log_softmax`、`F.cross_entropy`（融合实现，接受
logits）、`jax.nn.logsumexp`、`tf.nn.softmax_cross_entropy_with_logits`。

## 二元情形：log-sigmoid 与 softplus

$$
\\ln\\sigma(x)=-\\ln(1+e^{-x})=-\\mathrm{softplus}(-x),\\qquad\\mathrm{softplus}(x)=\\ln(1+e^x)=\\max(x,0)+\\ln\\bigl(1+e^{-\\lvert
x\\rvert}\\bigr) $$

其中 $\\sigma(x)=\\frac1{1+e^{-x}}$ 是 sigmoid。右端的稳定形式避免 $e^x$ 上溢，并用
`log1p` 保持小量精度（见
[灾难性抵消](0358_数值计算_误差与浮点数_灾难性抵消.md)）。稳定的二元交叉熵：`binary_cross_entropy_with_logits`，内部为
$\\max(x,0)-xy+\\ln(1+e^{-\\lvert x\\rvert})$。

## 为什么减最大值而不是均值

减去均值也保持比例，但可能仍有 $x\_j-\\bar x$ 很大。减去最大值保证指数的最大值为 $e^0=1$，上溢必不可能。在 FP16
中还要注意：$\\sum\_je^{x\_j-m}$ 在 $n$ 很大时可能超过 65504（$n\>65504$ 个接近 1
的项），因此 LSE/softmax 的累加用 FP32 累加器（见 [Kahan
求和](0359_数值计算_误差与浮点数_Kahan求和.md)、[FP16 BF16
FP8](https://junxnone.github.io/xwiki/#/0351_Hardware_Precision_FP16BF16)）。

## 温度与极限

带温度 $T$：$\\mathrm{softmax}(\\mathbf{x}/T)$。$T\\to0$ 趋于 argmax 的
one-hot（硬最大），$T\\to\\infty$ 趋于均匀。LSE 是 $\\max$ 的光滑近似：

$$ \\max\_jx\_j\\ \\le\\ \\mathrm{LSE}(\\mathbf{x})\\ \\le\\
\\max\_jx\_j+\\ln n $$

其中右边的间隙最大为 $\\ln n$（全部相等时）。性质：LSE 是凸函数，其梯度正是
softmax（$\\nabla\\mathrm{LSE}=\\mathrm{softmax}$，见
[共轭函数](0313_优化理论_凸集与凸函数_共轭函数.md)：LSE 与负熵互为共轭）。

## 注意力中的应用

注意力 $\\mathrm{softmax}(QK^\\top/\\sqrt d)V$ 的 softmax 沿很长的序列，朴素实现需先存完整的
$n\\times n$ 分数矩阵。FlashAttention 采用**在线（分块）softmax**
递推更新最大值与归一化因子，既稳定又省内存（见 [在线
softmax 与 Welford 方差](0361_数值计算_误差与浮点数_在线softmax与Welford方差.md)）。

## 例子：log 域的概率乘法

隐马尔可夫模型的前向算法在对数域递推
$\\ln\\alpha\_t(j)=\\mathrm{LSE}*i\\bigl(\\ln\\alpha*{t-1}(i)+\\ln
a\_{ij}\\bigr)+\\ln b\_j(o\_t)$，避免连乘概率下溢到 0（见
[隐马尔可夫模型](0142_概率论_随机过程初步_隐马尔可夫模型.md)）。Sinkhorn
算法的对数域稳定版也用 LSE（见 [Sinkhorn
算法](0334_优化理论_线性规划_最优传输_Sinkhorn算法.md)）。混合高斯的对数似然
$\\ln\\sum\_k\\pi\_k\\mathcal{N}(x\\mid\\cdot)$ 同样（见
[混合高斯模型](0267_概率论_常见分布_混合高斯模型.md)）。

## 实践检查清单

  - 永远对 logits 用融合的 `log_softmax / cross_entropy`，不要手动 `softmax` 再 `log`
  - 手写时先减最大值；遇到全 $-\\infty$ 的行（被 mask 掉）要特殊处理，避免
    $\\infty-\\infty=\\mathrm{NaN}$
  - 低精度推理下：softmax 在 FP32 中计算再转回
  - 检验：用大输入（如 $\\pm1000$）测试输出是否有限

## Reference

  - Blanchard, Higham & Higham (2021). Accurately computing the
    log-sum-exp and softmax functions
  - Goodfellow, Bengio & Courville, *Deep Learning*, Section 4.1
  - [LogSumExp - Wikipedia](https://en.wikipedia.org/wiki/LogSumExp)
