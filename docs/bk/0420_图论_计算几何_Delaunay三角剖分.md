-----

| Title     | 图论 计算几何 Delaunay三角剖分                                |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-17T01:06:08Z`                              |
| Updated @ | `2026-12-17T01:06:08Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/420) |

-----

# Delaunay 三角剖分

给定平面上的点集，把它们连成三角形网格有很多种方式。**Delaunay
三角剖分**是其中质量最好的一种：它**最大化所有三角形的最小角**，避免出现又细又长的“尖”三角形，因此是网格生成、插值与地形建模的标准选择。平面图概念见
[平面图](0123_图论_平面图.md)。

## 定义

点集 $S$ 的三角剖分 $\\mathcal{T}$ 是以 $S$ 为顶点、边不相交的极大平面图。**Delaunay
条件（空圆性质）**：每个三角形的**外接圆内部不含 $S$
中任何其他点**。等价地：对每条内部边，两侧的两个三角形满足**局部
Delaunay 条件**（一个三角形的外接圆不包含另一个的对顶点）。若无四点共圆，Delaunay 三角剖分**唯一**。

| 性质     | 内容                                                                        |
| ------ | ------------------------------------------------------------------------- |
| 空圆     | 任一三角形的外接圆内无其他点                                                            |
| 最大化最小角 | 在所有三角剖分的角度序列（升序）的字典序中最大                                                   |
| 包含最近邻图 | 每点与其最近邻之间的边在剖分中；也包含欧氏最小生成树（见 [最小生成树](0116_图论_最小生成树.md)）                   |
| 三角形个数  | $n$ 个点，凸包上 $h$ 个点：$2n-2-h$ 个三角形，$3n-3-h$ 条边（欧拉公式，见 [平面图](0123_图论_平面图.md)） |
| 对偶图    | 是 **Voronoi 图**（每个点的“势力范围”剖分）                                             |

表中依次为性质与内容。**与 Voronoi 图的对偶**：Voronoi 图把平面分成每点的最近邻区域，两个点的 Voronoi
单元共享一条边当且仅当它们在 Delaunay 剖分中相连；Voronoi 顶点是 Delaunay
三角形外接圆的圆心。

## 判定：空圆测试（行列式）

点 $\\mathbf{d}$ 是否落在三角形
$\\mathbf{a},\\mathbf{b},\\mathbf{c}$（逆时针）的外接圆内，用行列式判断：

$$
\\det\\begin{pmatrix}a\_x-d\_x\&a\_y-d\_y&(a\_x-d\_x)^2+(a\_y-d\_y)^2\\b\_x-d\_x\&b\_y-d\_y&(b\_x-d\_x)^2+(b\_y-d\_y)^2\\c\_x-d\_x\&c\_y-d\_y&(c\_x-d\_x)^2+(c\_y-d\_y)^2\\end{pmatrix}\\
\\begin{cases}\>0&\\mathbf{d}\\
\\text{在圆内}\\=0&\\text{共圆}\\\<0&\\text{在圆外}\\end{cases} $$

其中前两列是相对 $\\mathbf{d}$ 的坐标，第三列是到 $\\mathbf{d}$ 的距离平方（见
[行列式](0003_线性代数_Determinant.md)）。几何来源是**抛物面提升**：把点 $(x,y)$
提升到 $(x,y,x^2+y^2)$，三维点集的**下凸包**投影回平面就是 Delaunay 三角剖分（见
[凸包](0417_图论_计算几何_凸包.md)）。圆与平面的相交对应提升面的平面，空圆等价于“下凸包的面”。这也说明
Delaunay 可以用凸包算法求。该行列式对近共圆点数值不稳，需要精确/自适应算术（Shewchuk 谓词）。

## 算法

| 算法                   | 复杂度                        | 思路                                                |
| -------------------- | -------------------------- | ------------------------------------------------- |
| **翻转（Lawson flip）**  | 最坏 $O(n^2)$                | 从任意三角剖分出发，对违反局部 Delaunay 的边翻转（对角线互换）；翻转使最小角不减，必终止 |
| **增量 Bowyer–Watson** | 期望 $O(n\\log n)$（随机顺序+点定位） | 逐点插入：找到外接圆含新点的所有三角形（“坏三角形”），删除形成空腔，把新点与空腔边界连接     |
| **分治**               | $O(n\\log n)$              | 按 $x$ 排序，递归剖分左右两半，沿“缝”合并                          |
| **Fortune 扫描线**      | $O(n\\log n)$              | 求 Voronoi 图，对偶得 Delaunay                          |
| 3D 凸包提升              | $O(n\\log n)$              | 抛物面提升 + 下凸包                                       |

表中依次为算法、复杂度与思路。理论下界 $\\Omega(n\\log n)$（可归约排序，见 [复杂度分析与大
O](0389_离散数学_复杂度分析与大O.md)）。一般 $d$ 维 Delaunay 最坏有
$O(n^{\\lceil d/2\\rceil})$ 个单形（三维的 Delaunay 四面体剖分可达 $O(n^2)$）。

## 例子：翻转

四边形 $ABCD$ 被对角线 $AC$ 分成三角形 $ABC$ 与 $ACD$。若 $D$ 在 $ABC$ 的外接圆内，则 $AC$ 不是局部
Delaunay 边，翻转成另一条对角线 $BD$，得到 $ABD$ 与 $BCD$。例：矩形
$A=(0,0),B=(2,0),C=(2,1),D=(0,1)$ 四点共圆，两种对角线都是 Delaunay；稍微把 $D$ 拉到
$(0.5,1)$，则圆内测试决定唯一的剖分。

## 约束与质量

  - **约束 Delaunay（CDT）**：必须包含指定的边（地形断层、多边形边界），在此约束下尽量满足 Delaunay
  - **精化（Delaunay refinement）**：Ruppert 算法/Chew 算法在不满足最小角要求处插入 Steiner
    点，生成质量有保证（最小角 $\\ge20.7^\\circ$ 等）的网格，用于有限元（见
    [有限差分法](0375_数值计算_常微分方程数值解_有限差分法.md)：FEM
    需要质量良好的网格）
  - **非欧距离、加权（Regular）三角剖分、球面 Delaunay**（地理）、**$\\alpha$-形状**（形状重建）

## 应用

  - **有限元/网格生成**：避免病态单元，保证数值求解器的精度与稳定（见
    [稀疏矩阵](0254_线性代数_Matrix_稀疏矩阵.md)）
  - **地形建模（TIN）与插值**：自然邻近插值、线性（重心坐标）插值；`scipy.interpolate.LinearNDInterpolator`、`matplotlib.tri`
  - **计算机图形/视觉**：点云表面重建（Ball Pivoting、Poisson 前处理）、人脸关键点三角网格（变形/换脸的仿射
    warping，见 [仿射变换](0228_线性代数_线性变换_仿射变换.md)）、立体匹配
  - **路径规划**（Voronoi/Delaunay 路线图）、最近邻查询（Voronoi
    点定位）、无线传感器网络的拓扑控制、**机器学习**：流形学习的邻域图、Delaunay
    邻域图用于聚类（见 [KD 树](0395_图论_树_KD树.md)：另一种最近邻结构）
  - 地理信息：设施选址、泰森多边形（Voronoi）覆盖区域划分

## Reference

  - de Berg et al., *Computational Geometry: Algorithms and
    Applications*, Chapter 9
  - Delaunay, B. (1934). Sur la sphère vide
  - Shewchuk, J. (1996). Triangle: Engineering a 2D Quality Mesh
    Generator and Delaunay Triangulator
  - [Delaunay triangulation -
    Wikipedia](https://en.wikipedia.org/wiki/Delaunay_triangulation)
  - [Voronoi diagram -
    Wikipedia](https://en.wikipedia.org/wiki/Voronoi_diagram)
