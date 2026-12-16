-----

| Title     | 概率论 随机过程初步 AR-MA-ARIMA                              |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:23:26Z`                              |
| Updated @ | `2026-12-16T10:23:26Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/283) |

-----

# AR MA ARIMA

AR、MA、ARMA、ARIMA
是线性时间序列预测的经典模型族：用过去的值（自回归，AR）和过去的噪声（移动平均，MA）线性地解释当前值，再用差分处理非平稳。它们简洁、可解释，至今仍是时序预测的强基线。平稳性与自相关见
[平稳性与自相关](0282_概率论_随机过程初步_平稳性与自相关.md)。

## 滞后算子

记 $B$ 为后移（滞后）算子：$BX\_t=X\_{t-1}$。后文用多项式
$\\phi(B)=1-\\phi\_1B-\\cdots-\\phi\_pB^p$，$\\theta(B)=1+\\theta\_1B+\\cdots+\\theta\_qB^q$
写模型。

## AR($p$) 模型

$$ X\_t=c+\\phi\_1X\_{t-1}+\\cdots+\\phi\_pX\_{t-p}+\\varepsilon\_t\\
\\Longleftrightarrow\\ \\phi(B)X\_t=c+\\varepsilon\_t $$

其中 $\\phi\_i$ 是自回归系数，$\\varepsilon\_t\\sim\\mathrm{WN}(0,\\sigma^2)$
是白噪声（互不相关、均值 0）。**平稳条件**：特征多项式 $\\phi(z)=0$ 的所有根在单位圆外。性质：ACF
拖尾（指数衰减或衰减振荡），PACF 在滞后 $p$ 后截尾。系数可由 Yule–Walker 方程估计：

$$
\\begin{pmatrix}\\gamma(0)&\\gamma(1)&\\cdots\\\\gamma(1)&\\gamma(0)&\\cdots\\\\vdots&&\\ddots\\end{pmatrix}\\begin{pmatrix}\\phi\_1\\\\vdots\\\\phi\_p\\end{pmatrix}=\\begin{pmatrix}\\gamma(1)\\\\vdots\\\\gamma(p)\\end{pmatrix}
$$

其中左边是自协方差构成的 Toeplitz 矩阵（见 [Toeplitz
与循环矩阵](0255_线性代数_Matrix_Toeplitz与循环矩阵.md)）。

## MA($q$) 模型

$$
X\_t=\\mu+\\varepsilon\_t+\\theta\_1\\varepsilon\_{t-1}+\\cdots+\\theta\_q\\varepsilon\_{t-q}\\
\\Longleftrightarrow\\ X\_t=\\mu+\\theta(B)\\varepsilon\_t $$

其中 $\\theta\_j$ 是移动平均系数，$\\mu$ 是均值。MA 过程总是平稳的；ACF 在滞后 $q$ 后截尾（$X\_t$ 与
$X\_{t+h}$ 在 $h\>q$ 时不共享噪声），PACF 拖尾。**可逆性**条件：$\\theta(z)=0$
的根在单位圆外，才能用过去的观测表示当前噪声。

## ARMA 与 ARIMA

$$
\\phi(B),X\_t=c+\\theta(B),\\varepsilon\_t\\quad(\\text{ARMA}(p,q)),\\qquad\\phi(B)(1-B)^dX\_t=c+\\theta(B),\\varepsilon\_t\\quad(\\text{ARIMA}(p,d,q))
$$

其中 $d$ 是差分阶数，$(1-B)^d$ 表示 $d$ 次差分，使序列平稳后再建 ARMA。季节性版本
SARIMA$(p,d,q)(P,D,Q)\_s$ 再加上周期为 $s$ 的季节差分与季节 AR/MA 项。

## 模型识别（Box–Jenkins）

| ACF 形态     | PACF 形态    | 建议模型        |
| ---------- | ---------- | ----------- |
| 拖尾         | 滞后 $p$ 后截尾 | AR($p$)     |
| 滞后 $q$ 后截尾 | 拖尾         | MA($q$)     |
| 拖尾         | 拖尾         | ARMA($p,q$) |
| 缓慢衰减       | —          | 先差分         |

表中依次为 ACF、PACF 的形态与对应模型。流程：(1) 平稳化（差分）→ (2) 看 ACF/PACF 初选阶数 → (3) 估计参数 →
(4) 检验残差是否为白噪声 → (5) 预测。用信息准则 AIC、BIC 在候选阶数间选择。

## 估计与预测

  - **估计**：Yule–Walker（AR）、条件/精确极大似然（用卡尔曼滤波计算似然，见
    [卡尔曼滤波](0147_信号与傅里叶变换_滤波器_卡尔曼滤波.md)）、最小二乘；MA
    部分涉及隐变量，要用非线性优化或 EM（见 [点估计](0070_数理统计_点估计.md)）
  - **预测**：$\\hat X\_{t+h\\mid t}$ 为条件期望（见
    [条件期望](0268_概率论_期望方差与矩_条件期望.md)）。AR(1)
    的 $h$ 步预测 $\\phi^hX\_t$，随 $h$ 指数回归均值，预测方差增大到无条件方差
    $\\frac{\\sigma^2}{1-\\phi^2}$；ARIMA 的预测区间随 $h$ 持续变宽

## 例子

AR(1)
$X\_t=0.8X\_{t-1}+\\varepsilon\_t$：$\\rho(h)=0.8^h$，$\\mathrm{Var}(X\_t)=\\frac{\\sigma^2}{1-0.64}\\approx2.78\\sigma^2$；一步预测
$0.8X\_t$，残差方差 $\\sigma^2$；ACF 依次为 $0.8,0.64,0.51,\\dots$，PACF 在滞后 1 后为
0。

## 局限与扩展

  - 只刻画线性、平稳（差分后）的结构，对非线性、突变、多变量联动不足
  - 扩展：向量自回归
    VAR、GARCH（波动率聚集）、状态空间模型与结构时间序列、Prophet、以及深度学习方法（LSTM、Transformer）
  - 在数据量少、需要可解释性或作为基线时，ARIMA 仍然很有竞争力

## 应用

  - 需求/销量/流量预测、经济指标（GDP、通胀）预测
  - 信号处理：线性预测编码（LPC）本质是 AR 模型，语音编码常用
  - 异常检测：残差显著偏离

## Reference

  - Box & Jenkins, *Time Series Analysis: Forecasting and Control*
  - Hyndman & Athanasopoulos, *Forecasting: Principles and Practice*
    (otexts.com/fpp3)
  - [Autoregressive integrated moving average -
    Wikipedia](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average)
