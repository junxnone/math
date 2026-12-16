-----

| Title     | 线性代数 Matrix 矩阵微积分 迹技巧求导                             |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:19Z`                              |
| Updated @ | `2026-12-16T10:11:19Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/248) |

-----

# 迹技巧求导

当函数以矩阵为变量时，用迹（trace）的性质可以把复杂的求导变成几步机械操作：先求微分，把结果写成 $\\mathrm{tr}(G^\\top
dX)$ 的形式，就能读出梯度 $G$。这是推导矩阵梯度最常用的方法。矩阵微积分总览见
[矩阵微积分](0128_线性代数_Matrix_矩阵微积分.md)，迹见
[迹](0037_线性代数_Matrix_迹.md)。

## 迹的性质

$$
\\mathrm{tr}(A)=\\mathrm{tr}(A^\\top),\\quad\\mathrm{tr}(A+B)=\\mathrm{tr}A+\\mathrm{tr}B,\\quad\\mathrm{tr}(ABC)=\\mathrm{tr}(BCA)=\\mathrm{tr}(CAB)
$$

其中第三条是循环不变性（不是任意交换）。标量等于它自己的迹：$a=\\mathrm{tr}(a)$。此外
$\\mathrm{tr}(A^\\top B)=\\sum\_{ij}A\_{ij}B\_{ij}$ 是矩阵的内积（Frobenius
内积）。

## 核心方法

对标量函数 $f(X)$，先求微分，再整理成：

$$ df=\\mathrm{tr}\\bigl(G^\\top,dX\\bigr)\\ \\Longrightarrow\\
\\frac{\\partial f}{\\partial X}=G $$

其中 $G$ 与 $X$ 同形，$G\_{ij}=\\frac{\\partial f}{\\partial X\_{ij}}$（分母布局，见
[分子布局与分母布局](0247_线性代数_Matrix_矩阵微积分_分子布局与分母布局.md)）。依据是
$df=\\sum\_{ij}\\frac{\\partial f}{\\partial
X\_{ij}}dX\_{ij}=\\mathrm{tr}\\bigl((\\partial f/\\partial X)^\\top
dX\\bigr)$。

## 步骤与常用微分规则

| 规则    | 公式                                             |
| ----- | ---------------------------------------------- |
| 乘积    | $d(XY)=dX,Y+X,dY$                              |
| 转置    | $d(X^\\top)=(dX)^\\top$                        |
| 迹     | $d,\\mathrm{tr}(X)=\\mathrm{tr}(dX)$           |
| 逆     | $d(X^{-1})=-X^{-1}(dX)X^{-1}$                  |
| 行列式   | $d\\det X=\\det X\\cdot\\mathrm{tr}(X^{-1}dX)$ |
| 逐元素函数 | $d,\\sigma(X)=\\sigma'(X)\\odot dX$            |

表中列出常用的微分规则（逐元素函数的乘积是哈达玛积，见 [哈达玛积](0028_线性代数_Matrix_哈达玛乘积.md)）。操作步骤：1)
对函数求微分；2) 用规则展开；3) 套上 $\\mathrm{tr}$，用循环不变性把 $dX$ 移到最右；4) 读出 $G$。

## 例子

**例
1**：$f(X)=\\mathrm{tr}(AX)$。$df=\\mathrm{tr}(A,dX)=\\mathrm{tr}\\bigl((A^\\top)^\\top
dX\\bigr)$，所以 $\\frac{\\partial f}{\\partial X}=A^\\top$。

**例 2**：$f(X)=\\mathbf{a}^\\top X\\mathbf{b}$（标量）。$df=\\mathbf{a}^\\top
dX,\\mathbf{b}=\\mathrm{tr}(\\mathbf{a}^\\top
dX,\\mathbf{b})=\\mathrm{tr}(\\mathbf{b}\\mathbf{a}^\\top dX)$，所以
$\\frac{\\partial f}{\\partial X}=\\mathbf{a}\\mathbf{b}^\\top$。

**例 3**：线性回归损失 $L(W)=\\lVert
XW-Y\\rVert\_F^2=\\mathrm{tr}\\bigl((XW-Y)^\\top(XW-Y)\\bigr)$。

$$ dL=2,\\mathrm{tr}\\bigl((XW-Y)^\\top
X,dW\\bigr)=\\mathrm{tr}\\bigl((2X^\\top(XW-Y))^\\top dW\\bigr)\\
\\Rightarrow\\ \\nabla\_WL=2X^\\top(XW-Y) $$

其中 $X$ 是数据矩阵，$W$ 是权重，$Y$ 是目标。令梯度为 0 得到正规方程 $X^\\top XW=X^\\top Y$（见
[最小二乘](0006_数理统计_回归分析_最小二乘进阶.md)）。

**例 4**：高斯对数似然里的
$\\ln\\det\\Sigma$。$d\\ln\\det\\Sigma=\\mathrm{tr}(\\Sigma^{-1}d\\Sigma)$，所以
$\\frac{\\partial\\ln\\det\\Sigma}{\\partial\\Sigma}=\\Sigma^{-\\top}$。

## 注意事项

  - 只对**标量**函数使用 $df=\\mathrm{tr}(G^\\top dX)$，向量/矩阵值函数要先化为标量或用雅可比
  - 循环不变性不是交换律：$\\mathrm{tr}(ABC)\\neq\\mathrm{tr}(ACB)$
  - 有结构的变量（对称、正交）需要考虑约束，直接得到的 $G$ 要投影到切空间
  - 与自动微分对照验证（见 [自动微分](0152_数值计算_数值微分与积分_自动微分.md)）

## 应用

  - 推导最小二乘、岭回归、主成分分析、高斯分布最大似然估计的闭式解
  - 推导神经网络层的反向传播公式（见 [常见层的梯度 Linear Softmax
    LayerNorm](0250_线性代数_Matrix_矩阵微积分_常见层的梯度.md)）
  - 变分推断、矩阵变量分布的推导

## Reference

  - Petersen & Pedersen, *The Matrix Cookbook*
  - [Matrix calculus -
    Wikipedia](https://en.wikipedia.org/wiki/Matrix_calculus)
