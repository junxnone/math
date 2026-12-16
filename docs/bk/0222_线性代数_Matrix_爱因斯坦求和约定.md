-----

| Title     | 线性代数 Matrix 爱因斯坦求和约定                                |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-16T10:03:07Z`                              |
| Updated @ | `2026-12-16T10:03:07Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/222) |

-----

# 爱因斯坦求和约定

爱因斯坦求和约定规定：同一项中重复出现的下标默认对其求和，省略 $\\sum$ 符号。它让张量、矩阵运算的公式简洁清晰，也是
`numpy.einsum`、`torch.einsum` 的语法基础。求和符号见
[求和符号与连乘符号](0185_Math_求和符号与连乘符号.md)。

## 规则

  - **重复下标**（出现两次）：求和，称为“哑指标”，可换成任意字母
  - **自由下标**（出现一次）：结果的下标，等式两边必须一致
  - 同一下标在一项中不能出现三次以上

例（矩阵与向量乘法）：

$$ y\_i=A\_{ij}x\_j\\ \\Longleftrightarrow\\ y\_i=\\sum\_jA\_{ij}x\_j $$

其中 $i$ 是自由下标，$j$ 是哑指标（见 [矩阵乘积](0027_线性代数_Matrix_矩阵乘积.md)）。

## 常见运算写法

| 运算    | 爱因斯坦写法                      | einsum 字符串     |
| ----- | --------------------------- | -------------- |
| 内积    | $s=a\_ib\_i$                | `i,i->`        |
| 外积    | $C\_{ij}=a\_ib\_j$          | `i,j->ij`      |
| 矩阵乘法  | $C\_{ik}=A\_{ij}B\_{jk}$    | `ij,jk->ik`    |
| 转置    | $B\_{ji}=A\_{ij}$           | `ij->ji`       |
| 迹     | $\\mathrm{tr}A=A\_{ii}$     | `ii->`         |
| 逐元素乘  | $C\_{ij}=A\_{ij}B\_{ij}$    | `ij,ij->ij`    |
| 批量矩阵乘 | $C\_{bik}=A\_{bij}B\_{bjk}$ | `bij,bjk->bik` |
| 按行求和  | $s\_i=A\_{ij}$              | `ij->i`        |

表中列出运算、数学写法与代码写法。`->`
右边是输出下标，出现在输入而不在输出的下标被求和。结论：先写出每个输出元素等于哪些输入元素的乘积和，就能直接写出对应的
`einsum`。哈达玛积与内积的区别见 [哈达玛积](0028_线性代数_Matrix_哈达玛乘积.md)。

## 例子：注意力

$$ S\_{bhqk}=Q\_{bhqd}K\_{bhkd},\\qquad O\_{bhqd}=P\_{bhqk}V\_{bhkd} $$

其中 $b$ 批次，$h$ 头，$q,k$ 查询与键的位置，$d$ 特征维。重复下标 $d$（第一式）和 $k$（第二式）被求和：

``` python
S = torch.einsum('bhqd,bhkd->bhqk', Q, K)
O = torch.einsum('bhqk,bhkd->bhqd', P, V)
```

## 好处

  - **简洁**：多下标张量缩并一目了然（见 [张量基础](0047_线性代数_张量基础.md)）
  - **不易出错**：下标对应关系明确，避免转置与 `reshape` 的混乱
  - **可优化**：`opt_einsum` 等库根据下标自动选择最优缩并顺序，复杂度可以从 $O(n^6)$ 降到 $O(n^4)$

## 注意事项

  - 上下标约定：在广义相对论中，约定是一个上标和一个下标重复才求和，书写区分协变与逆变；机器学习中通常都用下标
  - 与 $\\delta\_{ij}$：$A\_{ij}\\delta\_{jk}=A\_{ik}$，克罗内克 delta
    起到“换名字”的作用
  - 内存开销：einsum 的中间结果可能很大，需要关注缩并顺序

## 应用

  - 张量网络、量子多体物理的收缩
  - 深度学习框架中的各类线性层、注意力、卷积（等价于特定下标模式）
  - 物理中的应力、应变张量（见 [矩阵微积分](0128_线性代数_Matrix_矩阵微积分.md)）

## Reference

  - Einstein, A. (1916). The Foundation of the General Theory of
    Relativity
  - [Einstein notation -
    Wikipedia](https://en.wikipedia.org/wiki/Einstein_notation)
  - [numpy.einsum
    文档](https://numpy.org/doc/stable/reference/generated/numpy.einsum.html)
