-----

| Title     | 线性代数 Matrix 秩 秩-零化度定理                               |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:03:17Z`                              |
| Updated @ | `2026-12-16T10:03:17Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/225) |

-----

# 秩-零化度定理

秩–零化度定理说：线性映射的“输出维数”加上“被压成零的维数”等于输入空间的总维数。它是线性代数的维数守恒律，把秩与零空间联系在一起。秩的定义见
[秩](0029_线性代数_Matrix_秩.md)。

## 定理

设 $T:V\\to W$ 是线性映射，$V$ 有限维，则：

$$ \\dim V=\\mathrm{rank}(T)+\\mathrm{nullity}(T) $$

其中：

  - $\\mathrm{rank}(T)=\\dim\\mathrm{Im}(T)$：像（值域）的维数
  - $\\mathrm{nullity}(T)=\\dim\\ker(T)$：核（零空间）的维数，即被映成零的向量构成的子空间
  - 矩阵形式：$A$ 为 $m\\times n$ 矩阵，则 $n=\\mathrm{rank}(A)+\\dim N(A)$

## 证明思路

取 $\\ker T$ 的一组基 $\\mathbf{u}\_1,\\dots,\\mathbf{u}\_k$，把它扩充为 $V$ 的基
$\\mathbf{u}\_1,\\dots,\\mathbf{u}\_k,\\mathbf{w}*1,\\dots,\\mathbf{w}*{n-k}$（见
[基与维数](0215_线性代数_向量空间_基与维数.md)）。则
$T\\mathbf{w}*1,\\dots,T\\mathbf{w}*{n-k}$ 构成 $\\mathrm{Im}(T)$ 的基：

  - 张成：任何 $T\\mathbf{v}$ 中，核部分的贡献为 0
  - 无关：若 $\\sum c\_iT\\mathbf{w}\_i=0$，则 $\\sum
    c\_i\\mathbf{w}\_i\\in\\ker T$，只能用 $\\mathbf{u}\_j$ 表示，由基的无关性知
    $c\_i=0$

所以 $\\mathrm{rank}=n-k$，得证。

## 例子

$A=\\begin{pmatrix}1&2&3\\2&4&6\\end{pmatrix}$：$n=3$，第二行是第一行的两倍，$\\mathrm{rank}(A)=1$，所以
$\\dim N(A)=2$。零空间由 $x\_1+2x\_2+3x\_3=0$ 的解给出：基为 $(-2,1,0)$、$(-3,0,1)$。

## 推论

| 结论                                           | 条件                                          |
| -------------------------------------------- | ------------------------------------------- |
| $T$ 单射                                       | $\\ker T={0}$，即 $\\mathrm{rank}(T)=\\dim V$ |
| $T$ 满射                                       | $\\mathrm{rank}(T)=\\dim W$                 |
| $\\dim V=\\dim W$ 时，单射 $\\iff$ 满射 $\\iff$ 可逆 | 有限维                                         |
| $m\<n$（方程少于未知数）时                             | 齐次方程 $A\\mathbf{x}=0$ 必有非零解                 |

表中依次列出结论与成立条件。结论：对同维数的线性方阵，只需验证单射（零空间平凡）就能得到可逆，不需要再证满射（见 [单射 满射
双射](0174_离散数学_集合与关系_单射满射双射.md)、[线性变换](0039_线性代数_线性变换.md)）。

## 与四个基本子空间

对 $m\\times n$ 矩阵 $A$，秩 $r$：

$$ \\dim C(A)=\\dim C(A^\\top)=r,\\qquad\\dim N(A)=n-r,\\qquad\\dim
N(A^\\top)=m-r $$

其中 $C$ 为列空间，$N$ 为零空间。应用定理于 $A$ 与 $A^\\top$ 得到这些维数（见
[四个基本子空间](0217_线性代数_向量空间_四个基本子空间.md)）。

## 应用

  - 方程组：自由变量个数 $=n-\\mathrm{rank}(A)$，即解空间的维数（见
    [线性方程组](0035_线性代数_线性方程组.md)）
  - 神经网络：权重矩阵 $W:\\mathbb{R}^n\\to\\mathbb{R}^m$ 的秩限制了信息通道；低秩分解 LoRA
    就是用秩 $r\\ll n$ 的更新近似
  - 特征值：特征值 $\\lambda$ 的几何重数 $=\\dim N(A-\\lambda I)$（见
    [特征值与特征向量](0036_线性代数_特征值与特征向量.md)）
  - 控制与系统：可观测性与可控性判据

## Reference

  - Axler, *Linear Algebra Done Right*, Section 3.B
  - [Rank–nullity theorem -
    Wikipedia](https://en.wikipedia.org/wiki/Rank%E2%80%93nullity_theorem)
