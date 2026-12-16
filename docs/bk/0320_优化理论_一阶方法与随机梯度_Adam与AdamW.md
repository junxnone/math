-----

| Title     | 优化理论 一阶方法与随机梯度 Adam与AdamW                           |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:44:08Z`                              |
| Updated @ | `2026-12-16T10:44:08Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/320) |

-----

# Adam 与 AdamW

Adam（Adaptive Moment Estimation）结合了动量（梯度的一阶矩）与
RMSProp（梯度平方的二阶矩），并对初始偏差做校正，是深度学习中使用最广的优化器。AdamW
修正了 Adam 中权重衰减的实现方式，是训练 Transformer 与大模型的标准选择。前置方法见 [Momentum 与
Nesterov](0318_优化理论_一阶方法与随机梯度_Momentum与Nesterov.md)、[AdaGrad
RMSProp](0319_优化理论_一阶方法与随机梯度_AdaGrad与RMSProp.md)。

## Adam 算法

设梯度 $\\mathbf{g}\_t$，超参 $\\beta\_1=0.9,\\ \\beta\_2=0.999,\\
\\epsilon=10^{-8}$：

$$
\\mathbf{m}*t=\\beta\_1\\mathbf{m}*{t-1}+(1-\\beta\_1)\\mathbf{g}\_t,\\qquad\\mathbf{v}*t=\\beta\_2\\mathbf{v}*{t-1}+(1-\\beta\_2),\\mathbf{g}\_t\\odot\\mathbf{g}\_t
$$

$$
\\hat{\\mathbf{m}}\_t=\\frac{\\mathbf{m}\_t}{1-\\beta\_1^t},\\qquad\\hat{\\mathbf{v}}\_t=\\frac{\\mathbf{v}*t}{1-\\beta\_2^t},\\qquad\\boldsymbol\\theta*{t+1}=\\boldsymbol\\theta\_t-\\eta,\\frac{\\hat{\\mathbf{m}}\_t}{\\sqrt{\\hat{\\mathbf{v}}\_t}+\\epsilon}
$$

其中：

  - $\\mathbf{m}\_t$：梯度的指数滑动平均（一阶矩，即动量），$\\mathbf{v}\_t$：梯度平方的指数滑动平均（二阶矩）
  - $\\hat{\\mathbf{m}}\_t,\\hat{\\mathbf{v}}\_t$：偏差校正。初始
    $\\mathbf{m}\_0=\\mathbf{v}\_0=0$，早期估计偏向 0；因为
    $\\mathbb{E}\[\\mathbf{m}\_t\]=(1-\\beta\_1^t)\\mathbb{E}\[\\mathbf{g}\]$，除以
    $1-\\beta\_1^t$ 得到无偏估计
  - $\\eta$：学习率（常用 $10^{-3}$ 到 $10^{-4}$），$\\epsilon$：数值稳定项，所有运算按元素进行

## 直观理解

更新量 $\\frac{\\hat m}{\\sqrt{\\hat v}}$ 是“信噪比”：梯度方向一致时 $\\lvert\\hat
m\\rvert\\approx\\sqrt{\\hat v}$，步长约为 $\\eta$；梯度噪声大（符号来回变）时 $\\hat m$
小、$\\sqrt{\\hat v}$ 大，步长自动缩小。每个参数的更新幅度大致被限制在 $\\eta$
量级，与梯度的绝对尺度无关，所以对不同层的尺度差异不敏感。

## $L^2$ 正则 vs 解耦权重衰减

对损失加 $\\frac\\lambda2\\lVert\\theta\\rVert^2$，梯度变为
$\\mathbf{g}+\\lambda\\boldsymbol\\theta$。在 Adam 中这个项也会被
$\\frac{1}{\\sqrt{\\hat v}}$ 缩放：梯度大的参数（$\\hat v$
大）正则被削弱，**权重衰减的效果与参数的梯度历史耦合**，不再等价于
$L^2$ 正则。AdamW 把权重衰减**从梯度中分离**，直接作用于参数：

$$
\\boldsymbol\\theta\_{t+1}=\\boldsymbol\\theta\_t-\\eta\\Bigl(\\frac{\\hat{\\mathbf{m}}\_t}{\\sqrt{\\hat{\\mathbf{v}}\_t}+\\epsilon}+\\lambda,\\boldsymbol\\theta\_t\\Bigr)
$$

其中 $\\lambda$ 是权重衰减系数（常取 $0.01\\sim0.1$）。这使正则化强度独立于自适应缩放，调参更简单，并在
Transformer、ViT 等模型上泛化明显更好（见 [过拟合与正则化](0307_数理统计_过拟合与正则化.md)）。

## 与其他优化器对比

| 优化器                    | 特点                 | 常见场景                   |
| ---------------------- | ------------------ | ---------------------- |
| SGD + Momentum         | 简单，泛化好，需要仔细调学习率    | 卷积网络、视觉                |
| Adam                   | 收敛快，对学习率较鲁棒，泛化有时略差 | 默认选择、NLP、强化学习、GAN      |
| AdamW                  | 解耦权重衰减，泛化更好        | Transformer / 大语言模型预训练 |
| Adafactor / 8-bit Adam | 降低优化器状态内存          | 超大模型                   |
| Lion                   | 只用符号更新，内存更省        | 大规模视觉/语言               |

表中依次为优化器、特点与场景。结论：训练大语言模型的典型设置为
AdamW，$\\beta\_1=0.9$，$\\beta\_2=0.95$，$\\epsilon=10^{-8}$，权重衰减
0.1，配合 warmup + cosine 衰减（见 [学习率调度](0321_优化理论_一阶方法与随机梯度_学习率调度.md)）。

## 收敛性与已知问题

  - 原始 Adam 在某些凸问题上可能不收敛（Reddi 等给出反例，因 $\\sqrt{v\_t}$ 的“记忆”不单调）；AMSGrad
    通过取 $\\hat v\_t=\\max(\\hat v\_{t-1},v\_t)$ 修复
  - 大模型训练中 $\\epsilon$、$\\beta\_2$ 影响显著：$\\beta\_2$ 取 $0.95$ 比 $0.999$
    对梯度突变更敏感，训练更稳定
  - 梯度中少量极大值可能导致损失尖峰（loss spike），常配合梯度裁剪（见
    [梯度裁剪](0322_优化理论_一阶方法与随机梯度_梯度裁剪.md)）
  - 内存：每个参数需额外存 $m,v$（2 倍参数量），混合精度下通常用 FP32 保存（见 [FP16 BF16
    FP8](https://junxnone.github.io/xwiki/#/0351_Hardware_Precision_FP16BF16)）

## 例子

单个参数，梯度恒为 $g=0.1$，$\\beta\_1=0.9,\\beta\_2=0.999$，第 1
步：$m\_1=0.01$，$v\_1=10^{-5}$，$\\hat m\_1=0.1$，$\\hat v\_1=0.01$，更新
$\\eta\\frac{0.1}{0.1}=\\eta$。若不做偏差校正，更新是
$\\eta\\frac{0.01}{0.00316}\\approx3.16\\eta$，被放大 3 倍多——这正是偏差校正的必要性。

## 应用

  - 几乎所有深度学习任务：语言模型、扩散模型、强化学习、图神经网络
  - 对稀疏梯度（嵌入层）可用 SparseAdam

## Reference

  - Kingma & Ba (2015). Adam: A Method for Stochastic Optimization
  - Loshchilov & Hutter (2019). Decoupled Weight Decay Regularization
  - Reddi, Kale & Kumar (2018). On the Convergence of Adam and Beyond
  - [Stochastic gradient descent: Adam -
    Wikipedia](https://en.wikipedia.org/wiki/Stochastic_gradient_descent#Adam)
