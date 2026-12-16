-----

| Title     | 线性代数 张量基础 张量收缩einsum                                |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:11:31Z`                              |
| Updated @ | `2026-12-16T10:11:31Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/252) |

-----

# 张量收缩 einsum

张量收缩（tensor contraction）是矩阵乘法的推广：对两个张量共有的若干个轴做“相乘再求和”。`einsum`
是描述收缩最方便的接口。语法约定见
[爱因斯坦求和约定](0222_线性代数_Matrix_爱因斯坦求和约定.md)，张量基础见
[张量基础](0047_线性代数_张量基础.md)。

## 定义

把张量 $\\mathcal{A}$ 与 $\\mathcal{B}$ 的某些轴配对，对每对轴的所有取值求和：

$$ C\_{i\_1\\cdots i\_p,k\_1\\cdots
k\_q}=\\sum\_{j\_1,\\dots,j\_r}A\_{i\_1\\cdots i\_p,j\_1\\cdots
j\_r},B\_{j\_1\\cdots j\_r,k\_1\\cdots k\_q} $$

其中 $i$ 是只在 $\\mathcal{A}$ 中出现的轴，$k$ 只在 $\\mathcal{B}$ 中出现，$j$
是被收缩（求和掉）的轴。结果的阶数为 $p+q$。特例：

  - $r=1$，$p=q=1$：矩阵乘法 $C\_{ik}=\\sum\_jA\_{ij}B\_{jk}$
  - 全部收缩（$p=q=0$）：内积 $\\sum\_jA\_jB\_j$
  - 同一张量内收缩：迹 $\\sum\_iA\_{ii}$
  - $r=0$：外积（没有求和）

## 用 einsum 表达

``` python
np.einsum('ij,jk->ik', A, B)            # 矩阵乘
np.einsum('bij,bjk->bik', A, B)         # 批量矩阵乘
np.einsum('bhqd,bhkd->bhqk', Q, K)      # 注意力打分
np.einsum('ijk,kl->ijl', T, M)          # 沿第三轴乘矩阵（模态积）
np.einsum('ii->', A)                    # 迹
```

规则：输入下标出现多次且不出现在输出里的被求和；输出里的下标按给定顺序排列。其中 `b` 批次、`h` 头、`q`/`k` 位置、`d`
特征维。

## 收缩与矩阵乘法的关系

任意收缩都能化为一次矩阵乘法：先把 $\\mathcal{A}$
的自由轴合成一个大轴、被收缩轴合成另一个（reshape/transpose），$\\mathcal{B}$
同理，然后做 GEMM，再把结果 reshape 回来：

$$ A\_{(I,J)},B\_{(J,K)}=C\_{(I,K)} $$

其中 $I,J,K$ 是对应轴的乘积长度，$A\_{(I,J)}$ 是把 $\\mathcal{A}$ 展开成 $|I|\\times|J|$
的矩阵（见
[矩阵乘积](0027_线性代数_Matrix_矩阵乘积.md)、[张量形状与广播](0251_线性代数_张量基础_张量形状与广播.md)）。这是
TTGT（Transpose-Transpose-GEMM-Transpose）方法，利用高度优化的 BLAS，代价是额外的转置与内存拷贝。

## 缩并顺序与复杂度

多个张量连乘时，两两收缩的顺序影响计算量，很多时候差好几个数量级：

| 顺序      | 例：$A\_{ij}B\_{jk}C\_{kl}$，尺寸 $n\\times n$ 与长条 $C$ |
| ------- | ------------------------------------------------- |
| $(AB)C$ | $O(n^3+n^2m)$                                     |
| $A(BC)$ | $O(n^2m+nm\\cdot n)$，$m\\ll n$ 时更省                |

表中以矩阵链为例，$m$ 是 $C$ 的列数。寻找最优缩并路径是 NP
难问题，实践中用启发式（贪心、动态规划）。`opt_einsum`、`np.einsum(...,
optimize=True)`、`torch.einsum` 会自动选择路径。结论：复杂网络下，缩并顺序决定了能否算得动。

## 在张量网络中的角色

张量网络（MPS、PEPS）把大张量写成小张量的收缩网络，每条边是一个被收缩的轴（键维度 $\\chi$），表示能力与计算量都由 $\\chi$
控制。Tucker/CP 分解的重构本身就是一连串收缩（见 [Tucker 与 CP
张量分解](0238_线性代数_张量基础_Tucker与CP张量分解.md)）。

## 应用

  - 深度学习：线性层、注意力、卷积（用 unfold 之后）、双线性层
  - 量子多体模拟、化学中的耦合簇
  - 图模型的变量消除、概率推断（求和–乘积）
  - 数据压缩：把权重表示为低秩张量乘积

## Reference

  - Orús (2014). A practical introduction to tensor networks
  - [opt\_einsum 文档](https://optimized-einsum.readthedocs.io/)
  - [Tensor contraction -
    Wikipedia](https://en.wikipedia.org/wiki/Tensor_contraction)
