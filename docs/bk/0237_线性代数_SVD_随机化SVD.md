-----

| Title     | 线性代数 SVD 随机化SVD                                     |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:10:42Z`                              |
| Updated @ | `2026-12-17T01:26:02Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/237) |

-----

# 随机化 SVD

对很大的矩阵，完整 SVD 的 $O(mn\\min(m,n))$ 代价太高。随机化 SVD
先用随机投影把矩阵压缩到一个小的子空间，再在小矩阵上做精确
SVD，用 $O(mnk)$ 的代价得到前 $k$ 个奇异三元组的高精度近似。SVD 见 [SVD](0012_线性代数_SVD.md)。

## 基本思想

只需要前 $k\\ll\\min(m,n)$ 个奇异值时，$A$ 的列空间几乎被一个低维子空间 $\\mathrm{range}(Q)$
包含。用随机向量“探测” $A$ 的值域：

1.  抽取高斯随机矩阵 $\\Omega\\in\\mathbb{R}^{n\\times(k+p)}$
2.  计算草图（sketch）$Y=A\\Omega$，对 $Y$ 做 QR 分解得到正交基 $Q$（见 [QR
    分解](0130_线性代数_Matrix_矩阵分解_QR分解.md)）
3.  投影到小矩阵 $B=Q^\\top A\\in\\mathbb{R}^{(k+p)\\times n}$
4.  对小矩阵做 SVD：$B=\\tilde U\\Sigma V^\\top$，得 $A\\approx(Q\\tilde
    U)\\Sigma V^\\top$

其中 $p$ 是过采样参数（常取 5 到 10），$Q$ 的列标准正交，满足 $A\\approx QQ^\\top A$。

## 算法与误差

``` mermaid
flowchart LR
    A["A (m×n)"] --> Y["Y = AΩ (m×(k+p))"]
    O["随机 Ω (n×(k+p))"] --> Y
    Y --> Q["QR 得 Q"]
    Q --> B["B = QᵀA ((k+p)×n)"]
    B --> S["小 SVD: B = ŨΣVᵀ"]
    S --> R["U = QŨ"]
```

图中：左侧是输入矩阵与随机矩阵，中间用 $A\\Omega$ 捕获列空间并正交化，右侧在压缩后的小矩阵上做 SVD
并还原左奇异向量。只有第一步与第三步触及大矩阵，各需一次（或少数几次）矩阵乘法。

期望误差界（Halko–Martinsson–Tropp）：

$$ \\mathbb{E}\\lVert A-QQ^\\top
A\\rVert\_2\\le\\Bigl(1+\\sqrt{\\tfrac{k}{p-1}}\\Bigr)\\sigma\_{k+1}+\\frac{e\\sqrt{k+p}}{p}\\Bigl(\\sum\_{j\>k}\\sigma\_j^2\\Bigr)^{1/2}
$$

其中 $\\sigma\_j$ 是 $A$ 的第 $j$ 个奇异值。右边仅比最优误差
$\\sigma\_{k+1}$（Eckart–Young，见 [低秩近似
Eckart-Young](0236_线性代数_Matrix_矩阵分解_低秩近似Eckart_Young.md)）大一个小因子。

## 幂迭代增强

当奇异值衰减缓慢时，草图被尾部奇异值污染。做 $q$ 次幂迭代：

$$ Y=(AA^\\top)^qA\\Omega $$

其中 $q=1\\sim3$。这使奇异值衰减为 $\\sigma\_i^{2q+1}$，精度显著提高；实现时每次乘法后重新 QR
以防数值不稳定（见 [幂迭代](0232_线性代数_特征值与特征向量_幂迭代.md)）。

## 复杂度

| 方法            | 时间                         | 说明                        |
| ------------- | -------------------------- | ------------------------- |
| 完整 SVD        | $O(mn\\min(m,n))$          | 精确，全部奇异三元组                |
| Lanczos / 迭代法 | $O(mnk\\cdot\\text{iter})$ | 串行迭代，需多次访问 $A$            |
| 随机化 SVD       | $O(mn(k+p))$               | 矩阵乘法为主，易并行，只需 1 到数次遍历 $A$ |

表中比较三种方法的时间复杂度，$k$ 是目标秩。结论：随机化 SVD 的主要运算是矩阵乘法，非常适合 GPU，也适合 $A$ 放不进内存的情形。

## 应用

  - 大规模 PCA、潜在语义分析、推荐系统（见 [PCA](0046_线性代数_PCA.md)）
  - 神经网络低秩压缩（见 [低秩近似
    Eckart-Young](0236_线性代数_Matrix_矩阵分解_低秩近似Eckart_Young.md)）
  - 核方法中的 Nyström 近似、随机特征（见 [随机投影](0242_线性代数_PCA_随机投影.md)）
  - 计算机视觉中的背景建模（鲁棒 PCA）

## Reference

  - Halko, Martinsson & Tropp (2011). Finding Structure with Randomness
  - [Randomized SVD -
    scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.utils.extmath.randomized_svd.html)
