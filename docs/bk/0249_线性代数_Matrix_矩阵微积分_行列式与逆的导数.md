-----

| Title     | 线性代数 Matrix 矩阵微积分 行列式与逆的导数                          |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:22Z`                              |
| Updated @ | `2026-12-16T10:11:22Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/249) |

-----

# 行列式与逆的导数

高斯分布的对数似然、正则化项、牛顿法等场景里，常需要对 $\\det X$ 与 $X^{-1}$
求导。这两个导数公式本身并不复杂，推导会用到前面的迹技巧。行列式见
[行列式](0003_线性代数_Determinant.md)，逆见 [逆](0031_线性代数_Matrix_逆.md)。

## 逆矩阵的导数

由 $XX^{-1}=I$，两边求微分：$dX,X^{-1}+X,d(X^{-1})=0$，得到：

$$ d(X^{-1})=-X^{-1},(dX),X^{-1} $$

其中 $X$ 为可逆方阵，$dX$ 为微小变化。当 $X$ 依赖标量参数 $t$ 时：

$$ \\frac{\\partial X^{-1}}{\\partial t}=-X^{-1}\\frac{\\partial
X}{\\partial t}X^{-1} $$

标量情形 $x=a$ 时回到
$\\frac{d}{dt}(1/x)=-\\frac{x'}{x^2}$。对逆矩阵元素的偏导：$\\frac{\\partial(X^{-1})*{ij}}{\\partial
X*{kl}}=-(X^{-1})*{ik}(X^{-1})*{lj}$。

## 行列式的导数（雅可比公式）

$$ d\\det X=\\det X\\cdot\\mathrm{tr}\\bigl(X^{-1},dX\\bigr)\\
\\Longrightarrow\\ \\frac{\\partial\\det X}{\\partial X}=\\det X\\cdot
X^{-\\top} $$

其中 $X^{-\\top}=(X^{-1})^\\top$。证明思路：按行展开 $\\det
X=\\sum\_jX\_{ij}C\_{ij}$（$C\_{ij}$ 为代数余子式），则 $\\frac{\\partial\\det
X}{\\partial X\_{ij}}=C\_{ij}$，而伴随矩阵给出 $C=\\det X\\cdot X^{-\\top}$。

## 对数行列式

$$ d\\ln\\det
X=\\mathrm{tr}\\bigl(X^{-1},dX\\bigr),\\qquad\\frac{\\partial\\ln\\det
X}{\\partial X}=X^{-\\top} $$

其中 $X$ 需 $\\det X\>0$。这是最常用的形式：数值上不会溢出，且与迹技巧直接衔接（见
[迹技巧求导](0248_线性代数_Matrix_矩阵微积分_迹技巧求导.md)）。对称正定矩阵
$\\Sigma$：$\\ln\\det\\Sigma=2\\sum\\ln L\_{ii}$，其中 $L$ 是 Cholesky 因子（见
[Cholesky 分解](0131_线性代数_Matrix_矩阵分解_Cholesky分解.md)）。

## 二阶导数

$$ d^2\\ln\\det X=-\\mathrm{tr}\\bigl(X^{-1}dX,X^{-1}dX\\bigr)\\le0\\ \\
(X\\succ0) $$

其中右边在 $X$ 对称正定、$dX$ 对称时非正，说明 $\\ln\\det$ 是**凹函数**；于是 $-\\ln\\det X$
是凸函数，是半定规划与最大熵协方差估计中的障碍函数（见 [凸集与凸函数](0077_优化理论_凸集与凸函数.md)）。

## 例子：多元高斯的极大似然

$$ \\ell(\\mu,\\Sigma)=-\\tfrac
N2\\ln\\det\\Sigma-\\tfrac12\\sum\_{i=1}^N(\\mathbf{x}\_i-\\mu)^\\top\\Sigma^{-1}(\\mathbf{x}\_i-\\mu)+\\text{const}
$$

其中 $N$ 是样本数，$\\mathbf{x}\_i$ 是第 $i$ 个样本，$\\mu,\\Sigma$ 是均值与协方差。对
$\\Sigma^{-1}$（记 $\\Lambda$）求导，用
$\\frac{\\partial\\ln\\det\\Lambda}{\\partial\\Lambda}=\\Lambda^{-1}$
与迹技巧：

$$ \\frac{\\partial\\ell}{\\partial\\Lambda}=\\frac
N2\\Sigma-\\frac12\\sum\_i(\\mathbf{x}\_i-\\mu)(\\mathbf{x}\_i-\\mu)^\\top=0\\
\\Rightarrow\\
\\hat\\Sigma=\\frac1N\\sum\_i(\\mathbf{x}\_i-\\hat\\mu)(\\mathbf{x}\_i-\\hat\\mu)^\\top
$$

即样本协方差（见 [点估计](0070_数理统计_点估计.md)、[高斯分布](0005_概率论_常见分布_高斯分布进阶.md)）。

## 数值与应用

  - 不要显式求逆再求导，用线性方程组求解（`solve`）以保持稳定
  - 高维时 $\\ln\\det$ 用 Cholesky 或随机迹估计（Hutchinson）加 Lanczos
  - **归一化流**：变量替换公式需要 $\\ln\\lvert\\det J\\rvert$（见
    [换元与雅可比行列式](0204_微积分_重积分_换元与雅可比行列式.md)）
  - **高斯过程**：边际似然的 $\\ln\\det K$ 项（见 [高斯过程](0020_概率论_随机过程初步_高斯过程进阶.md)）
  - 牛顿法、Fisher 信息、D-最优实验设计

## Reference

  - Petersen & Pedersen, *The Matrix Cookbook*, Sections 2.1–2.2
  - [Jacobi's formula -
    Wikipedia](https://en.wikipedia.org/wiki/Jacobi%27s_formula)
