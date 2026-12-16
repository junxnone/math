-----

| Title     | 线性代数 Matrix Toeplitz与循环矩阵                           |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:40Z`                              |
| Updated @ | `2026-12-16T10:11:40Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/255) |

-----

# Toeplitz 与循环矩阵

Toeplitz 矩阵沿每条对角线的元素相同，循环矩阵是每行是上一行循环右移得到的特殊 Toeplitz
矩阵。两者都是卷积运算的矩阵形式，循环矩阵还能被傅里叶变换对角化，因此矩阵乘法可以用
FFT 在 $O(n\\log n)$ 内完成。特殊矩阵见 [特殊矩阵](0221_线性代数_Matrix_特殊矩阵.md)。

## Toeplitz 矩阵

$$
T=\\begin{pmatrix}t\_0\&t\_{-1}\&t\_{-2}\&t\_{-3}\\t\_1\&t\_0\&t\_{-1}\&t\_{-2}\\t\_2\&t\_1\&t\_0\&t\_{-1}\\t\_3\&t\_2\&t\_1\&t\_0\\end{pmatrix},\\qquad
T\_{ij}=t\_{i-j} $$

其中 $t\_k$ 是第 $k$ 条对角线上的常数，整个 $n\\times n$ 矩阵只需 $2n-1$
个参数。出现场景：平稳时间序列的协方差矩阵
$\\Sigma\_{ij}=\\gamma(i-j)$（只依赖时间差）、线性时不变系统的卷积矩阵。

## 循环矩阵

$$
C=\\begin{pmatrix}c\_0\&c\_{n-1}&\\cdots\&c\_1\\c\_1\&c\_0&\\cdots\&c\_2\\\\vdots&\\vdots&\\ddots&\\vdots\\c\_{n-1}\&c\_{n-2}&\\cdots\&c\_0\\end{pmatrix},\\qquad
C\_{ij}=c\_{(i-j)\\bmod n} $$

其中 $\\bmod$ 表示模 $n$ 的余数，$\\mathbf{c}=(c\_0,\\dots,c\_{n-1})^\\top$
是第一列。第 $j$ 列是第一列循环下移 $j$ 位。

## 与卷积的关系

$C\\mathbf{x}$ 等于 $\\mathbf{c}$ 与 $\\mathbf{x}$ 的**循环卷积**：

$$ (C\\mathbf{x})*i=\\sum*{j=0}^{n-1}c\_{(i-j)\\bmod
n},x\_j=(\\mathbf{c}\\ast\\mathbf{x})\_i $$

其中 $\\ast$ 是循环卷积（见 [卷积](0100_信号与傅里叶变换_卷积.md)）。线性（非循环）卷积可用 Toeplitz
矩阵表示；把序列补零后，线性卷积变为循环卷积。

## 被傅里叶基对角化

循环矩阵的特征向量是傅里叶基向量 $\\mathbf{f}\_k=\\frac1{\\sqrt
n}(1,\\omega^k,\\omega^{2k},\\dots)^\\top$，$\\omega=e^{2\\pi
i/n}$，对应特征值：

$$
\\lambda\_k=\\sum\_{j=0}^{n-1}c\_j,\\omega^{jk}=(\\mathrm{DFT},\\mathbf{c})\_k
$$

其中 $\\lambda\_k$ 恰好是 $\\mathbf{c}$ 的离散傅里叶变换。所以：

$$ C=F^\*,\\mathrm{diag}(\\lambda),F,\\qquad
C\\mathbf{x}=\\mathrm{IFFT}\\bigl(\\mathrm{FFT}(\\mathbf{c})\\odot\\mathrm{FFT}(\\mathbf{x})\\bigr)
$$

其中 $F$ 是酉的 DFT 矩阵，$F^\*$ 是其共轭转置，$\\odot$ 是逐元素乘积（见 [DFT 与
FFT](0102_信号与傅里叶变换_离散傅里叶变换与FFT.md)、[对角化](0229_线性代数_特征值与特征向量_对角化.md)）。这就是**卷积定理**：时域卷积等于频域乘积。

## 计算性质

| 运算     | 稠密矩阵     | Toeplitz / 循环                            |
| ------ | -------- | ---------------------------------------- |
| 存储     | $n^2$    | $2n-1$ / $n$                             |
| 矩阵–向量乘 | $O(n^2)$ | $O(n\\log n)$（FFT）                       |
| 解方程组   | $O(n^3)$ | $O(n^2)$（Levinson），$O(n\\log n)$（循环，FFT） |
| 求逆     | $O(n^3)$ | $O(n^2)$                                 |

表中比较稠密矩阵与两类矩阵在存储与运算上的复杂度。结论：利用结构后复杂度大幅下降。循环矩阵的逆、乘积、和仍是循环矩阵，它们构成可交换的代数。

## 应用

  - **快速卷积**：把长卷积变成 FFT，快速处理音频、图像
  - **卷积层**：卷积层的权重矩阵是（块）Toeplitz 矩阵，权重共享，参数量远小于全连接层
  - **平稳随机过程**：自协方差矩阵 Toeplitz；谱密度即其特征值的极限（见
    [随机过程初步](0067_概率论_随机过程初步.md)）
  - **线性预测与 AR 模型**：Yule–Walker 方程是 Toeplitz 方程组，用 Levinson–Durbin 递推求解
  - **S4 / 状态空间模型、FFT 卷积**：长序列建模里的循环/Toeplitz 结构

## Reference

  - Gray, R. M., *Toeplitz and Circulant Matrices: A Review*
  - [Toeplitz matrix -
    Wikipedia](https://en.wikipedia.org/wiki/Toeplitz_matrix)
  - [Circulant matrix -
    Wikipedia](https://en.wikipedia.org/wiki/Circulant_matrix)
