-----

| Title     | 信号与傅里叶变换 卷积 im2col与GEMM                             |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:03:10Z`                              |
| Updated @ | `2026-12-16T11:03:10Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/354) |

-----

# im2col 与 GEMM

卷积神经网络中最常用的卷积实现是 **im2col +
GEMM**：把输入图像的每个卷积窗口展开成一列（im2col），再把整个卷积变成一次大的矩阵乘法（GEMM,
General Matrix Multiply）。这样可以复用高度优化的 BLAS / GPU 矩阵乘内核。卷积见
[卷积](0100_信号与傅里叶变换_卷积.md)，分块矩阵乘见
[分块矩阵](0220_线性代数_Matrix_分块矩阵.md)。

## 卷积的矩阵形式

设输入 $X\\in\\mathbb{R}^{C\_{in}\\times H\\times W}$，卷积核
$K\\in\\mathbb{R}^{C\_{out}\\times C\_{in}\\times k\_h\\times k\_w}$，输出
$Y\\in\\mathbb{R}^{C\_{out}\\times H\_o\\times W\_o}$：

$$
Y\[o,i,j\]=\\sum\_{c=0}^{C\_{in}-1}\\sum\_{a=0}^{k\_h-1}\\sum\_{b=0}^{k\_w-1}K\[o,c,a,b\];X\[c,\\
si+a,\\ sj+b\] $$

其中 $s$ 是步长（stride），$H\_o=\\lfloor\\frac{H+2p-k\_h}{s}\\rfloor+1$（$p$
是填充，$W\_o$ 同理）。每个输出位置 $(i,j)$ 是核与对应窗口（“patch”）展开向量的内积（见
[内积与夹角](0212_线性代数_Vector_内积与夹角.md)）。

## im2col：展开窗口

把每个输出位置对应的 $C\_{in}\\cdot k\_h\\cdot k\_w$ 个输入元素排成一列，所有位置并排成矩阵：

$$
X\_{\\mathrm{col}}\\in\\mathbb{R}^{(C\_{in}k\_hk\_w)\\times(H\_oW\_o)},\\qquad
K\_{\\mathrm{mat}}\\in\\mathbb{R}^{C\_{out}\\times(C\_{in}k\_hk\_w)} $$

其中 $X\_{\\mathrm{col}}$ 的每一列是一个展开的窗口，$K\_{\\mathrm{mat}}$
的每一行是一个展平的卷积核（滤波器）。则：

$$
Y\_{\\mathrm{mat}}=K\_{\\mathrm{mat}},X\_{\\mathrm{col}}\\in\\mathbb{R}^{C\_{out}\\times(H\_oW\_o)}
$$

再 reshape 成 $C\_{out}\\times H\_o\\times W\_o$。**一次 GEMM 完成整个卷积**（见
[矩阵乘积](0027_线性代数_Matrix_矩阵乘积.md)、[张量收缩
einsum](0252_线性代数_张量基础_张量收缩einsum.md)）。

## 例子

$C\_{in}=1$，$3\\times3$ 输入、$2\\times2$ 核、步长 1、无填充，$H\_o=W\_o=2$：

$$ X=\\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\\end{pmatrix}\\ \\Rightarrow\\
X\_{\\mathrm{col}}=\\begin{pmatrix}1&2&4&5\\2&3&5&6\\4&5&7&8\\5&6&8&9\\end{pmatrix}
$$

其中 $X\_{\\mathrm{col}}$ 的每一列是一个 $2\\times2$ 窗口按行展开。核
$\\begin{pmatrix}a\&b\\c\&d\\end{pmatrix}$ 展平为行向量
$(a,b,c,d)$，$Y=(a,b,c,d),X\_{\\mathrm{col}}$ 得到 4 个输出。

## 代价分析

| 项                          | 数量                                                        |
| -------------------------- | --------------------------------------------------------- |
| 计算量（乘加数）                   | $C\_{out},C\_{in},k\_hk\_w,H\_oW\_o$（与直接卷积相同）             |
| 额外内存（$X\_{\\mathrm{col}}$） | $C\_{in}k\_hk\_wH\_oW\_o$，约为输入的 $k\_hk\_w$ 倍（$k=3$ 时 9 倍） |

表中依次为项与数量。结论：im2col
不减少计算，而是把不规则的滑窗访问变成**规则的大矩阵乘**，使数据复用与向量化达到近峰值效率；代价是内存膨胀（重叠窗口元素被复制）。

## 反向传播

梯度同样是矩阵乘：

$$ \\frac{\\partial L}{\\partial K\_{\\mathrm{mat}}}=\\frac{\\partial
L}{\\partial
Y\_{\\mathrm{mat}}},X\_{\\mathrm{col}}^\\top,\\qquad\\frac{\\partial
L}{\\partial
X\_{\\mathrm{col}}}=K\_{\\mathrm{mat}}^\\top,\\frac{\\partial
L}{\\partial Y\_{\\mathrm{mat}}} $$

后者得到的 $\\frac{\\partial L}{\\partial X\_{\\mathrm{col}}}$ 再通过
**col2im**（把重叠窗口的梯度累加回对应的输入位置）得到输入梯度（见 [常见层的梯度 Linear Softmax
LayerNorm](0250_线性代数_Matrix_矩阵微积分_常见层的梯度.md)）。

## 优化与替代

  - **隐式 GEMM**：不显式构造 $X\_{\\mathrm{col}}$，在 GEMM
    内核读取数据时现场计算地址（cuDNN、CUTLASS），省去内存开销
  - **布局**：NHWC 布局使通道维连续，更适合做 GEMM（见 [内存布局 NCHW
    NHWC](0253_线性代数_张量基础_内存布局.md)）
  - **1×1 卷积**：$k=1$ 时无需 im2col，直接是 $C\_{out}\\times C\_{in}$ 与
    $C\_{in}\\times HW$ 的矩阵乘；全连接层同理
  - **算法选择**：小核用 Winograd（见 [Winograd
    卷积](0355_信号与傅里叶变换_卷积_Winograd卷积.md)）、大核用
    FFT（见 [FFT 卷积](0356_信号与傅里叶变换_卷积_FFT卷积.md)）、深度可分离卷积用专用内核（见
    [可分离卷积](0357_信号与傅里叶变换_卷积_可分离卷积.md)）。cuDNN/oneDNN 会按尺寸自动选择
  - **量化**：INT8 GEMM 使用 Tensor Core 或 VNNI 指令，卷积同样通过 im2col 转化

## 与其他视角的联系

  - 展开的窗口矩阵是 **Toeplitz / Hankel** 型结构，卷积核对应的完整稀疏矩阵是（块）Toeplitz 矩阵（见
    [Toeplitz 与循环矩阵](0255_线性代数_Matrix_Toeplitz与循环矩阵.md)）
  - Transformer 中的 patch embedding（把图像切成 $16\\times16$ 块再线性映射）就是步长等于核大小的
    im2col 卷积
  - `torch.nn.Unfold` / `Fold` 即 im2col / col2im

## 应用

  - Caffe、早期 TensorFlow/PyTorch CPU 的卷积实现；移动端推理框架（NCNN、MNN、TFLite）
  - 理解卷积层的计算量、内存占用与性能瓶颈（用 Roofline 模型分析，见 [算术强度与
    Roofline](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)、[分块矩阵乘法](https://junxnone.github.io/xwiki/#/0412_Hardware_Practice_GEMM)）

## Reference

  - Chellapilla, Puri & Simard (2006). High Performance Convolutional
    Neural Networks for Document Processing
  - Chetlur et al. (2014). cuDNN: Efficient Primitives for Deep Learning
  - [Convolutional neural network: im2col -
    Wikipedia](https://en.wikipedia.org/wiki/Convolutional_neural_network)
