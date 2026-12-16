-----

| Title     | 线性代数 Vector 叉积                                      |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:02:30Z`                              |
| Updated @ | `2026-12-16T10:02:30Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/214) |

-----

# 叉积

叉积是三维向量特有的运算：两个向量的叉积是一个同时垂直于它们的新向量，长度等于它们张成的平行四边形面积。它描述旋转、法向量与力矩。内积见
[内积与夹角](0212_线性代数_Vector_内积与夹角.md)。

## 定义

$$
\\mathbf{u}\\times\\mathbf{v}=\\begin{vmatrix}\\mathbf{i}&\\mathbf{j}&\\mathbf{k}\\u\_1\&u\_2\&u\_3\\v\_1\&v\_2\&v\_3\\end{vmatrix}=\\begin{pmatrix}u\_2v\_3-u\_3v\_2\\u\_3v\_1-u\_1v\_3\\u\_1v\_2-u\_2v\_1\\end{pmatrix}
$$

其中：

  - $\\mathbf{i},\\mathbf{j},\\mathbf{k}$：三个坐标轴的单位向量，$u\_i,v\_i$ 是分量
  - 方向：垂直于 $\\mathbf{u}$ 与 $\\mathbf{v}$，按右手定则（四指从 $\\mathbf{u}$ 转向
    $\\mathbf{v}$，拇指方向）
  - 大小：

$$
\\lVert\\mathbf{u}\\times\\mathbf{v}\\rVert=\\lVert\\mathbf{u}\\rVert,\\lVert\\mathbf{v}\\rVert\\sin\\theta
$$

其中 $\\theta$ 是两向量夹角，右边是平行四边形面积；平行时叉积为零向量（见
[行列式](0003_线性代数_Determinant.md)）。

## 性质

  - **反交换**：$\\mathbf{u}\\times\\mathbf{v}=-\\mathbf{v}\\times\\mathbf{u}$，$\\mathbf{u}\\times\\mathbf{u}=\\mathbf{0}$
  - **线性**：$\\mathbf{u}\\times(a\\mathbf{v}+b\\mathbf{w})=a(\\mathbf{u}\\times\\mathbf{v})+b(\\mathbf{u}\\times\\mathbf{w})$
  - **不满足结合律**；有双重叉积公式
    $\\mathbf{a}\\times(\\mathbf{b}\\times\\mathbf{c})=\\mathbf{b}(\\mathbf{a}\\cdot\\mathbf{c})-\\mathbf{c}(\\mathbf{a}\\cdot\\mathbf{b})$
  - **标量三重积**：$\\mathbf{a}\\cdot(\\mathbf{b}\\times\\mathbf{c})=\\det\[\\mathbf{a},\\mathbf{b},\\mathbf{c}\]$，等于平行六面体体积（有符号）

## 反对称矩阵形式

$$
\\mathbf{u}\\times\\mathbf{v}=\[\\mathbf{u}\]*\\times,\\mathbf{v},\\qquad\[\\mathbf{u}\]*\\times=\\begin{pmatrix}0&-u\_3\&u\_2\\u\_3&0&-u\_1\\-u\_2\&u\_1&0\\end{pmatrix}
$$

其中 $\[\\mathbf{u}\]*\\times$ 是由 $\\mathbf{u}$
构成的反对称矩阵（$\[\\mathbf{u}\]*\\times^\\top=-\[\\mathbf{u}\]\_\\times$）。把叉积写成矩阵乘法，在刚体运动、相机几何（本质矩阵）和李代数里非常有用（见
[李群与李代数](0135_线性代数_线性变换_李群与李代数.md)、[刚体变换与齐次坐标](0136_线性代数_线性变换_刚体变换与齐次坐标.md)）。

## 例子

$\\mathbf{u}=(1,0,0)$，$\\mathbf{v}=(0,1,0)$：$\\mathbf{u}\\times\\mathbf{v}=(0,0,1)$，即
$\\mathbf{i}\\times\\mathbf{j}=\\mathbf{k}$，面积为 1。

平面三角形顶点 $A,B,C$ 的法向量：$\\mathbf{n}=(B-A)\\times(C-A)$，面积
$=\\frac12\\lVert\\mathbf{n}\\rVert$。

## 推广

  - **二维**：把向量嵌入三维，取 $z$ 分量得到标量
    $u\_1v\_2-u\_2v\_1$，其符号表示转向（左转或右转），是计算几何里判断凸包方向的基本操作
  - **高维**：叉积只在三维（与七维）有对应的向量形式；一般用外积（楔积）$\\mathbf{u}\\wedge\\mathbf{v}$
    推广，得到二重向量（见 [张量基础](0047_线性代数_张量基础.md)）

## 应用

  - 图形学与几何：曲面法向量、光照计算、点到直线距离
    $\\frac{\\lVert(\\mathbf{p}-\\mathbf{a})\\times\\mathbf{d}\\rVert}{\\lVert\\mathbf{d}\\rVert}$
  - 物理：力矩 $\\boldsymbol\\tau=\\mathbf{r}\\times\\mathbf{F}$，角动量，洛伦兹力
    $q\\mathbf{v}\\times\\mathbf{B}$，旋度（见
    [曲线曲面积分与场论](0056_微积分_曲线曲面积分与场论.md)）
  - 计算机视觉：两条直线的交点用齐次坐标叉积 $\\mathbf{l}\_1\\times\\mathbf{l}\_2$

## Reference

  - Strang, *Linear Algebra and Its Applications*, Section 5.3
  - [Cross product -
    Wikipedia](https://en.wikipedia.org/wiki/Cross_product)
