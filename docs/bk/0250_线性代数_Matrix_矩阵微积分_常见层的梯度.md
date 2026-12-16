-----

| Title     | 线性代数 Matrix 矩阵微积分 常见层的梯度                            |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:25Z`                              |
| Updated @ | `2026-12-16T10:11:25Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/250) |

-----

# 常见层的梯度 Linear Softmax LayerNorm

神经网络的反向传播要求每一层都能计算“损失对输入、对参数的梯度”。本文推导三种最常见的层：线性层、Softmax（配合交叉熵）与
LayerNorm 的梯度。推导用到矩阵微积分与链式法则，约定为分母布局（见
[分子布局与分母布局](0247_线性代数_Matrix_矩阵微积分_分子布局与分母布局.md)），记号
$\\bar{\\mathbf{y}}=\\partial L/\\partial\\mathbf{y}$ 表示上游传来的梯度。

## 线性层

$$ Y=XW+\\mathbf{1}\\mathbf{b}^\\top $$

其中：

  - $X\\in\\mathbb{R}^{N\\times d\_{in}}$：$N$
    个样本的输入，$W\\in\\mathbb{R}^{d\_{in}\\times
    d\_{out}}$：权重，$\\mathbf{b}\\in\\mathbb{R}^{d\_{out}}$：偏置，$\\mathbf{1}\\in\\mathbb{R}^N$
    全 1
  - $Y\\in\\mathbb{R}^{N\\times d\_{out}}$：输出，$\\bar Y=\\partial
    L/\\partial Y$ 与 $Y$ 同形

由 $dL=\\mathrm{tr}(\\bar Y^\\top
dY)$，$dY=dX,W+X,dW+\\mathbf{1},d\\mathbf{b}^\\top$，并用迹技巧（见
[迹技巧求导](0248_线性代数_Matrix_矩阵微积分_迹技巧求导.md)）：

$$ \\bar X=\\bar Y,W^\\top,\\qquad\\bar W=X^\\top\\bar
Y,\\qquad\\bar{\\mathbf{b}}=\\bar Y^\\top\\mathbf{1}=\\sum\_{n}\\bar
Y\_{n,:} $$

形状检查：$\\bar X$ 是 $N\\times d\_{in}$，$\\bar W$ 是 $d\_{in}\\times
d\_{out}$，与对应的变量同形。

## Softmax + 交叉熵

对 logits
$\\mathbf{z}\\in\\mathbb{R}^K$，$p\_k=\\dfrac{e^{z\_k}}{\\sum\_je^{z\_j}}$，真实类别
$y$，交叉熵 $L=-\\ln p\_y$（见 [交叉熵与损失函数](0087_信息论_交叉熵与损失函数.md)）。Softmax 的雅可比：

$$ \\frac{\\partial p\_i}{\\partial z\_j}=p\_i(\\delta\_{ij}-p\_j)\\
\\Longleftrightarrow\\
J=\\mathrm{diag}(\\mathbf{p})-\\mathbf{p}\\mathbf{p}^\\top $$

其中 $\\delta\_{ij}$ 是克罗内克 delta（$i=j$ 时为 1）。结合交叉熵 $\\bar
p\_k=-\\mathbb{1}\[k=y\]/p\_y$，两者相乘后大量消去：

$$ \\frac{\\partial L}{\\partial\\mathbf{z}}=\\mathbf{p}-\\mathbf{e}\_y
$$

其中 $\\mathbf{e}\_y$ 是类别 $y$ 的 one-hot 向量。这就是为什么深度学习框架提供融合的
`softmax_cross_entropy`：梯度仅为“预测概率减去标签”，数值稳定且计算简单。数值稳定实现要减去
$\\max\_jz\_j$（见 [指数与对数](0181_Math_指数与对数.md)）。

## LayerNorm

对单个样本 $\\mathbf{x}\\in\\mathbb{R}^d$：

$$
\\mu=\\frac1d\\sum\_ix\_i,\\quad\\sigma^2=\\frac1d\\sum\_i(x\_i-\\mu)^2,\\quad\\hat
x\_i=\\frac{x\_i-\\mu}{\\sqrt{\\sigma^2+\\epsilon}},\\quad
y\_i=\\gamma\_i\\hat x\_i+\\beta\_i $$

其中 $\\mu,\\sigma^2$ 是该样本特征维上的均值与方差，$\\epsilon$ 防止除零，$\\gamma,\\beta$
是可学习的缩放与偏移。令 $\\bar{\\hat x}\_i=\\bar y\_i\\gamma\_i$，则：

$$ \\bar x\_i=\\frac{1}{\\sqrt{\\sigma^2+\\epsilon}}\\Bigl(\\bar{\\hat
x}\_i-\\frac1d\\sum\_j\\bar{\\hat x}\_j-\\hat
x\_i\\cdot\\frac1d\\sum\_j\\bar{\\hat x}\_j\\hat x\_j\\Bigr) $$

$$ \\bar\\gamma\_i=\\sum\_{n}\\bar y\_{n,i},\\hat
x\_{n,i},\\qquad\\bar\\beta\_i=\\sum\_n\\bar y\_{n,i} $$

其中后两式对批次内的样本 $n$ 求和。理解：输入梯度减去它的均值（去掉与“整体平移”相关的方向），再减去与 $\\hat x$
的投影（去掉与“整体缩放”相关的方向）：反映了归一化让输出对这两种变化不敏感（见
[投影](0042_线性代数_投影.md)）。

## 汇总

| 层          | 前向                 | 反向（对输入的梯度）                                      |
| ---------- | ------------------ | ----------------------------------------------- |
| 线性         | $Y=XW+\\mathbf{b}$ | $\\bar X=\\bar YW^\\top$                        |
| ReLU       | $y=\\max(0,x)$     | $\\bar x=\\bar y\\odot\\mathbb{1}\[x\>0\]$      |
| Softmax+CE | $L=-\\ln p\_y$     | $\\bar{\\mathbf{z}}=\\mathbf{p}-\\mathbf{e}\_y$ |
| LayerNorm  | 如上                 | 见上式                                             |

表中列出各层前向与对输入梯度的公式，其中 $\\odot$ 是逐元素乘积（见
[哈达玛积](0028_线性代数_Matrix_哈达玛乘积.md)）。

## 验证梯度

用有限差分检查：$\\frac{L(\\theta+\\varepsilon\\mathbf{e}\_i)-L(\\theta-\\varepsilon\\mathbf{e}\_i)}{2\\varepsilon}$，与解析梯度相对误差应小于约
$10^{-6}$（双精度）。也可用 `torch.autograd.gradcheck`（见
[自动微分](0152_数值计算_数值微分与积分_自动微分.md)）。

## Reference

  - Goodfellow, Bengio & Courville, *Deep Learning*, Chapter 6
  - Ba et al. (2016). Layer Normalization
  - [Backpropagation -
    Wikipedia](https://en.wikipedia.org/wiki/Backpropagation)
