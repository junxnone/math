-----

| Title     | 线性代数 Matrix 低秩加对角结构                                 |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:43Z`                              |
| Updated @ | `2026-12-16T10:11:43Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/256) |

-----

# 低秩加对角结构

许多矩阵可以写成“低秩矩阵加对角矩阵”的形式 $A=D+UV^\\top$。这种结构让存储降到 $O(nk)$，矩阵–向量乘降到
$O(nk)$，求逆、行列式用 Woodbury 恒等式在 $O(nk^2)$
内完成，是协方差建模、高斯过程近似与状态空间模型的重要工具。分块与逆见
[分块矩阵](0220_线性代数_Matrix_分块矩阵.md)。

## 结构

$$ A=D+UV^\\top,\\qquad D=\\mathrm{diag}(d\_1,\\dots,d\_n),\\quad
U,V\\in\\mathbb{R}^{n\\times k},\\quad k\\ll n $$

其中 $D$ 是对角矩阵，$UV^\\top$ 是秩不超过 $k$ 的矩阵。对称情形 $A=D+UU^\\top$ 或
$A=D-UU^\\top$。参数量 $n+2nk$，远小于 $n^2$。

出现场景：

  - **因子分析 / 概率 PCA**：协方差 $\\Sigma=WW^\\top+\\sigma^2I$，其中
    $W\\in\\mathbb{R}^{d\\times k}$ 是因子载荷矩阵，$\\sigma^2I$ 是各向同性噪声（见
    [PCA](0046_线性代数_PCA.md)）
  - **金融协方差**：少数公共因子加各资产特有风险
  - **高斯过程近似**：诱导点方法 $K\\approx
    K\_{nm}K\_{mm}^{-1}K\_{mn}+\\mathrm{diag}$（FITC）
  - **正则化与阻尼**：Gauss–Newton Hessian $J^\\top J+\\lambda I$

## Woodbury 恒等式

$$ (D+UCV^\\top)^{-1}=D^{-1}-D^{-1}U\\bigl(C^{-1}+V^\\top
D^{-1}U\\bigr)^{-1}V^\\top D^{-1} $$

其中 $D$ 为 $n\\times n$ 可逆（这里对角，求逆 $O(n)$），$C$ 为 $k\\times k$ 可逆。右边只需求一个
$k\\times k$ 的矩阵的逆，复杂度 $O(nk^2+k^3)$，而不是 $O(n^3)$（见
[逆](0031_线性代数_Matrix_逆.md)、[分块矩阵](0220_线性代数_Matrix_分块矩阵.md)，由舒尔补推出）。

矩阵行列式引理：

$$ \\det(D+UV^\\top)=\\det(D)\\cdot\\det\\bigl(I\_k+V^\\top
D^{-1}U\\bigr) $$

其中 $I\_k$ 是 $k$ 阶单位矩阵。于是对数似然里的 $\\ln\\det\\Sigma$ 也只需 $k\\times k$ 行列式（见
[行列式与逆的导数](0249_线性代数_Matrix_矩阵微积分_行列式与逆的导数.md)）。

## 例子：概率 PCA 的似然

$\\Sigma=WW^\\top+\\sigma^2I$（$W\\in\\mathbb{R}^{d\\times k}$）。求
$\\Sigma^{-1}\\mathbf{x}$：

$$ \\Sigma^{-1}=\\sigma^{-2}\\Bigl(I-W\\bigl(\\sigma^2I\_k+W^\\top
W\\bigr)^{-1}W^\\top\\Bigr) $$

其中只需对 $k\\times k$ 矩阵 $\\sigma^2I\_k+W^\\top W$ 求逆。高斯分布的马氏距离与对数似然可在
$O(dk^2)$ 内计算，避免 $O(d^3)$。

## 运算复杂度

| 运算       | 稠密       | 对角 + 低秩   |
| -------- | -------- | --------- |
| 存储       | $O(n^2)$ | $O(nk)$   |
| 矩阵–向量乘   | $O(n^2)$ | $O(nk)$   |
| 求逆 / 解方程 | $O(n^3)$ | $O(nk^2)$ |
| 行列式      | $O(n^3)$ | $O(nk^2)$ |

表中比较稠密矩阵与对角加低秩矩阵的存储与运算复杂度。结论：$k\\ll n$ 时节省数量级，这是处理上万维协方差矩阵的关键。

## 在深度学习中

  - **LoRA**：$W=W\_0+BA$，在预训练权重上加低秩更新，只训练 $B,A$（见 [低秩近似
    Eckart-Young](0236_线性代数_Matrix_矩阵分解_低秩近似Eckart-Young.md)）
  - **结构化状态空间模型**：S4 把状态矩阵参数化为“对角加低秩”（DPLR）以便稳定高效地计算
  - **二阶优化器**：K-FAC、Shampoo、Fisher 的对角加低秩近似
  - **注意力的线性化**：低秩加稀疏的注意力近似

## 注意事项

  - 数值稳定：当 $D$ 的某些元素很小时，$D^{-1}$ 很大，Woodbury 公式可能不稳定；用 Cholesky 或 QR
    实现更稳
  - 正定性：$D+UU^\\top$ 在 $D\\succ0$ 时总是正定；$D-UU^\\top$ 需检验
  - 是否真的低秩：看奇异值谱是否快速衰减

## Reference

  - Golub & Van Loan, *Matrix Computations*, Section 2.1.5
  - Tipping & Bishop (1999). Probabilistic Principal Component Analysis
  - [Woodbury matrix identity -
    Wikipedia](https://en.wikipedia.org/wiki/Woodbury_matrix_identity)
