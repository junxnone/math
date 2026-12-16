-----

| Title     | 信号与傅里叶变换 卷积 Winograd卷积                              |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:03:13Z`                              |
| Updated @ | `2026-12-16T11:03:13Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/355) |

-----

# Winograd 卷积

Winograd
卷积是一种**减少乘法次数**的小核卷积算法：通过把输入和卷积核变换到另一个域，在其中用更少的逐元素乘法完成计算，再变换回来。对
$3\\times3$ 卷积可把乘法减少到约 $\\frac49$（或更多），是 GPU/CPU/NPU 上实现 $3\\times3$
卷积的主流快速算法之一。卷积的矩阵实现见 [im2col 与
GEMM](0354_信号与傅里叶变换_卷积_im2col与GEMM.md)。

## 一维 $F(2,3)$ 的最小滤波算法

计算 2 个输出、核长
3：$y\_0=d\_0g\_0+d\_1g\_1+d\_2g\_2$，$y\_1=d\_1g\_0+d\_2g\_1+d\_3g\_2$。直接计算需要
$2\\times3=6$ 次乘法。Winograd 把乘法减少到 4 次：

$$ \\begin{aligned} m\_1&=(d\_0-d\_2),g\_0,&\\
m\_2&=(d\_1+d\_2),\\tfrac{g\_0+g\_1+g\_2}{2}\\
m\_3&=(d\_2-d\_1),\\tfrac{g\_0-g\_1+g\_2}{2},&\\ m\_4&=(d\_1-d\_3),g\_2
\\end{aligned} \\qquad y\_0=m\_1+m\_2+m\_3,\\quad y\_1=m\_2-m\_3-m\_4 $$

其中 $d\_i$ 是输入，$g\_i$ 是核。核的变换（含 $\\frac12$ 的项）可以**预先计算**一次，所以每个输出块只需 4
次乘法 + 一些加法，乘法数从 6 降到 4（$1.5\\times$ 减少）。一般地 $F(m,r)$（$m$ 个输出、核长
$r$）只需 $m+r-1$ 次乘法，这是理论下界（Winograd 1980），用中国剩余定理 / 多项式插值（Toom–Cook）得到。

## 矩阵形式

$$
\\mathbf{y}=A^\\top\\Bigl\[(G\\mathbf{g})\\odot(B^\\top\\mathbf{d})\\Bigr\]
$$

其中 $\\mathbf{g}$ 是核，$\\mathbf{d}$ 是输入片，$G,B^\\top,A^\\top$
是固定的变换矩阵（常数，只含
$0,\\pm1,\\pm\\frac12$），$\\odot$
是逐元素乘积。含义：把核（$G$）与输入（$B^\\top$）各变换到“Winograd
域”，在那里做逐点乘（这是唯一的乘法），再用 $A^\\top$ 变换回输出。对 $F(2,3)$：

$$
B^\\top=\\begin{pmatrix}1&0&-1&0\\0&1&1&0\\0&-1&1&0\\0&1&0&-1\\end{pmatrix},\\quad
G=\\begin{pmatrix}1&0&0\\\\frac12&\\frac12&\\frac12\\\\frac12&-\\frac12&\\frac12\\0&0&1\\end{pmatrix},\\quad
A^\\top=\\begin{pmatrix}1&1&1&0\\0&1&-1&-1\\end{pmatrix} $$

这与快速傅里叶卷积的思想一脉相承，但在实数域内、针对极小的尺寸，并避免了复数运算（见
[卷积定理](0342_信号与傅里叶变换_连续傅里叶变换_卷积定理.md)）。

## 二维：嵌套

二维 $F(m\\times m,r\\times r)$ 用 1D 变换的嵌套：

$$ Y=A^\\top\\Bigl\[(GgG^\\top)\\odot(B^\\top dB)\\Bigr\]A $$

其中 $g$ 是 $r\\times r$ 核，$d$ 是 $(m+r-1)\\times(m+r-1)$ 的输入块，$Y$ 是
$m\\times m$ 输出块（见 [克罗内克积](0026_线性代数_Matrix_克罗内克积.md)，二维变换对应
$A^\\top\\otimes A^\\top$）。

| 方案                       | 输出块         | 乘法（直接 → Winograd） | 减少            |
| ------------------------ | ----------- | ----------------- | ------------- |
| $F(2\\times2,3\\times3)$ | $2\\times2$ | $36\\to16$        | $2.25\\times$ |
| $F(4\\times4,3\\times3)$ | $4\\times4$ | $144\\to36$       | $4\\times$    |
| $F(6\\times6,3\\times3)$ | $6\\times6$ | $324\\to64$       | $5.06\\times$ |

表中依次为方案、输出块大小、一个块内的乘法数（直接 →
Winograd）与减少倍数。结论：输出块越大，乘法越少；但变换中的加法增多，数值精度下降。

## 多通道的实现：把乘法变成 GEMM

对 $C\_{in}$ 个输入通道、$C\_{out}$ 个输出通道，在 Winograd 域中，每个频率位置 $(\\xi,\\nu)$
的计算是通道间的矩阵乘：

$$ M\[\\xi,\\nu\]=U\[\\xi,\\nu\];V\[\\xi,\\nu\],\\qquad
U\\in\\mathbb{R}^{C\_{out}\\times C\_{in}},\\
V\\in\\mathbb{R}^{C\_{in}\\times T} $$

其中 $U$ 是变换后的核，$V$ 是变换后的输入片（$T$ 是图块总数）。每个位置一个 GEMM，共 $(m+r-1)^2$
个独立的批量矩阵乘，高度并行。步骤：输入变换 → 批量 GEMM → 输出变换。

## 数值精度与局限

  - **精度**：变换矩阵含的小数（$\\frac12$、$\\frac14$，大块时更大的系数）会放大舍入误差；FP16/INT8
    下尤甚，$F(4,3)$ 在 FP16 下需要谨慎，$F(6,3)$ 更差。可用更好选择的插值点（如
    $\\pm\\frac12$）或每步缩放缓解
  - **适用性**：主要用于**步长为 1** 的小核（$3\\times3$，也有
    $5\\times5$、$1\\times7$）；大核（$\>5$）和步幅 $\>1$
    收益小；深度可分离卷积的通道乘法少，收益低
  - **内存**：变换后的特征图更大（块重叠）
  - **量化**：INT8 Winograd 需要把变换后的值放到更宽的范围（如 INT10/INT16）

## 与其他算法比较

| 算法               | 最适合的核                 | 乘法数（相对直接）            | 精度/复杂度                                                    |
| ---------------- | --------------------- | -------------------- | --------------------------------------------------------- |
| 直接 / im2col+GEMM | 任意，尤其 $1\\times1$     | 1                    | 精确、通用（见 [im2col 与 GEMM](0354_信号与傅里叶变换_卷积_im2col与GEMM.md)） |
| Winograd         | $3\\times3$, stride 1 | 约 $0.25$–$0.44$      | 数值略差，变换开销                                                 |
| FFT 卷积           | 大核（$\\ge7$）           | 随核增大显著降低             | 复数运算、内存，见 [FFT 卷积](0356_信号与傅里叶变换_卷积_FFT卷积.md)             |
| 可分离卷积            | 先天低秩的核                | 降到 $\\frac{1}{k}$ 量级 | 改变模型结构，见 [可分离卷积](0357_信号与傅里叶变换_卷积_可分离卷积.md)               |

表中依次为算法、最适合的核、相对乘法数与精度/复杂度特点。结论：现代库（cuDNN、oneDNN、MNN、TVM）在运行时对每个卷积层自动选择最快的算法。

## 应用

  - ResNet、VGG 等以 $3\\times3$ 卷积为主的网络的推理加速（Lavin & Gray, 2016）
  - 移动端/边缘 NPU 的卷积加速，FPGA 上节省 DSP 乘法器
  - 推广：Winograd–Toom–Cook 用于大整数/多项式乘法、小规模矩阵乘（Strassen 类算法）

## Reference

  - Winograd, S. (1980). *Arithmetic Complexity of Computations*
  - Lavin & Gray (2016). Fast Algorithms for Convolutional Neural
    Networks
  - [Winograd FFT algorithm / minimal filtering
    algorithms](https://arxiv.org/abs/1509.09308)
