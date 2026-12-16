-----

| Title     | 线性代数 Matrix 矩阵分解 极分解                                |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:10:36Z`                              |
| Updated @ | `2026-12-16T10:10:36Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/235) |

-----

# 极分解

极分解把矩阵拆成“旋转（正交）× 拉伸（半正定）”，类似复数的极坐标形式 $z=re^{i\\theta}$。它给出了线性变换的几何结构，并与
SVD 一一对应。SVD 见 [SVD](0012_线性代数_SVD.md)。

## 定义

任意方阵 $A\\in\\mathbb{R}^{n\\times n}$ 都可以分解为：

$$ A=UP=P'U,\\qquad P=\\sqrt{A^\\top A},\\quad P'=\\sqrt{AA^\\top} $$

其中：

  - $U$：正交矩阵（$U^\\top U=I$），代表旋转/反射，对应复数的 $e^{i\\theta}$
  - $P=(A^\\top A)^{1/2}$：对称半正定矩阵，是 $A^\\top A$
    的唯一半正定平方根，代表沿正交方向的拉伸，对应复数的模
    $r$
  - $A$ 可逆时，$U$ 唯一，$P$ 正定；非方阵时 $U$ 取部分等距矩阵（见
    [正交矩阵](0032_线性代数_Matrix_正交矩阵.md)、[对称正定与二次型](0041_线性代数_Matrix_对称正定与二次型.md)）

## 与 SVD 的关系

若 $A=W\\Sigma V^\\top$（SVD），则：

$$ U=WV^\\top,\\qquad P=V\\Sigma V^\\top,\\qquad P'=W\\Sigma W^\\top $$

其中 $W,V$ 是左、右奇异向量矩阵，$\\Sigma$ 是奇异值对角矩阵。验证：$UP=WV^\\top V\\Sigma
V^\\top=W\\Sigma V^\\top=A$。所以极分解可以由 SVD 一步得到，$P$ 的特征值就是奇异值。

## 几何意义

$A\\mathbf{x}=U(P\\mathbf{x})$：先由 $P$ 沿其特征向量（$A$ 的右奇异向量）方向做缩放
$\\sigma\_i$ 倍，再由 $U$ 旋转。单位球被 $A$ 映为椭球，椭球的半轴是奇异值，半轴方向由 $U$ 旋转后得到。若
$\\det A\>0$，$U$ 是纯旋转；$\\det A\<0$ 时含反射。

## 最近正交矩阵

极分解的正交因子 $U$ 是离 $A$ 最近的正交矩阵：

$$ U=\\arg\\min\_{Q^\\top Q=I}\\lVert A-Q\\rVert\_F $$

其中 $\\lVert\\cdot\\rVert\_F$ 是 Frobenius 范数（见 [Frobenius
范数与谱范数](0243_线性代数_Matrix_范数与条件数_Frobenius范数与谱范数.md)）。这就是正交
Procrustes 问题：求最佳旋转对齐两组点 $\\min\_Q\\lVert QX-Y\\rVert\_F$，解为对 $YX^\\top$
的 SVD $W\\Sigma V^\\top$ 取 $Q=WV^\\top$。

## 例子

$A=\\begin{pmatrix}0&2\\1&0\\end{pmatrix}$：$A^\\top
A=\\mathrm{diag}(1,4)$，$P=\\mathrm{diag}(1,2)$，$U=AP^{-1}=\\begin{pmatrix}0&1\\1&0\\end{pmatrix}$（交换坐标，是反射）。所以
$A$ = 先把 $x,y$ 分别缩放 1、2 倍，再交换两个坐标。

## 计算

  - 经 SVD：$O(n^3)$，稳定
  - 牛顿迭代：$U\_{k+1}=\\tfrac12(U\_k+U\_k^{-\\top})$，从 $U\_0=A$ 出发，二次收敛，可在
    GPU 上批量计算（用于 Muon 等优化器中的矩阵正交化）

## 应用

  - **连续介质力学**：形变梯度 $F=RU$，分离刚体旋转 $R$ 与纯拉伸 $U$
  - **计算机图形学与机器人学**：从任意变换矩阵中提取旋转部分，对齐点云（Kabsch/Procrustes，见
    [刚体变换与齐次坐标](0136_线性代数_线性变换_刚体变换与齐次坐标.md)）
  - **深度学习**：把权重投影到最近的正交矩阵（正交约束）

## Reference

  - Higham, *Functions of Matrices*, Chapter 8
  - [Polar decomposition -
    Wikipedia](https://en.wikipedia.org/wiki/Polar_decomposition)
