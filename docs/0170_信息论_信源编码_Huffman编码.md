---
Title | 信息论 信源编码 Huffman编码
-- | --
Created @ | `2026-12-16T09:40:21Z`
Updated @| `2026-12-16T09:40:21Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/math/issues/170)

---
# Huffman 编码

Huffman 编码是一种经典的最优前缀码：给出现概率高的符号分配短码字、概率低的分配长码字，使平均码长最短。它是 [信源编码](0088_信息论_信源编码.md) 中无损压缩的基础，被用于 ZIP/gzip（DEFLATE）、JPEG、MP3 等格式。

## 前缀码与 Kraft 不等式

前缀码要求任何码字都不是另一个码字的前缀，这样解码无需分隔符、可以逐位即时解出。码长 $\ell_1,\dots,\ell_n$ 能构成二进制前缀码的充要条件是：

$$
\sum_{i=1}^{n}2^{-\ell_i}\le1
$$

其中 $\ell_i$ 是第 $i$ 个符号的码字长度（比特）。含义：每个长度为 $\ell$ 的码字占据二叉树中 $2^{-\ell}$ 的“容量”，总容量不能超过 1。

## 构造算法

1. 统计每个符号的概率 $p_i$，把每个符号作为一个叶子节点
2. 取概率最小的两个节点合并为一个新节点，概率为两者之和
3. 重复第 2 步，直到只剩一个根节点
4. 从根出发，左分支记 0、右分支记 1，叶子的路径就是该符号的码字

例：符号 A、B、C、D、E 的概率为 0.4、0.2、0.2、0.1、0.1。

- 合并 D、E 得 0.2；再合并其中两个 0.2（如 C 与 DE）得 0.4
- 合并 B 与 0.4 得 0.6；最后合并 A 与 0.6 得 1.0
- 码字可取 A=`0`、B=`10`、C=`110`、D=`1110`、E=`1111`
- 平均码长 $=0.4\times1+0.2\times2+0.2\times3+0.1\times4+0.1\times4=2.2$ 比特

```mermaid
flowchart TD
    R((1.0)) -- 0 --> A[A 0.4]
    R -- 1 --> N1((0.6))
    N1 -- 0 --> B[B 0.2]
    N1 -- 1 --> N2((0.4))
    N2 -- 0 --> C[C 0.2]
    N2 -- 1 --> N3((0.2))
    N3 -- 0 --> D[D 0.1]
    N3 -- 1 --> E[E 0.1]
```

图中：方框是符号（叶子），圆圈是合并产生的内部节点，节点里的数字是概率；边上的 0/1 是分支标记，从根到叶子依次读出的比特就是码字。概率越大的符号离根越近，码字越短。

## 最优性与压缩界

设 $L=\sum_ip_i\ell_i$ 为平均码长，$H(X)=-\sum_ip_i\log_2p_i$ 为信源熵（见 [熵](0085_信息论_熵.md)），则 Huffman 码满足：

$$
H(X)\le L<H(X)+1
$$

其中：

- $p_i$：第 $i$ 个符号的概率；$\ell_i$：其码字长度
- 下界 $H(X)$：由香农信源编码定理给出，任何唯一可译码都不可能更短
- 上界 $H(X)+1$：按符号编码要求码长为整数，最多浪费 1 比特

在所有逐符号的前缀码中，Huffman 码的平均码长是最小的。上例中 $H(X)\approx2.122$ 比特，$L=2.2$，差距很小。

## 局限

- **整数码长**：当某个符号概率很高（如 0.99）时，理想码长 $-\log_2 p\approx0.014$，但 Huffman 至少要 1 比特，浪费显著；此时用成组编码或[算术编码](0171_信息论_信源编码_算术编码.md)
- **需要先验概率**：静态 Huffman 要两遍扫描并传输码表；自适应 Huffman 边读边更新树
- **不利用符号间相关性**：只用一阶统计，需配合预测、变换（如 LZ77、DCT）才能压缩序列数据
- 构造用堆实现，复杂度 $O(n\log n)$，$n$ 是符号数

## 应用

- DEFLATE（gzip、PNG、ZIP）：LZ77 之后用 Huffman 编码字面量和长度/距离
- JPEG：对量化后的 DCT 系数做游程加 Huffman 编码
- 范式 Huffman（canonical Huffman）：只存码长即可重建码表，解码更快，被广泛采用

## Reference

- Huffman, D. A. (1952). A Method for the Construction of Minimum-Redundancy Codes
- Cover & Thomas, *Elements of Information Theory*, Chapter 5
- [Huffman coding - Wikipedia](https://en.wikipedia.org/wiki/Huffman_coding)

