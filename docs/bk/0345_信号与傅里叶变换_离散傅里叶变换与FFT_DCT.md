-----

| Title     | 信号与傅里叶变换 离散傅里叶变换与FFT DCT                            |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:02:42Z`                              |
| Updated @ | `2026-12-16T11:02:42Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/345) |

-----

# DCT

离散余弦变换（Discrete Cosine Transform,
DCT）把信号表示为一组不同频率的**余弦**函数的叠加。由于它的**能量压缩**特性（能量集中在少数低频系数）和不引入边界不连续，DCT
是 JPEG、MPEG、MP3 等有损压缩的核心。傅里叶变换见 [DFT 与
FFT](0102_信号与傅里叶变换_离散傅里叶变换与FFT.md)。

## 定义（DCT-II）

对长度 $N$ 的序列 $x\[n\]$：

$$
X\[k\]=\\sum\_{n=0}^{N-1}x\[n\]\\cos\\Bigl\[\\frac{\\pi}{N}\\Bigl(n+\\frac12\\Bigr)k\\Bigr\],\\qquad
k=0,1,\\dots,N-1 $$

其中 $k$ 是频率索引，$k=0$ 是直流分量，$k$ 越大频率越高。归一化（正交）版本：

$$
X\[k\]=\\alpha\_k\\sum\_{n=0}^{N-1}x\[n\]\\cos\\Bigl\[\\frac{\\pi}{N}\\Bigl(n+\\frac12\\Bigr)k\\Bigr\],\\qquad\\alpha\_0=\\sqrt{\\tfrac1N},\\
\\alpha\_{k\>0}=\\sqrt{\\tfrac2N} $$

其中 $\\alpha\_k$ 使变换矩阵 $C$ 是**正交矩阵**（$C^\\top C=I$，保持能量，见
[正交矩阵](0032_线性代数_Matrix_正交矩阵.md)、[Parseval
定理](0343_信号与傅里叶变换_连续傅里叶变换_Parseval定理.md)），逆变换 $x=C^\\top
X$ 即 DCT-III。基向量是不同频率的余弦采样。

## 与 DFT 的关系

DCT 等价于对**偶对称延拓**后的信号做 DFT：把长度 $N$ 的信号镜像成长度 $2N$
的偶对称信号（$x\[2N-1-n\]=x\[n\]$）再做 DFT，取前 $N$ 个系数（带半样本移位
$\\frac12$）。镜像延拓使信号首尾**连续**，不像 DFT
的周期延拓那样在边界产生跳变，所以不会有“频谱泄漏”，高频系数更小，能量更集中。结果全是实数（无需复数运算）。

## 能量压缩特性

对强相关的相邻样本（如自然图像）：DCT 近似 KLT（Karhunen–Loève 变换，即 PCA
的特征基）对一阶马尔可夫（AR(1)）过程的最优变换，且无需依赖数据（见
[PCA](0046_线性代数_PCA.md)、[AR MA
ARIMA](0283_概率论_随机过程初步_AR-MA-ARIMA.md)）。大部分能量集中在少数低频
DCT 系数，丢弃小系数产生的误差平方等于被丢弃系数的平方和（Parseval）。

## 二维 DCT 与 JPEG

对 $8\\times8$ 图像块 $f\[m,n\]$：

$$
F\[u,v\]=\\alpha\_u\\alpha\_v\\sum\_{m=0}^{7}\\sum\_{n=0}^{7}f\[m,n\]\\cos\\Bigl\[\\frac{\\pi(2m+1)u}{16}\\Bigr\]\\cos\\Bigl\[\\frac{\\pi(2n+1)v}{16}\\Bigr\]
$$

其中 $\\alpha\_0=\\sqrt{1/8}$，$\\alpha\_{u\>0}=\\sqrt{2/8}$。可分离：先对行再对列做一维
DCT（见 [二维 DFT 与图像频谱](0344_信号与傅里叶变换_离散傅里叶变换与FFT_二维DFT与图像频谱.md)）。JPEG 流程：

1.  把图像分成 $8\\times8$ 块，亮度值减 128
2.  对每块做二维 DCT
3.  **量化**：$\\hat
    F\[u,v\]=\\mathrm{round}\\bigl(F\[u,v\]/Q\[u,v\]\\bigr)$，$Q$
    是量化表，高频的量化步长大（人眼对高频不敏感）。这是**有损**的唯一步骤
4.  之字形（zigzag）扫描，使零集中在末尾，游程编码 + Huffman 熵编码（见 [Huffman
    编码](0170_信息论_信源编码_Huffman编码.md)）

例：平坦块的 DCT 只有 $F\[0,0\]$ 非零；有垂直边缘的块只有第一行（水平频率）非零。

## 快速算法与比较

DCT 可以用 FFT 在 $O(N\\log N)$ 内计算（把序列重排后做 $N$ 点复 FFT，或 $2N$ 点实
FFT）。有整数近似（H.264/HEVC 使用整数变换，避免浮点漂移）。

| 变换        | 值      | 能量压缩（图像）    | 适用                                                |
| --------- | ------ | ----------- | ------------------------------------------------- |
| DFT       | 复数     | 边界跳变带来泄漏，较差 | 频谱分析、滤波                                           |
| DCT       | 实数     | 好，接近 KLT    | 图像/视频/音频压缩                                        |
| 小波变换      | 实数，多分辨 | 好，且无块效应     | JPEG 2000，见 [短时傅里叶与小波](0105_信号与傅里叶变换_短时傅里叶与小波.md) |
| KLT / PCA | 数据相关   | 最优（线性）      | 需要传输基，复杂                                          |

表中依次为变换、数值类型、图像上的能量压缩效果与适用场景。结论：DCT 在“压缩效果、固定基、计算快”间取得平衡。

## 变体

  - DCT-I 至 DCT-IV，对应不同的边界对称条件；MDCT（修正 DCT，重叠窗口）用于
    MP3、AAC、Vorbis，消除块边界伪影
  - 离散正弦变换 DST；Hadamard 变换（只含 $\\pm1$）

## 应用

  - 图像/视频压缩（JPEG、MPEG、H.26x）、音频编码（MDCT）
  - 梅尔倒谱系数（MFCC）的最后一步是对对数梅尔谱做 DCT 去相关（见
    [梅尔频谱](0347_信号与傅里叶变换_短时傅里叶与小波_梅尔频谱.md)）
  - 数字水印、特征提取与降维、人脸识别的低频系数特征
  - 求解偏微分方程的谱方法（Neumann 边界条件，对应余弦基）；Vision Transformer 与神经网络频域训练

## Reference

  - Ahmed, Natarajan & Rao (1974). Discrete Cosine Transform
  - Wallace, G. (1992). The JPEG Still Picture Compression Standard
  - [Discrete cosine transform -
    Wikipedia](https://en.wikipedia.org/wiki/Discrete_cosine_transform)
