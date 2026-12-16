-----

| Title     | 线性代数 Vector 余弦相似度                                   |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:02:26Z`                              |
| Updated @ | `2026-12-16T10:02:26Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/213) |

-----

# 余弦相似度

余弦相似度用两个向量夹角的余弦来衡量它们方向上的相似程度，忽略长度。它是文本检索、推荐系统与向量搜索中最常用的相似度。内积与夹角的定义见
[内积与夹角](0212_线性代数_Vector_内积与夹角.md)。

## 定义

$$
\\cos\_\\mathrm{sim}(\\mathbf{a},\\mathbf{b})=\\frac{\\mathbf{a}^\\top\\mathbf{b}}{\\lVert\\mathbf{a}\\rVert,\\lVert\\mathbf{b}\\rVert}=\\frac{\\sum\_ia\_ib\_i}{\\sqrt{\\sum\_ia\_i^2}\\sqrt{\\sum\_ib\_i^2}}
$$

其中：

  - $\\mathbf{a},\\mathbf{b}$：非零向量（如词频向量、嵌入向量）
  - 取值范围 $\[-1,1\]$：$1$ 方向相同，$0$ 正交（无关），$-1$ 方向相反
  - 对非负特征（如词频）取值在 $\[0,1\]$

## 与距离的关系

对归一化向量（$\\lVert\\mathbf{a}\\rVert=\\lVert\\mathbf{b}\\rVert=1$）：

$$
\\lVert\\mathbf{a}-\\mathbf{b}\\rVert^2=2-2\\cos\_\\mathrm{sim}(\\mathbf{a},\\mathbf{b})
$$

其中左边是欧氏距离的平方。所以对单位向量，余弦相似度越大等价于欧氏距离越小，最近邻排序完全一致。余弦距离
$1-\\cos\_\\mathrm{sim}$ 不满足三角不等式，不是严格的度量，角度 $\\arccos(\\cdot)$ 则是。

## 例子

文档向量（词表为 \[机器, 学习, 苹果\]）：

| 文档  | 机器 | 学习 | 苹果 |
| --- | -- | -- | -- |
| $A$ | 3  | 3  | 0  |
| $B$ | 1  | 1  | 0  |
| $C$ | 0  | 1  | 3  |

表中为词频。$\\cos(A,B)=\\frac{6}{\\sqrt{18}\\sqrt2}=1$（长度不同、方向相同，内容相同）；$\\cos(A,C)=\\frac{3}{\\sqrt{18}\\sqrt{10}}\\approx0.22$。欧氏距离会因为文档长短不同而误判，余弦相似度对长度不敏感。

## 优缺点

  - **优点**：与向量长度无关；稀疏向量上高效，只需非零项；取值有界，容易解释
  - **缺点**：忽略长度信息（有时长度有意义，如点击次数）；没有中心化时，评分类数据被用户打分习惯影响，改用中心化后的余弦即皮尔逊相关系数（见
    [相关性分析](0162_数理统计_相关性分析.md)）
  - **高维现象**：随机高维向量的余弦趋近于 0，区分度下降（维数灾难）

## 实现要点

  - 先对向量做 $L^2$ 归一化，之后相似度变成内积，可以用矩阵乘法批量计算：$S=\\hat A\\hat B^\\top$
  - 向量检索（FAISS、HNSW）通常用归一化 + 内积
  - 数值稳定：分母加小量 $\\varepsilon$，避免零向量除零

## 应用

  - 文本：TF-IDF 向量的文档相似度；词嵌入的语义相似度
  - 推荐系统：用户/物品向量相似度（协同过滤）
  - 检索增强生成（RAG）中的向量召回；对比学习（CLIP、SimCSE）以余弦相似度为打分
  - 人脸识别：特征向量的角度（ArcFace 等在角度空间做间隔）

## Reference

  - Manning et al., *Introduction to Information Retrieval*, Chapter 6
  - [Cosine similarity -
    Wikipedia](https://en.wikipedia.org/wiki/Cosine_similarity)
