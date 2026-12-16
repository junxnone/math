-----

| Title     | 线性代数 Matrix 矩阵微积分 分子布局与分母布局                         |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:16Z`                              |
| Updated @ | `2026-12-16T10:11:16Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/247) |

-----

# 分子布局与分母布局

对向量或矩阵求导时，结果的排列方式有两种约定：分子布局（numerator layout）与分母布局（denominator
layout）。它们只差一个转置，但混用会让公式出错，是读矩阵微积分资料时最常见的困惑来源。矩阵微积分的总览见
[矩阵微积分](0128_线性代数_Matrix_矩阵微积分.md)。

## 两种约定

对标量函数 $y=f(\\mathbf{x})$，$\\mathbf{x}\\in\\mathbb{R}^n$：

| 布局   | $\\dfrac{\\partial y}{\\partial\\mathbf{x}}$ 的形状 | 含义                                                                                                                                                                       |
| ---- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 分子布局 | $1\\times n$ 行向量                                 | 与 $\\mathbf{x}^\\top$ 同形，行向量，$\\dfrac{\\partial y}{\\partial\\mathbf{x}}=\\bigl(\\tfrac{\\partial y}{\\partial x\_1},\\dots,\\tfrac{\\partial y}{\\partial x\_n}\\bigr)$ |
| 分母布局 | $n\\times1$ 列向量                                  | 与 $\\mathbf{x}$ 同形，就是梯度 $\\nabla f$                                                                                                                                      |

表中列出两种布局下标量对向量求导的形状与含义。结论：分母布局的结果就是梯度（列向量），分子布局的结果是梯度的转置（行向量）。

对向量值函数 $\\mathbf{y}\\in\\mathbb{R}^m$ 关于 $\\mathbf{x}\\in\\mathbb{R}^n$
求导：

$$ \\text{分子布局：}\\
\\frac{\\partial\\mathbf{y}}{\\partial\\mathbf{x}}=\\begin{pmatrix}\\frac{\\partial
y\_1}{\\partial x\_1}&\\cdots&\\frac{\\partial y\_1}{\\partial
x\_n}\\\\vdots&&\\vdots\\\\frac{\\partial y\_m}{\\partial
x\_1}&\\cdots&\\frac{\\partial y\_m}{\\partial x\_n}\\end{pmatrix}\\
(m\\times n),\\qquad\\text{分母布局：转置}\\ (n\\times m) $$

其中分子布局的第 $(i,j)$ 元是 $\\frac{\\partial y\_i}{\\partial x\_j}$，这正是雅可比矩阵（见
[雅可比矩阵](0044_线性代数_Matrix_雅可比矩阵.md)）；分母布局是它的转置。

## 常用公式的对照

设 $\\mathbf{a}$ 为常向量，$A$ 为常矩阵：

| 函数                               | 分子布局                           | 分母布局                     |
| -------------------------------- | ------------------------------ | ------------------------ |
| $\\mathbf{a}^\\top\\mathbf{x}$   | $\\mathbf{a}^\\top$            | $\\mathbf{a}$            |
| $\\mathbf{x}^\\top A\\mathbf{x}$ | $\\mathbf{x}^\\top(A+A^\\top)$ | $(A+A^\\top)\\mathbf{x}$ |
| $A\\mathbf{x}$                   | $A$                            | $A^\\top$                |
| $\\lVert\\mathbf{x}\\rVert^2$    | $2\\mathbf{x}^\\top$           | $2\\mathbf{x}$           |

表中依次为函数、分子布局与分母布局下的导数。对称矩阵时 $\\mathbf{x}^\\top A\\mathbf{x}$ 的梯度是
$2A\\mathbf{x}$。

## 链式法则的形式

两种布局下链式法则的乘法顺序不同：

$$ \\text{分子布局：}\\
\\frac{\\partial\\mathbf{z}}{\\partial\\mathbf{x}}=\\frac{\\partial\\mathbf{z}}{\\partial\\mathbf{y}}\\frac{\\partial\\mathbf{y}}{\\partial\\mathbf{x}},\\qquad\\text{分母布局：}\\
\\frac{\\partial\\mathbf{z}}{\\partial\\mathbf{x}}=\\frac{\\partial\\mathbf{y}}{\\partial\\mathbf{x}}\\frac{\\partial\\mathbf{z}}{\\partial\\mathbf{y}}
$$

其中 $\\mathbf{z}=g(\\mathbf{y}),\\
\\mathbf{y}=f(\\mathbf{x})$。分子布局的链式法则与单变量一样“从左到右依次相乘”，更自然（见
[多元链式法则](0199_微积分_多元函数微分_多元链式法则.md)）；分母布局的乘法顺序是反的，反向传播里就是梯度从输出向输入逐层左乘
$J^\\top$。

## 如何选择

  - **机器学习教材**常用分母布局（梯度是列向量，与参数同形，$\\theta\\leftarrow\\theta-\\eta\\nabla
    L$）
  - **雅可比矩阵、控制论、多元微积分**常用分子布局
  - **PyTorch / JAX**：`grad` 返回与参数同形的梯度，等价于分母布局的结果，而 `jacobian`
    返回分子布局（输出维度在前）
  - 看到公式要先确认作者的约定；写自己的推导时在开头声明，并检查最终形状

## 检查技巧

  - **形状检查**：每步结果的维度必须与所选布局一致，不一致即错
  - **数值检查**：用有限差分验证
    $\\frac{f(\\mathbf{x}+h\\mathbf{e}\_i)-f(\\mathbf{x}-h\\mathbf{e}\_i)}{2h}$（见
    [数值微分与积分](0111_数值计算_数值微分与积分.md)）
  - **标量对矩阵**：$\\frac{\\partial f}{\\partial X}$ 的形状通常与 $X$ 相同，$(i,j)$
    元是 $\\frac{\\partial f}{\\partial X\_{ij}}$，使用分母布局

## Reference

  - [Matrix calculus: layout conventions -
    Wikipedia](https://en.wikipedia.org/wiki/Matrix_calculus#Layout_conventions)
  - Petersen & Pedersen, *The Matrix Cookbook*
