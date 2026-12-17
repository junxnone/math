-----

| Title     | 线性代数 特征值与特征向量 Jordan标准形                             |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:03:44Z`                              |
| Updated @ | `2026-12-17T01:26:00Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/233) |

-----

# Jordan 标准形

不是所有方阵都可以对角化。Jordan 标准形说：任何复方阵都相似于一个“块对角”的矩阵，每个块是 Jordan 块（对角线是特征值，上对角线是
1）。它是方阵在相似下的完整分类。对角化见 [对角化](0229_线性代数_特征值与特征向量_对角化.md)。

## Jordan 块

$$
J\_k(\\lambda)=\\begin{pmatrix}\\lambda&1&&\\&\\lambda&\\ddots&\\&&\\ddots&1\\&&&\\lambda\\end{pmatrix}\\in\\mathbb{C}^{k\\times
k} $$

其中 $\\lambda$ 是特征值，$k$ 是块的大小，对角线上方一条斜线全为 1，其余为 0。$k=1$ 时就是 $1\\times1$
的数 $\\lambda$。

## 定理

任意 $A\\in\\mathbb{C}^{n\\times n}$ 相似于 Jordan 标准形：

$$ A=PJP^{-1},\\qquad
J=\\mathrm{diag}\\bigl(J\_{k\_1}(\\lambda\_1),\\dots,J\_{k\_m}(\\lambda\_m)\\bigr)
$$

其中 $\\lambda\_i$ 是特征值（可重复），$k\_i$ 是各块大小，$\\sum k\_i=n$，$J$ 除块的排列顺序外由 $A$
唯一确定（见 [基变换与相似矩阵](0226_线性代数_线性变换_基变换与相似矩阵.md)）。

  - 每个**特征值的 Jordan 块个数** = 几何重数（独立特征向量个数）
  - 每个**特征值的 Jordan 块大小之和** = 代数重数
  - $A$ 可对角化 $\\iff$ 所有 Jordan 块大小都是 1

## 例子

$A=\\begin{pmatrix}1&1\\0&1\\end{pmatrix}$ 本身就是 $J\_2(1)$：特征值 1 的代数重数为
2，但 $A-I=\\begin{pmatrix}0&1\\0&0\\end{pmatrix}$ 的零空间只有 1 维，几何重数为
1，所以不能对角化（剪切变换就是这样，见 [旋转 缩放 剪切 反射](0227_线性代数_线性变换_旋转缩放剪切反射.md)）。

## 广义特征向量

对 Jordan 块，需要广义特征向量链：

$$ (A-\\lambda I)\\mathbf{v}\_1=\\mathbf{0},\\qquad(A-\\lambda
I)\\mathbf{v}\_2=\\mathbf{v}\_1,\\qquad\\dots,\\qquad(A-\\lambda
I)\\mathbf{v}*k=\\mathbf{v}*{k-1} $$

其中 $\\mathbf{v}\_1$ 是普通特征向量，$\\mathbf{v}\_2,\\dots,\\mathbf{v}\_k$
是广义特征向量。把这些向量按顺序作 $P$ 的列即可得到 Jordan 形。每个 $\\mathbf{v}\_j$ 满足
$(A-\\lambda I)^j\\mathbf{v}\_j=0$（见
[秩-零化度定理](0225_线性代数_Matrix_秩_秩_零化度定理.md)）。

## 幂与指数

对 Jordan 块，令 $J\_k(\\lambda)=\\lambda I+N$，其中 $N$ 是幂零矩阵（$N^k=0$）：

$$ J\_k(\\lambda)^m=\\sum\_{j=0}^{k-1}\\binom
mj\\lambda^{m-j}N^j,\\qquad e^{tJ\_k(\\lambda)}=e^{\\lambda
t}\\sum\_{j=0}^{k-1}\\frac{t^j}{j\!}N^j $$

其中 $m$ 为幂次，$t$ 为时间，$\\binom mj$ 为组合数。所以解会出现 $t^je^{\\lambda t}$
这类“多项式乘以指数”的项（共振），也导致 $\\lvert\\lambda\\rvert=1$ 时
$A^m$ 的增长是多项式而不是有界（见
[矩阵函数与矩阵指数](0133_线性代数_Matrix_矩阵函数与矩阵指数.md)、[线性常微分方程组](0207_微积分_常微分方程_线性常微分方程组.md)）。

## 数值上的注意

Jordan 形对扰动极不稳定：任意小的扰动可以把一个 Jordan 块“拆开”成互异特征值，因此数值计算中几乎不用 Jordan
形，而用更稳定的舒尔分解 $A=QTQ^\*$（$T$ 上三角，$Q$ 酉矩阵）。

## 应用

  - 理论：判断可对角化性、最小多项式、矩阵函数的定义
  - 线性系统：临界阻尼的振子 $\\ddot x+2\\omega\\dot x+\\omega^2x=0$ 对应 $2\\times2$
    Jordan 块
  - 马尔可夫链与常微分方程的渐近行为分析

## Reference

  - Horn & Johnson, *Matrix Analysis*, Chapter 3
  - [Jordan normal form -
    Wikipedia](https://en.wikipedia.org/wiki/Jordan_normal_form)
