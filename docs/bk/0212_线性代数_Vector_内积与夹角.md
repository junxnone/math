-----

| Title     | 线性代数 Vector 内积与夹角                                   |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:02:23Z`                              |
| Updated @ | `2026-12-16T10:02:23Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/212) |

-----

# 内积与夹角

内积把两个向量变成一个标量，用来度量“长度”和“夹角”，使向量空间有了几何结构。点积、投影、正交、相似度计算都基于它。向量的基本概念见
[向量](0002_线性代数_Vector.md)。

## 定义

$\\mathbb{R}^n$ 中的标准内积（点积）：

$$
\\langle\\mathbf{u},\\mathbf{v}\\rangle=\\mathbf{u}^\\top\\mathbf{v}=\\sum\_{i=1}^nu\_iv\_i=\\lVert\\mathbf{u}\\rVert,\\lVert\\mathbf{v}\\rVert\\cos\\theta
$$

其中：

  - $\\mathbf{u},\\mathbf{v}\\in\\mathbb{R}^n$：两个向量，$u\_i,v\_i$ 是它们的分量
  - $\\lVert\\mathbf{u}\\rVert=\\sqrt{\\langle\\mathbf{u},\\mathbf{u}\\rangle}$：欧氏长度（范数，见
    [范数](0011_线性代数_norm.md)）
  - $\\theta\\in\[0,\\pi\]$：两个向量的夹角

内积满足对称、对每个变量线性、正定（$\\langle\\mathbf{u},\\mathbf{u}\\rangle\\ge0$，等号当且仅当
$\\mathbf{u}=0$）。满足这三条的任意运算都是内积，如 $\\langle f,g\\rangle=\\int
f(x)g(x),dx$。

## 夹角与正交

$$
\\cos\\theta=\\frac{\\langle\\mathbf{u},\\mathbf{v}\\rangle}{\\lVert\\mathbf{u}\\rVert,\\lVert\\mathbf{v}\\rVert},\\qquad\\mathbf{u}\\perp\\mathbf{v}\\iff\\langle\\mathbf{u},\\mathbf{v}\\rangle=0
$$

其中 $\\cos\\theta\\in\[-1,1\]$ 由柯西–施瓦茨不等式
$\\lvert\\langle\\mathbf{u},\\mathbf{v}\\rangle\\rvert\\le\\lVert\\mathbf{u}\\rVert\\lVert\\mathbf{v}\\rVert$
保证。符号判断：内积 $\>0$ 夹角为锐角，$=0$ 垂直，$\<0$ 钝角。

例：$\\mathbf{u}=(1,2,2)$，$\\mathbf{v}=(2,0,1)$：$\\langle\\mathbf{u},\\mathbf{v}\\rangle=4$，$\\lVert\\mathbf{u}\\rVert=3$，$\\lVert\\mathbf{v}\\rVert=\\sqrt5$，$\\cos\\theta=\\frac{4}{3\\sqrt5}\\approx0.596$，$\\theta\\approx53.4^\\circ$。

## 投影

$\\mathbf{u}$ 在 $\\mathbf{v}$ 方向上的投影：

$$
\\mathrm{proj}\_{\\mathbf{v}}\\mathbf{u}=\\frac{\\langle\\mathbf{u},\\mathbf{v}\\rangle}{\\langle\\mathbf{v},\\mathbf{v}\\rangle},\\mathbf{v}
$$

其中系数
$\\frac{\\langle\\mathbf{u},\\mathbf{v}\\rangle}{\\langle\\mathbf{v},\\mathbf{v}\\rangle}$
是 $\\mathbf{u}$ 沿 $\\mathbf{v}$ 的坐标；残差
$\\mathbf{u}-\\mathrm{proj}\_{\\mathbf{v}}\\mathbf{u}$ 与 $\\mathbf{v}$
垂直（见 [投影](0042_线性代数_投影.md)）。

## 与矩阵的联系

  - 矩阵乘积 $C=AB$ 的每个元素 $c\_{ij}$ 是 $A$ 的第 $i$ 行与 $B$ 的第 $j$ 列的内积（见
    [矩阵乘积](0027_线性代数_Matrix_矩阵乘积.md)）
  - 正交矩阵保持内积：$\\langle
    Q\\mathbf{u},Q\\mathbf{v}\\rangle=\\langle\\mathbf{u},\\mathbf{v}\\rangle$（见
    [正交矩阵](0032_线性代数_Matrix_正交矩阵.md)）
  - 广义内积 $\\langle\\mathbf{u},\\mathbf{v}\\rangle\_M=\\mathbf{u}^\\top
    M\\mathbf{v}$，$M$ 为对称正定矩阵（见
    [对称正定与二次型](0041_线性代数_Matrix_对称正定与二次型.md)），马氏距离即由此而来

## 应用

  - 相似度：余弦相似度（见 [余弦相似度](0213_线性代数_Vector_余弦相似度.md)）、注意力的打分
    $\\mathbf{q}^\\top\\mathbf{k}$
  - 线性模型：预测 $\\hat y=\\mathbf{w}^\\top\\mathbf{x}$，是特征与权重的内积
  - 物理：功 $W=\\mathbf{F}\\cdot\\mathbf{d}$；信号处理：相关与匹配滤波

## Reference

  - Strang, *Linear Algebra and Its Applications*, Section 1.2
  - [Dot product - Wikipedia](https://en.wikipedia.org/wiki/Dot_product)
