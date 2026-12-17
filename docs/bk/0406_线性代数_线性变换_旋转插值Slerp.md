-----

| Title     | 线性代数 线性变换 旋转插值Slerp                                 |
| --------- | --------------------------------------------------- |
| Created @ | `2026-12-17T01:05:23Z`                              |
| Updated @ | `2026-12-17T01:05:23Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/math/issues/406) |

-----

# 旋转插值 Slerp

在两个朝向之间平滑过渡（动画、相机路径、机器人轨迹）需要**旋转插值**。对旋转矩阵或欧拉角直接线性插值得到的是非旋转矩阵或不均匀的运动。**Slerp**（Spherical
Linear intERPolation，球面线性插值）在单位四元数的三维球面上沿大圆弧以**匀角速度**插值。四元数见
[四元数与三维旋转](0016_线性代数_线性变换_四元数与三维旋转进阶.md)。

## 为什么不能线性插值

  - **旋转矩阵**
    $R(t)=(1-t)R\_0+tR\_1$：结果一般不是正交矩阵（中间会缩小长度、产生剪切），需要再正交化，且角速度不均匀
  - **欧拉角**线性插值：路径依赖于轴顺序，在万向锁附近扭曲，路径不是最短旋转（见
    [欧拉角与万向锁](0404_线性代数_线性变换_欧拉角与万向锁.md)）
  - **单位四元数的线性插值（Lerp）**
    $\\mathbf{q}(t)=(1-t)\\mathbf{q}\_0+t\\mathbf{q}\_1$
    再归一化（**Nlerp**）：路径正确（沿同一大圆）但**角速度不恒定**（中间快、两端慢），$\\Delta$
    角较大时差别明显，但计算便宜

## 四元数与 $S^3$

单位四元数 $\\mathbf{q}=(w,x,y,z)$，$\\lVert\\mathbf{q}\\rVert=1$ 构成四维空间的单位球面
$S^3$。旋转角为 $\\theta$、轴 $\\hat{\\mathbf{n}}$ 的旋转对应
$\\mathbf{q}=\\bigl(\\cos\\frac\\theta2,\\hat{\\mathbf{n}}\\sin\\frac\\theta2\\bigr)$（见
[轴角与罗德里格斯公式](0405_线性代数_线性变换_轴角与罗德里格斯公式.md)）。**双覆盖**：$\\mathbf{q}$ 与
$-\\mathbf{q}$ 表示同一旋转。$S^3$ 上两点的**测地线**（最短路径）是过两点的**大圆弧**；球面上的角度
$\\Omega$（两个四元数之间）是旋转角的**一半**。

## Slerp 公式

$$
\\mathrm{Slerp}(\\mathbf{q}\_0,\\mathbf{q}\_1;t)=\\frac{\\sin\\bigl((1-t)\\Omega\\bigr)}{\\sin\\Omega},\\mathbf{q}\_0+\\frac{\\sin(t\\Omega)}{\\sin\\Omega},\\mathbf{q}\_1,\\qquad\\cos\\Omega=\\mathbf{q}\_0\\cdot\\mathbf{q}\_1,\\
\\ t\\in\[0,1\] $$

其中 $\\Omega=\\arccos(\\mathbf{q}\_0\\cdot\\mathbf{q}\_1)$ 是两个单位四元数（视为
$\\mathbb{R}^4$ 中的向量）的夹角，$t$ 是插值参数。性质：

  - $t=0$ 给出 $\\mathbf{q}\_0$，$t=1$ 给出 $\\mathbf{q}\_1$，结果始终是**单位**四元数
  - **恒定角速度**：$\\frac{d}{dt}\\angle\\bigl(\\mathbf{q}\_0,\\mathrm{Slerp}(t)\\bigr)=\\Omega$
    为常数，对应旋转角以匀速变化（见
    [三角函数与恒等式](0182_Math_三角函数与恒等式.md)、[内积与夹角](0212_线性代数_Vector_内积与夹角.md)）
  - 等价的指数形式：$\\mathrm{Slerp}(\\mathbf{q}\_0,\\mathbf{q}\_1;t)=\\mathbf{q}\_0,\\bigl(\\mathbf{q}\_0^{-1}\\mathbf{q}\_1\\bigr)^t$，其中
    $\\mathbf{q}^t=\\exp\\bigl(t\\ln\\mathbf{q}\\bigr)$：把相对旋转
    $\\mathbf{q}\_0^{-1}\\mathbf{q}\_1$（轴角
    $(\\hat{\\mathbf{n}},\\theta)$）按比例缩放为轴角
    $(\\hat{\\mathbf{n}},t\\theta)$ 后再复合（见
    [矩阵对数与平方根](0246_线性代数_Matrix_矩阵函数与矩阵指数_矩阵对数与平方根.md)）
  - **轨迹是 $SO(3)$ 上的测地线**，旋转轴固定，只是角度匀速增加

**推导（二维）**：设 $\\mathbf{q}(t)=a(t)\\mathbf{q}\_0+b(t)\\mathbf{q}\_1$，要求
$\\mathbf{q}(t)$ 与 $\\mathbf{q}\_0$ 的夹角为 $t\\Omega$、与 $\\mathbf{q}\_1$
夹角 $(1-t)\\Omega$。解两个内积方程得上式（用平面内两个向量的正弦定理）。

## 注意事项

1.  **取最短路径**：若 $\\mathbf{q}\_0\\cdot\\mathbf{q}\_1\<0$，则
    $\\Omega\>\\frac\\pi2$，插值会走“远路”（旋转超过 $180^\\circ$）。因为
    $\\mathbf{q}\_1$ 与 $-\\mathbf{q}\_1$ 表示同一旋转，**先取
    $\\mathbf{q}\_1\\leftarrow-\\mathbf{q}\_1$**（使点积为正）再插值，走短弧
2.  **小角度退化**：$\\Omega\\to0$ 时 $\\sin\\Omega\\to0$，公式 $0/0$，退化为
    Nlerp（线性插值后归一化）：$\\mathrm{Lerp}$ 在 $\\Omega\<10^{-3}$ 时足够精确
3.  $\\Omega=\\pi$（对径点）时 $\\sin\\Omega=0$，插值不唯一
4.  浮点误差：$\\arccos$ 的参数夹到 $\[-1,1\]$

## 例子

$\\mathbf{q}\_0=(1,0,0,0)$（无旋转），$\\mathbf{q}\_1=\\bigl(\\cos45^\\circ,0,0,\\sin45^\\circ\\bigr)$（绕
$z$ 轴 $90^\\circ$）。$\\Omega=45^\\circ$，$t=\\frac12$：系数
$\\frac{\\sin22.5^\\circ}{\\sin45^\\circ}=0.541$
对两个四元数各一个：$\\mathbf{q}=0.541\\bigl(1,0,0,0\\bigr)+0.541\\bigl(0.707,0,0,0.707\\bigr)=(0.924,0,0,0.383)=(\\cos22.5^\\circ,0,0,\\sin22.5^\\circ)$，即绕
$z$ 轴转 $45^\\circ$ ✓ ——恰好是 $0^\\circ$ 与 $90^\\circ$ 的中点。

## 对比

| 方法                                         | 路径        | 角速度      | 计算         | 备注              |
| ------------------------------------------ | --------- | -------- | ---------- | --------------- |
| Slerp                                      | 测地线（最短）   | **恒定**   | 三角函数，较贵    | 标准选择            |
| Nlerp                                      | 同一大圆      | 不恒定（中间快） | 便宜（加法+归一化） | 小角度或游戏中常用       |
| 欧拉角线性插值                                    | 依赖轴顺序，非最短 | 不均匀      | 最便宜        | 万向锁、不推荐         |
| 矩阵线性 + 正交化                                 | 近似        | 不均匀      | 贵          | 不推荐             |
| 李代数插值 $R\_0\\exp(t\\log(R\_0^\\top R\_1))$ | 测地线       | 恒定       | 指数/对数映射    | 与 Slerp 等价（对旋转） |

表中依次为方法、路径、角速度、计算与备注。

## 多个关键帧：Squad

经过一串关键旋转 $\\mathbf{q}\_0,\\mathbf{q}\_1,\\dots$，逐段 Slerp
在关键帧处角速度**不连续**（一阶不连续）。**Squad**（Spherical and
Quadrangle）用类似三次样条的方式，构造 $C^1$ 连续的曲线（见 [样条](0367_数值计算_插值与拟合_样条.md)）：

$$
\\mathrm{Squad}(t)=\\mathrm{Slerp}\\bigl(\\mathrm{Slerp}(\\mathbf{q}*i,\\mathbf{q}*{i+1};t),\\
\\mathrm{Slerp}(\\mathbf{s}*i,\\mathbf{s}*{i+1};t);\\ 2t(1-t)\\bigr) $$

其中 $\\mathbf{s}\_i$ 是由相邻关键帧算出的控制四元数。另有 SQUAD、SLERP 的 B 样条/Bézier 推广（de
Casteljau 球面版本）。

## 在更一般的流形上

Slerp 是黎曼流形上**测地线插值**的特例：球面上
$\\mathrm{Exp}\_p\\bigl(t,\\mathrm{Log}\_p(q)\\bigr)$（见
[流形与切空间](0422_微积分_微分几何_流形与切空间.md)、[黎曼度量](0423_微积分_微分几何_黎曼度量.md)）。同样的思想用于
$SE(3)$ 刚体运动插值（ScLERP，螺旋运动）、对称正定矩阵（Log-Euclidean 插值，见
[矩阵对数与平方根](0246_线性代数_Matrix_矩阵函数与矩阵指数_矩阵对数与平方根.md)）、生成模型中球面插值隐变量（高维高斯采样的范数集中，线性插值会离开“薄壳”，球面插值更好，见
[高维概率与维数灾难](0273_概率论_高维概率与维数灾难.md)）。

## 应用

  - 计算机动画、骨骼动画的关节旋转混合（blend）、游戏摄像机平滑转向
  - 机器人与无人机的姿态轨迹规划、虚拟现实的头部追踪平滑（预测/插值）
  - 视频稳像、相机路径插值、神经渲染中的相机轨迹
  - 3D 重建中的位姿平均（四元数加权平均 = 求 $\\sum
    w\_i\\mathbf{q}\_i\\mathbf{q}\_i^\\top$ 的最大特征向量，见
    [瑞利商](0231_线性代数_特征值与特征向量_瑞利商.md)）

## Reference

  - Shoemake, K. (1985). Animating Rotation with Quaternion Curves
  - Dam, Koch & Lillholm (1998). Quaternions, Interpolation and
    Animation
  - [Slerp - Wikipedia](https://en.wikipedia.org/wiki/Slerp)
