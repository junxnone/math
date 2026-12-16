-----

| Title     | 信号与傅里叶变换 连续傅里叶变换 Parseval定理                         |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:02:36Z`                              |
| Updated @ | `2026-12-16T11:02:36Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/343) |

-----

# Parseval 定理

Parseval
定理表明：傅里叶变换保持信号的**能量**——时域中的总能量等于频域中的总能量。它使“能量在各频率上的分布”有了明确的意义，是功率谱、滤波、压缩与采样分析的基础。傅里叶变换见
[连续傅里叶变换](0101_信号与傅里叶变换_连续傅里叶变换.md)。

## 连续时间（傅里叶变换）

$$ \\int\_{-\\infty}^{\\infty}\\lvert
f(t)\\rvert^2,dt=\\frac1{2\\pi}\\int\_{-\\infty}^{\\infty}\\lvert
F(\\omega)\\rvert^2,d\\omega=\\int\_{-\\infty}^\\infty\\lvert\\hat
f(\\nu)\\rvert^2,d\\nu $$

其中 $F(\\omega)=\\int f(t)e^{-i\\omega t}dt$，$\\omega$ 是角频率；右边最后一项用频率
$\\nu=\\omega/2\\pi$ 的约定（此时无 $2\\pi$ 因子）。$\\lvert F(\\omega)\\rvert^2$
称为**能量谱密度**：单位频带内的能量。更一般的内积形式：

$$ \\int f(t)\\overline{g(t)},dt=\\frac1{2\\pi}\\int
F(\\omega)\\overline{G(\\omega)},d\\omega $$

其中 $\\overline g$ 是复共轭，表明傅里叶变换（乘以 $\\frac1{\\sqrt{2\\pi}}$）是 $L^2$
空间上的**酉算子**：保持内积与范数。

## 周期信号（傅里叶级数）

周期 $T$ 的信号，傅里叶系数 $c\_n$（$f(t)=\\sum
c\_ne^{in\\omega\_0t}$，$\\omega\_0=2\\pi/T$）：

$$ \\frac1T\\int\_0^T\\lvert
f(t)\\rvert^2,dt=\\sum\_{n=-\\infty}^{\\infty}\\lvert c\_n\\rvert^2 $$

其中左边是一个周期内的平均功率，右边是各次谐波功率之和：总功率 = 直流分量功率 + 各谐波功率（见
[傅里叶级数](0197_微积分_级数_傅里叶级数.md)）。实函数展开
$f=\\frac{a\_0}2+\\sum(a\_n\\cos+b\_n\\sin)$ 时，$\\frac1T\\int
f^2=\\frac{a\_0^2}4+\\frac12\\sum(a\_n^2+b\_n^2)$。

## 离散情形（DFT）

$N$ 点序列 $x\[n\]$，$X\[k\]=\\sum\_nx\[n\]e^{-2\\pi ikn/N}$：

$$ \\sum\_{n=0}^{N-1}\\lvert
x\[n\]\\rvert^2=\\frac1N\\sum\_{k=0}^{N-1}\\lvert X\[k\]\\rvert^2 $$

其中 $\\frac1N$ 来自 DFT 的约定（若使用酉归一化 $\\frac1{\\sqrt N}$，则两边相等，见 [DFT 与
FFT](0102_信号与傅里叶变换_离散傅里叶变换与FFT.md)）。这个等式可用于检验 FFT 实现的正确性。

## 证明思路

利用 $\\lvert f\\rvert^2=f\\overline f$ 与卷积定理的对偶形式：$\\int f\\bar g,dt$ 是
$f$ 与 $g(-t)$ 共轭卷积在 0 点的值，即自相关 $(f\\star g)(0)$，再用 $\\mathcal{F}{f\\star
g}=\\overline FG$ 逆变换在 0 点取值（见
[互相关](0340_信号与傅里叶变换_信号与线性系统_互相关.md)、[卷积定理](0342_信号与傅里叶变换_连续傅里叶变换_卷积定理.md)）。

## 例子

矩形脉冲 $f(t)=1$（$\\lvert
t\\rvert\\le\\frac12$），$F(\\omega)=\\frac{\\sin(\\omega/2)}{\\omega/2}=\\mathrm{sinc}$。时域能量
$=1$，所以
$\\frac1{2\\pi}\\int\\bigl(\\frac{\\sin(\\omega/2)}{\\omega/2}\\bigr)^2d\\omega=1$。这给出著名积分
$\\int\_{-\\infty}^\\infty\\frac{\\sin^2x}{x^2}dx=\\pi$。又如
$f(t)=e^{-a\\lvert t\\rvert}$：$\\int
f^2=\\frac1a$，$F=\\frac{2a}{a^2+\\omega^2}$，可用频域积分验证（见
[反常积分](0193_微积分_积分_反常积分.md)）。

## 含义与推论

  - **能量分布**：把 $\\lvert F(\\omega)\\rvert^2$
    在频带上积分，得到该频带的能量，用于滤波器设计、带宽定义（如
    99% 能量带宽）
  - **压缩**：若少数系数含有绝大部分能量（能量压缩），丢弃其余系数产生的误差平方 $=$ 被丢弃系数的能量，这是 JPEG/DCT
    压缩与 PCA 截断的误差公式（见
    [DCT](0345_信号与傅里叶变换_离散傅里叶变换与FFT_DCT.md)、[低秩近似
    Eckart-Young](0236_线性代数_Matrix_矩阵分解_低秩近似Eckart-Young.md)）
  - **测不准**：时间–频率的能量不能同时集中（Heisenberg–Gabor 不等式），由 Parseval 与导数性质导出
  - **随机信号**：平稳过程的功率 $\\gamma(0)=\\int S(f)df$ 是 Parseval 的统计版本（见
    [功率谱密度](0284_概率论_随机过程初步_功率谱密度.md)）
  - 对神经网络：正交/酉变换保持范数，用于保持梯度范数的设计（酉 RNN）；傅里叶特征分析频率偏置（见 [Frobenius
    范数与谱范数](0243_线性代数_Matrix_范数与条件数_Frobenius范数与谱范数.md)）

## 推广

  - 对任意标准正交基 ${e\_n}$：$\\lVert f\\rVert^2=\\sum\\lvert\\langle
    f,e\_n\\rangle\\rvert^2$（Bessel 等式，**完备**基才取等，见
    [泛函分析初步](0211_微积分_泛函分析初步.md)、[格拉姆-施密特正交化](0219_线性代数_向量空间_格拉姆-施密特正交化.md)）
  - 小波变换也有能量守恒（见 [短时傅里叶与小波](0105_信号与傅里叶变换_短时傅里叶与小波.md)）

## Reference

  - Stein & Shakarchi, *Fourier Analysis*, Chapter 3
  - [Parseval's theorem -
    Wikipedia](https://en.wikipedia.org/wiki/Parseval%27s_theorem)
  - [Plancherel theorem -
    Wikipedia](https://en.wikipedia.org/wiki/Plancherel_theorem)
