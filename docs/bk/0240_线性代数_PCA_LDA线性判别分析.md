-----

| Title     | 线性代数 PCA LDA线性判别分析                                  |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:10:51Z`                              |
| Updated @ | `2026-12-16T10:10:51Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/240) |

-----

# LDA 线性判别分析

线性判别分析（Linear Discriminant Analysis,
LDA）是一种有监督的降维与分类方法：寻找一个投影方向，使不同类别的数据投影后尽量分开（类间距离大）、同类数据尽量聚拢（类内距离小）。与无监督的
PCA 对比，LDA 利用了标签。PCA 见 [PCA](0046_线性代数_PCA.md)。

## 目标：Fisher 准则

二分类时，找投影方向 $\\mathbf{w}$，使

$$ J(\\mathbf{w})=\\frac{\\mathbf{w}^\\top
S\_B,\\mathbf{w}}{\\mathbf{w}^\\top S\_W,\\mathbf{w}} $$

最大。其中：

  - $S\_W=\\sum\_{c}\\sum\_{\\mathbf{x}\\in
    C\_c}(\\mathbf{x}-\\boldsymbol\\mu\_c)(\\mathbf{x}-\\boldsymbol\\mu\_c)^\\top$：类内散度矩阵，$\\boldsymbol\\mu\_c$
    为第 $c$ 类均值
  - $S\_B=\\sum\_cN\_c(\\boldsymbol\\mu\_c-\\boldsymbol\\mu)(\\boldsymbol\\mu\_c-\\boldsymbol\\mu)^\\top$：类间散度矩阵，$\\boldsymbol\\mu$
    为总均值，$N\_c$ 为第 $c$ 类样本数
  - 分子衡量投影后各类均值被分开的程度，分母衡量类内的离散程度

这是广义瑞利商，见 [瑞利商](0231_线性代数_特征值与特征向量_瑞利商.md)。

## 求解

最大化 $J$ 等价于求解广义特征值问题：

$$
S\_B,\\mathbf{w}=\\lambda,S\_W,\\mathbf{w}\\quad\\Longleftrightarrow\\quad
S\_W^{-1}S\_B,\\mathbf{w}=\\lambda\\mathbf{w} $$

其中 $\\lambda$ 是广义特征值，最优的 $\\mathbf{w}$ 是 $S\_W^{-1}S\_B$
最大特征值对应的特征向量。二分类时有闭式解：

$$ \\mathbf{w}\\propto
S\_W^{-1}(\\boldsymbol\\mu\_1-\\boldsymbol\\mu\_2) $$

其中 $\\boldsymbol\\mu\_1,\\boldsymbol\\mu\_2$ 是两类均值。多分类（$C$ 类）时 $S\_B$
的秩至多 $C-1$，所以最多得到 $C-1$ 个有效判别方向（见
[特征值与特征向量](0036_线性代数_特征值与特征向量.md)）。

## 作为分类器的 LDA

假设各类服从同协方差的高斯分布
$\\mathcal{N}(\\boldsymbol\\mu\_c,\\Sigma)$，由贝叶斯规则得到线性判别函数：

$$
\\delta\_c(\\mathbf{x})=\\mathbf{x}^\\top\\Sigma^{-1}\\boldsymbol\\mu\_c-\\tfrac12\\boldsymbol\\mu\_c^\\top\\Sigma^{-1}\\boldsymbol\\mu\_c+\\ln\\pi\_c
$$

其中 $\\pi\_c$ 是先验概率。预测类别
$\\arg\\max\_c\\delta\_c(\\mathbf{x})$，决策边界是线性的（见
[条件概率与贝叶斯](0061_概率论_条件概率与贝叶斯.md)、[高斯分布](0005_概率论_常见分布_高斯分布进阶.md)）。若各类协方差不同，则变为二次判别分析（QDA）。

## 与 PCA 对比

| 方面   | PCA          | LDA         |
| ---- | ------------ | ----------- |
| 监督   | 无监督          | 有监督（需要标签）   |
| 目标   | 最大化投影方差      | 最大化类间/类内散度比 |
| 最多维数 | $\\min(n,d)$ | $C-1$       |
| 适用   | 压缩、去噪        | 分类的特征提取     |

表中比较两种方法的监督性、目标、可得到的最大维数与适用场景。结论：当类别信息主要在低方差方向上时，PCA 会丢失判别信息，LDA 更合适。

## 实用问题

  - **小样本问题**：样本数少于维数时 $S\_W$ 奇异，要先用 PCA 降维，或做收缩正则 $S\_W+\\gamma I$（见
    [特殊矩阵](0221_线性代数_Matrix_特殊矩阵.md)）
  - 假设类别近似高斯、同协方差、线性可分，违反时效果下降
  - 对异常值敏感

## 应用

  - 人脸识别（Fisherfaces）、文本分类、医学诊断
  - 作为可视化降维：把高维数据投影到 $C-1$ 维
  - 语音识别中的说话人区分（PLDA）

## Reference

  - Fisher, R. A. (1936). The use of multiple measurements in taxonomic
    problems
  - Hastie, Tibshirani & Friedman, *The Elements of Statistical
    Learning*, Section 4.3
  - [Linear discriminant analysis -
    Wikipedia](https://en.wikipedia.org/wiki/Linear_discriminant_analysis)
