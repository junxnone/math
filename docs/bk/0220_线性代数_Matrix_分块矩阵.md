-----

| Title     | 线性代数 Matrix 分块矩阵                                    |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:03:01Z`                              |
| Updated @ | `2026-12-16T10:03:01Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/220) |

-----

# 分块矩阵

把一个大矩阵切成若干子矩阵（块），再像对待数一样对块做运算，称为分块矩阵。它能简化推导，也是高性能矩阵乘法（缓存分块）与并行计算的基础。矩阵的基本运算见
[矩阵](0004_线性代数_Matrix.md)。

## 记号与运算

把 $A$ 按行列划分：

$$ A=\\begin{pmatrix}A\_{11}\&A\_{12}\\A\_{21}\&A\_{22}\\end{pmatrix} $$

其中 $A\_{ij}$ 是子矩阵，尺寸须相容。运算规则与普通矩阵相同，只是元素换成块：

$$
\\begin{pmatrix}A\_{11}\&A\_{12}\\A\_{21}\&A\_{22}\\end{pmatrix}\\begin{pmatrix}B\_{11}\&B\_{12}\\B\_{21}\&B\_{22}\\end{pmatrix}=\\begin{pmatrix}A\_{11}B\_{11}+A\_{12}B\_{21}\&A\_{11}B\_{12}+A\_{12}B\_{22}\\A\_{21}B\_{11}+A\_{22}B\_{21}\&A\_{21}B\_{12}+A\_{22}B\_{22}\\end{pmatrix}
$$

条件：$A$ 的列划分必须与 $B$ 的行划分一致，使每个块乘积有定义（见
[矩阵乘积](0027_线性代数_Matrix_矩阵乘积.md)）。转置时块也要转置并换位置：$\\begin{pmatrix}A\&B\\C\&D\\end{pmatrix}^\\top=\\begin{pmatrix}A^\\top\&C^\\top\\B^\\top\&D^\\top\\end{pmatrix}$。

## 块对角与块三角

$$
\\begin{pmatrix}A&0\\0\&D\\end{pmatrix}^{-1}=\\begin{pmatrix}A^{-1}&0\\0\&D^{-1}\\end{pmatrix},\\qquad\\det\\begin{pmatrix}A\&B\\0\&D\\end{pmatrix}=\\det
A\\cdot\\det D $$

其中 $A,D$ 为方阵。块对角矩阵把问题拆成互不干扰的子问题；Jordan 标准形、多层网络的块对角结构（分组卷积）都用到这一点（见
[行列式](0003_线性代数_Determinant.md)）。

## 舒尔补与块求逆

$$ M=\\begin{pmatrix}A\&B\\C\&D\\end{pmatrix},\\qquad S=D-CA^{-1}B $$

其中 $A$ 可逆，$S$ 称为 $A$ 在 $M$ 中的舒尔补。通过块高斯消元：

$$ \\det M=\\det A\\cdot\\det S,\\qquad
M^{-1}=\\begin{pmatrix}A^{-1}+A^{-1}BS^{-1}CA^{-1}&-A^{-1}BS^{-1}\\-S^{-1}CA^{-1}\&S^{-1}\\end{pmatrix}
$$

要点：$M$ 可逆当且仅当 $A$ 与 $S$ 可逆（$A$ 可逆时）；对称矩阵 $M\\succ0$ 当且仅当 $A\\succ0$ 且
$S\\succ0$（见 [对称正定与二次型](0041_线性代数_Matrix_对称正定与二次型.md)）。

Woodbury 公式：

$$ (A+UCV)^{-1}=A^{-1}-A^{-1}U\\bigl(C^{-1}+VA^{-1}U\\bigr)^{-1}VA^{-1}
$$

其中 $U,V$ 是瘦长矩阵。当 $A^{-1}$ 已知而更新是低秩时，可以避免重新求逆（卡尔曼滤波、高斯过程里常用，见
[逆](0031_线性代数_Matrix_逆.md)）。

## 分块乘法与高性能计算

计算 $C=AB$ 时，把矩阵分成 $b\\times b$ 的小块，使每块恰好放进缓存，反复复用：

``` mermaid
flowchart LR
    A["A 的块行 A_i"] --> M["块乘加 C_ij += A_ik * B_kj"]
    B["B 的块列 B_j"] --> M
    M --> C["C 的块 C_ij"]
```

图中：从 $A$ 取一块行、从 $B$ 取一块列，在缓存内完成块乘加，累加到 $C$ 的对应块。这样每个数据被复用 $b$ 次，把访存开销从
$O(n^3)$ 降到 $O(n^3/b)$，是 BLAS 与 GPU 矩阵乘法的核心优化（见 [数值计算总览](0106_数值计算.md)）。

## 应用

  - 分块高斯消元、LU 分解的块算法（见 [LU 分解](0129_线性代数_Matrix_矩阵分解_LU分解.md)）
  - 高斯条件分布与边缘分布的推导用到舒尔补
  - 图神经网络、卷积的 Toeplitz 块结构；Kronecker 积表示（见
    [克罗内克积](0026_线性代数_Matrix_克罗内克积.md)）

## Reference

  - Horn & Johnson, *Matrix Analysis*, Section 0.7
  - [Block matrix -
    Wikipedia](https://en.wikipedia.org/wiki/Block_matrix)
  - [Schur complement -
    Wikipedia](https://en.wikipedia.org/wiki/Schur_complement)
