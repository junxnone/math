-----

| Title     | 数值计算 误差与浮点数 Kahan求和                                 |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T11:03:26Z`                              |
| Updated @ | `2026-12-17T01:42:10Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/359) |

-----

# Kahan 求和

对一长串浮点数求和，朴素的逐个累加会因为“大数吞没小数”积累大量舍入误差。Kahan
补偿求和用一个额外的变量**记录每步丢失的低位**，下一步再补回去，使总误差几乎与项数无关。浮点误差基础见
[误差与浮点数](0107_数值计算_误差与浮点数.md)，相关现象见 [灾难性抵消](0358_数值计算_误差与浮点数_灾难性抵消.md)。

## 朴素求和的误差

$S\_n=\\sum\_{i=1}^nx\_i$，每次加法
$\\mathrm{fl}(a+b)=(a+b)(1+\\delta)$，$\\lvert\\delta\\rvert\\le
u$（机器精度）。逐个累加的误差界：

$$ \\lvert\\hat S\_n-S\_n\\rvert\\le(n-1),u\\sum\_{i=1}^n\\lvert
x\_i\\rvert+O(u^2) $$

其中 $\\hat S\_n$ 是计算值。误差随项数 $n$ **线性增长**（最坏情形；随机舍入下约 $\\sqrt n$
增长）。当部分和远大于新加项时（如累加 $10^7$ 个
$10^{-8}$），小项被完全吞没：$1+10^{-17}=1$。

## Kahan 算法

维护运行和 $s$ 与补偿量 $c$（记录“丢失的低位”）：

``` text
s = 0; c = 0
for x in xs:
    y = x - c          # 先把上一步丢失的部分补回
    t = s + y          # 新的和（低位可能被舍入）
    c = (t - s) - y    # 恢复 t 中实际加进去的 y，与 y 的差就是丢失的部分
    s = t
```

其中 $c$ 是被舍入掉的误差（取负）。分析：$(t-s)$ 是实际加进 $s$ 的量（**对高位部分精确**），减去 $y$ 得到 $y$
的低位损失（带符号）；下一轮从 $x$ 中减去它。**重要**：编译器的激进优化（`-ffast-math`、重结合）会把
$(t-s)-y$ 化简为 0，使算法失效，需禁用这类优化。

## 误差界

$$ \\lvert\\hat
S\_n-S\_n\\rvert\\le\\bigl(2u+O(nu^2)\\bigr)\\sum\_{i=1}^n\\lvert
x\_i\\rvert $$

其中误差界的主项 $2u$ **与 $n$ 无关**（只要 $nu\\ll1$）。精度相当于用约两倍精度累加，代价是每步 4 次浮点运算（朴素
1 次）。

## 例子

累加 $10^7$ 个 $0.1$（单精度）：真值 $10^6$。朴素求和结果约 $1,087,937$（误差 $8.8%$，因 $0.1$
的二进制表示不精确且累积 $S$ 变大后每次丢位）；Kahan 求和结果 $10^6$ 附近，误差在 $10^{-7}$ 相对量级。

## 其他求和策略

| 方法                                           | 误差界                 | 代价            | 备注                                      |
| -------------------------------------------- | ------------------- | ------------- | --------------------------------------- |
| 朴素                                           | $O(nu)$             | $n$ 次加法       | 最快                                      |
| **成对（pairwise，递归二分）求和**                      | $O(u\\log n)$       | $n$ 次加法       | NumPy `sum` 采用；易并行；无需额外变量               |
| 排序后从小到大求和                                    | 较好                  | $O(n\\log n)$ | 同号时有效                                   |
| Kahan 补偿                                     | $O(u)$（与 $n$ 无关）    | $4n$ 次        | 需防止编译器优化                                |
| Neumaier / Kahan–Babuška                     | 同 Kahan，且处理新项比和大的情形 | 略多            | 更稳健                                     |
| 双倍精度累加器（double-double、`float128`）            | 极高                  | 慢             | 参考解                                     |
| 精确求和（Shewchuk、ExactSum，累加器 superaccumulator） | 正确舍入                | 较慢            | 可复现，见 [浮点结果的确定性](0381_数值计算_浮点结果的确定性.md) |

表中依次为方法、误差界、代价与备注。结论：成对求和几乎免费且足够好；需要极高精度或可复现时用 Neumaier/精确累加器。

## 在机器学习中的意义

  - **混合精度训练**：FP16/BF16 下累加长序列（如损失、梯度、BatchNorm 统计）会严重吞没小项，累加器必须用
    FP32（Tensor Core 也用 FP32 累加）
  - **大批量与长序列的求和**：softmax 分母、LayerNorm 的均值方差、注意力的归一化（见 [数值稳定的 softmax 与
    log-sum-exp](0360_数值计算_误差与浮点数_数值稳定的softmax与log_sum_exp.md)）
  - **分布式训练**：all-reduce 的求和顺序不同，浮点结果不同（见 [并行归约](0380_数值计算_并行归约.md)）
  - 优化器中 $\\theta\\leftarrow\\theta-\\eta g$：当 $\\eta
    g\\ll\\theta$，更新被吞没；Kahan 式补偿的优化器（如 Kahan-summation
    AdamW）在 BF16 权重上被用来恢复精度

## 应用

  - 科学计算中的大规模累加（统计、积分、有限元装配）、金融累计金额
  - 求和基准测试、数值库（Python `math.fsum` 精确求和，Julia `sum` 用成对求和）
  - 计算机图形学中的累积误差抑制

## Reference

  - Kahan, W. (1965). Further remarks on reducing truncation errors
  - Higham, *Accuracy and Stability of Numerical Algorithms*, Chapter 4
  - [Kahan summation algorithm -
    Wikipedia](https://en.wikipedia.org/wiki/Kahan_summation_algorithm)
