---
Title | 数理统计 重采样与非参数方法 Bootstrap置信区间
-- | --
Created @ | `2026-12-16T10:32:30Z`
Updated @| `2026-12-16T10:32:30Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/math/issues/302)

---
# Bootstrap 置信区间

Bootstrap 通过对观测样本**有放回地重复抽样**来模拟抽样过程，用重抽样得到的统计量分布估计真实抽样分布，进而构造置信区间。它不要求知道统计量的理论分布，适用于中位数、相关系数、模型指标等难以推导公式的统计量。重采样概述见 [重采样与非参数方法](0075_数理统计_重采样与非参数方法.md)，经验分布见 [经验分布](0286_数理统计_抽样与统计量_经验分布.md)。

## 基本思想

真实总体分布 $F$ 未知，用经验分布 $\hat F_n$ 代替：从 $\hat F_n$ 抽样就是从原始样本中**有放回**抽 $n$ 个点。设统计量 $\hat\theta=T(X_1,\dots,X_n)$：

1. 重复 $B$ 次（如 $B=2000$）：有放回抽取 $n$ 个，得到 Bootstrap 样本 $X^{*b}$，计算 $\hat\theta^{*b}=T(X^{*b})$
2. 用 $\{\hat\theta^{*1},\dots,\hat\theta^{*B}\}$ 近似 $\hat\theta$ 的抽样分布

“Bootstrap 世界”对应关系：$\hat F_n$ 之于 $\hat\theta^*$，如同 $F$ 之于 $\hat\theta$。

## 标准误与偏差

$$
\widehat{\mathrm{SE}}_{\mathrm{boot}}=\sqrt{\frac1{B-1}\sum_{b=1}^B\bigl(\hat\theta^{*b}-\bar\theta^*\bigr)^2},\qquad\widehat{\mathrm{Bias}}_{\mathrm{boot}}=\bar\theta^*-\hat\theta
$$

其中 $\bar\theta^*=\frac1B\sum_b\hat\theta^{*b}$ 是重抽样统计量的均值（见 [偏差与方差](0289_数理统计_点估计_偏差与方差.md)）。

## 常用的置信区间

| 方法 | $1-\alpha$ 区间 | 特点 |
| --- | --- | --- |
| 正态区间 | $\hat\theta\pm z_{1-\alpha/2}\,\widehat{\mathrm{SE}}$ | 简单，要求抽样分布近似正态 |
| 百分位法 | $\bigl[\hat\theta^*_{\alpha/2},\ \hat\theta^*_{1-\alpha/2}\bigr]$ | 直接取 Bootstrap 分布的分位数，无需正态；变换保持不变 |
| 基本（枢轴）法 | $\bigl[2\hat\theta-\hat\theta^*_{1-\alpha/2},\ 2\hat\theta-\hat\theta^*_{\alpha/2}\bigr]$ | 基于 $\hat\theta^*-\hat\theta$ 近似 $\hat\theta-\theta$ |
| BCa | 偏差校正加加速 | 二阶精确，推荐，计算稍复杂 |
| Bootstrap-$t$ | 用学生化统计量的分位数 | 精度高，需要每次内部估计标准误 |

表中依次为方法、置信区间与特点，其中 $\hat\theta^*_{q}$ 表示 Bootstrap 分布的 $q$ 分位数，$z$ 是标准正态分位数。结论：先用百分位法快速得到区间；偏斜或有偏时用 BCa。

## 例子

样本 $\{3,5,6,8,10,12,15\}$ 的中位数 $=8$。中位数没有简单的标准误公式。取 $B=5000$ 个 Bootstrap 样本，计算各自的中位数，得到 2.5% 与 97.5% 分位数，比如 $[5,12]$，即中位数的 95% 百分位 Bootstrap 区间。

## 何时有效，何时无效

- 要求样本代表总体，统计量“光滑”（均值、相关、回归系数、分位数等通常没问题）
- **无效情形**：极值统计量（如最大值，$\max X^*=\max X$ 概率 $1-(1-1/n)^n\approx0.63$）、重尾分布且无限方差、样本量极小、依赖/时间序列数据（需块 Bootstrap）
- 对相关数据：块 Bootstrap（对时间块重采样，见 [平稳性与自相关](0282_概率论_随机过程初步_平稳性与自相关.md)）；回归中可重采样残差或配对（样本）
- 小样本时覆盖率常低于名义水平（略偏窄）

## 与理论的联系

对光滑函数的统计量，Bootstrap 的一致性由经验分布收敛（Glivenko–Cantelli）与泛函的可微性得到；百分位法精度 $O(n^{-1/2})$，BCa 与 Bootstrap-$t$ 达到 $O(n^{-1})$（见 [大数定律与中心极限定理](0066_概率论_大数定律与中心极限定理.md)、[收敛的几种方式](0272_概率论_大数定律与中心极限定理_收敛的几种方式.md)）。

## 实践

- $B$：标准误 $\ge200$，置信区间 $\ge2000$ 到 10000
- 并行计算，各次重抽样独立
- 可检验：模型性能指标（AUC、$F_1$）的置信区间，比较两个模型时重采样测试集（见 [评价指标 Precision Recall AUC](0310_数理统计_评价指标.md)）
- Bagging（装袋）：对 Bootstrap 样本分别训练模型并平均，降低方差；随机森林的基础

## 应用

- 复杂统计量的不确定性量化：中位数、分位数、相关系数、$R^2$、生存曲线
- 机器学习：模型评估的置信区间、特征重要性的稳定性
- 假设检验的置换/Bootstrap 版本（见 [假设检验](0072_数理统计_假设检验.md)）

## Reference

- Efron & Tibshirani, *An Introduction to the Bootstrap*
- Efron (1979). Bootstrap Methods: Another Look at the Jackknife
- [Bootstrapping (statistics) - Wikipedia](https://en.wikipedia.org/wiki/Bootstrapping_(statistics))

