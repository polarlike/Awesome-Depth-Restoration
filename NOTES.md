# 论文研读

[English](NOTES.en.md)　·　**简体中文**　　|　　[传感器索引](README.zh-CN.md)　·　[数据集](#数据集)　·　[参考文献](references.bib)

## 年度索引

| 年份 | 论文 | 出处 | 传感器 | 任务 |
| --- | --- | --- | --- | --- |
| **[2026](#2026)** | [LFRD²†](#paper-lfrd-cf) | IJCV | iToF | 屏下深度恢复 |
|  | [DEPTHOR++](#paper-depthor-plus) | TPAMI（在线） | dToF | 异常测距识别 |
|  | [PriorDA](#paper-priorda) | ICLR | LiDAR | 实测低分辨率深度恢复 |
|  | [SIMPC](#paper-simpc) | ICML | LiDAR | 镜像点一致性去噪 |
| **[2025](#2025)** | [LFRD²](#paper-lfrd) | ICCV | iToF | 屏下深度恢复 |
|  | [GIGA-ToF](#paper-giga) | ICCV | iToF | 跨帧图融合 |
|  | [DEPTHOR](#paper-depthor) | ICCV | dToF | 稀疏测距增强 |
|  | [SVDC](#paper-svdc) | CVPR | dToF | 视频深度补全 |
|  | [U-CAN](#paper-ucan) | NeurIPS | LiDAR | 无监督点云去噪 |
| **[2024](#2024)** | [MTDNet](#paper-mtdnet) | ECCV | iToF | 多帧多径校正 |
|  | [BimodalPS](#paper-bimodalps) | TPAMI | 结构光 | 相移条纹多径分离 |
|  | [RDFC-GAN](#paper-rdfc-gan) | TPAMI | 结构光 | 平面约束与室内补全 |
|  | [PPFT](#paper-ppft) | CVPR | 主动双目 | 偏振引导深度增强 |
|  | [P2P-Bridge](#paper-p2p-bridge) | ECCV | LiDAR | 移动扫描点云去噪 |
| **[2023](#2023)** | [UD-ToFnet](#paper-udtof) | TPAMI | iToF | 屏下深度恢复 |
|  | [DVSR / HVSR](#paper-dvsr) | CVPR | dToF | 视频深度超分辨率 |
|  | [Cai 等](#paper-cai) | ICCV | 主动双目 | 透明物体深度修复 |
|  | [Project to Adapt](#paper-project-to-adapt) | IJCV | LiDAR | 投影伪影与稀疏补全 |
| **[2022](#2022)** | [RADU](#paper-radu) | CVPR | iToF | 沿相机射线去噪 |
|  | [RDF-GAN](#paper-rdf-gan) | CVPR | 结构光 | 室内深度补全 |

## 2026

<a name="paper-lfrd-cf"></a>

### LFRD²† · 指数记忆与单步递推

[IJCV 2026](https://doi.org/10.1007/s11263-026-03074-w)

LFRD²（ICCV 2025）采用幂律核对历次深度增量加权。每次修正的权重衰减速率取决于它与当前迭代的间隔。因此，直接计算历史项时，每一轮都需要重新遍历此前的深度增量。

LFRD²†（IJCV 2026）引入 Caputo–Fabrizio 导数，以指数核刻画历史增量的衰减。网络为每个像素预测阶数 $\alpha$，并在迭代过程中保持该值不变。这样，同一像素上所有历史增量的权重每轮都乘以相同的衰减系数 $r$。设 $u_t$ 为第 $t$ 轮的深度估计，取单位步长时，记忆变量 $m_t$ 满足下列递推关系。

```math
m_t=r\,m_{t-1}+\frac{1-r}{\alpha}(u_t-u_{t-1}),\qquad r=e^{-\alpha/(1-\alpha)},\quad m_0=0.
```

**一张记忆图即可记录历次修正的加权和。** 展开递推式，最近三次增量的相对权重依次为 $1, r, r^2$。由于衰减比例相同，模型只需对上一轮的加权和做一次缩放，再加入本轮的修正。固定图像分辨率时，计算 $T$ 轮历史项的总开销由 $O(T^2)$ 降至 $O(T)$，历史项所需的存储空间不随迭代次数增长。

<a name="paper-depthor-plus"></a>

### DEPTHOR++ · 异常测距识别

**TPAMI 2026（在线发表）**　[[论文](https://doi.org/10.1109/TPAMI.2026.3759378)] [[预印本](https://arxiv.org/abs/2509.26498)]

轻量级直接飞行时间相机可能在镜面附近返回数值有效却位置错误的距离。若将所有读数都视为可靠的尺度约束，补全网络会把局部错误传播到更大区域。DEPTHOR++ 在模拟训练数据时加入缺测、错位和异常值，并在推理前检查读数的可靠性。

```math
G_i=\tanh\!\left(\frac{|G_i^{\rm abs}-G_i^{\rm rel}|}{\delta}\right),\qquad A_i=G_i+S_i.
```

单目先验与传感器读数可以有不同的尺度，但通常保留物体的远近次序。模型比较同一采样点在两组深度中的排序分数，以 $\delta$ 控制差值的响应强度，再加入结构不一致分数 $S_i$。自适应阈值筛除可疑读数后，其余测量为稠密恢复提供尺度。

<a name="paper-priorda"></a>

### PriorDA · 实测低分辨率深度恢复

**ICLR 2026**　[[论文](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html)] [[代码](https://github.com/SpatialVision/Prior-Depth-Anything)]

单目预测能提供完整的相对几何，但不同区域的尺度偏差可能不同。PriorDA 在每个缺测位置 $q$ 附近寻找有效测量，以距离加权的方式拟合局部尺度 $s_q$ 与偏移 $t_q$。附近的实测点决定相对深度如何转换为有物理单位的距离。

```math
\widehat D(q)=s_q D_{\rm pred}(q)+t_q.
```

局部对齐得到的预填深度可能在邻域切换处不连续。模型把预填深度和图像几何信息送入条件网络进一步细化。这里按 ARKitScenes 中的移动激光雷达低分辨率输入归类，该方法也适用于稀疏点和区域缺失等其他观测形式。

<a name="paper-simpc"></a>

### SIMPC · 镜像点一致性去噪

**ICML 2026**　[[论文](https://proceedings.mlr.press/v306/zhang26il.html)] [[预印本](https://arxiv.org/abs/2605.26894)]

两次扫描同一表面时，采样位置并不一一对应。仅约束两个点集整体接近，仍可能允许局部点沿表面滑动。SIMPC 从噪声点 $x_i$ 预测位移 $d_i$，以去噪后的点为中心，将原始点映射到另一侧的对称位置，构造镜像点。

```math
\tilde x_i=x_i+2d_i,\qquad \mathcal L_{\rm MPC}=\sum_i\lVert\hat x_i-\bar x_i\rVert_2^2.
```

模型排除原始点后，在输入点云中为镜像点重新寻找邻域，并分别估计原始点与镜像点的去噪终点。上式约束两者重合。这样，每个点都获得了明确的对应关系，同时保留点集层面的几何约束。论文也用移动激光扫描数据检验这一通用方法。

[返回年度索引](#年度索引)

## 2025

<a name="paper-lfrd"></a>

### LFRD² · 分数阶反应扩散

[ICCV 2025](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)　·　[代码](https://github.com/wudiqx106/LFRD2)

LFRD² 将深度细化建模为反应扩散过程。在物体轮廓附近，图像上相邻的像素可能分属前景和背景。模型利用回波幅度、图像特征和采样偏移预测连续卷积的系数，使空间扩散能随局部结构调整。反应项以初始深度为约束，限制多轮传播引起的偏移。

论文中的“时间”指单幅深度图的迭代步。模型通过 Caputo 分数阶导数引入历次修正，并逐像素学习阶数 $\alpha$。采用 L1 格式离散后，滞后 $k$ 步的深度增量具有如下相对权重。

```math
w_k=(k+1)^{1-\alpha}-k^{1-\alpha},\qquad k=0,1,\ldots,\quad 0<\alpha<1.
```

**当前深度相同的像素，下一步的修正量仍可能不同。** 设两个像素的初始深度相同，其中一个先增大再等量减小，另一个始终保持原值。前者两次修正方向相反，但较近的一次权重更大，两者不会完全抵消。即使两个像素的深度再次相同，历史项仍保留着这一区别。

<a name="paper-giga"></a>

### GIGA-ToF · 跨帧图融合

**ICCV 2025**　[[论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf)] [[预印本](https://arxiv.org/abs/2506.23542)] [[代码](https://github.com/davidweidawang/GIGA-ToF)]

相机移动时，同一个表面点在相邻帧中的测距值会发生变化。即使找到了正确的对应点，直接平均深度仍会混入运动造成的距离差。GIGA-ToF 转而利用相对稳定的邻域关系，分别为原始测量的同相和正交分量建立像素图。

```math
\widehat W_{t-1}=A_t(W_{t-1}+I)A_t^{\mathsf T}.
```

设 $A_t$ 表示当前帧与上一帧的匹配权重，矩阵 $W_{t-1}$ 表示上一帧的邻接矩阵。单位矩阵项连接映射到同一点的像素，另一项连接映射到相邻点的像素。模型按置信度融合两帧的图，再用图拉普拉斯正则项约束当前帧，从而利用历史结构而保留当前的测距信息。

<a name="paper-depthor"></a>

### DEPTHOR · 稀疏测距增强

**ICCV 2025**　[[论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf)] [[代码](https://github.com/ShadowBbBb/Depthor)]

低分辨率传感器的每个分区覆盖多个彩色像素。当分区跨越前景和背景时，直接把同一读数铺满整个区域会模糊物体轮廓。DEPTHOR 将分区测量映射为稀疏深度点，由实测点约束尺度，彩色图像和单目先验补充空间结构。

```math
\widehat d(p)=\sum_{i=1}^{N}k_i(p)c_i.
```

模型为每幅图像预测一组非均匀深度区间。式中 $c_i$ 是区间中心，系数 $k_i(p)$ 是像素位置 $p$ 对该区间的权重。不同像素可以采用不同的组合，随后再依据多尺度邻域特征传播深度，使同一分区内的像素能够落在不同表面上。

<a name="paper-svdc"></a>

### SVDC · 视频深度补全

**CVPR 2025**　[[论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf)] [[代码](https://github.com/Lan1eve/SVDC)]

相邻帧能为缺测区域补充观测，但运动对齐稍有偏差，物体轮廓两侧的特征就可能被混合。SVDC 用不同大小的卷积核处理对齐后的多帧特征，再根据局部空间频率分配两条分支的权重。

```math
F_{\rm fused}=A\odot F_s+(1-A)\odot F_l.
```

注意力图 $A$ 在结构变化剧烈处提高小核分支 $F_s$ 的权重，在平坦处更多利用大核分支 $F_l$ 汇集信息。对于出现在两个重叠视频窗口中的同一帧，训练还约束两次预测相互一致，减少切换窗口时的深度跳变。

<a name="paper-ucan"></a>

### U-CAN · 无监督点云去噪

**NeurIPS 2025**　[[论文](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html)] [[项目](https://gloriasze.github.io/U-CAN/)]

同一物体的两组带噪点云缺少固定的采样顺序。U-CAN 学习每个点的多步位移，用最小代价的一一匹配建立点集之间的对应。记两次观测为 $P_a$ 和 $P_b$，对应的去噪输出为 $C_a$ 和 $C_b$，距离 $D$ 采用地球移动距离。

```math
\begin{aligned}\mathcal L_{\rm N2N}&=D(C_a,P_b)+D(C_b,P_a),\\\mathcal L_{\rm DC}&=D(C_a,C_b).\end{aligned}
```

第一项让每个输出向另一组带噪观测学习，两组输出仍可能分别受各自目标中的噪声影响。第二项直接约束两个输出在几何上接近，促使网络保留两次观测共有的表面结构。论文在实测街景激光点云上展示了这一方法。

[返回年度索引](#年度索引)

## 2024

<a name="paper-mtdnet"></a>

### MTDNet · 多帧多径校正

**ECCV 2024**　[[论文](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf)] [[代码](https://github.com/gtdong-ustc/multi-frame-tof-denoising)]

多径干扰会使局部测距产生系统偏差，散粒噪声则会引起随机波动。MTDNet 从深度和回波幅度中提取多尺度特征，分别计算同一帧内的相似性和相邻帧间的对应关系，为两类误差提供不同的校正依据。

```math
C(x,x')=\frac{1}{d^2} F_t(x)^{\mathsf T} F_{t+1}(x').
```

式中 $F_t$ 表示所选尺度的特征，参数 $d$ 用于归一化。将第二个特征换成同帧特征即可构造帧内相关。网络在多尺度上结合两种相关性预测残差和置信度，先校正多径偏差，再预测局部滤波核，减少散粒噪声对表面细节的干扰。

<a name="paper-bimodalps"></a>

### BimodalPS · 相移条纹多径分离

**TPAMI 2024**　[[论文](https://doi.org/10.1109/TPAMI.2022.3206265)]

在深度跳变处，一个相机像素可能同时接收来自两个投影位置的光。常规相移解码将两条光路合成一个相位，可能得到既不属于前景也不属于背景的深度。BimodalPS 将这种边界误差建模为两条光路的混合。

```math
z=a_1e^{\mathrm i\phi_1}+a_2e^{\mathrm i\phi_2},\quad |z|^2=a_1^2+a_2^2+2a_1a_2\cos(\phi_1-\phi_2).
```

上式用两个相量简化描述这一机制，其中 $a_j$ 和 $\phi_j$ 分别为调制幅度和相位。合成信号的强度随相位差改变，包含了相长与相消的信息。利用多次投影下这种变化，可以分离两条光路的贡献，分别恢复前后景距离。

<a name="paper-rdfc-gan"></a>

### RDFC-GAN · 平面约束与室内补全

**TPAMI 2024**　[[论文](https://doi.org/10.1109/TPAMI.2024.3388004)] [[预印本](https://arxiv.org/abs/2306.03584)] [[代码](https://github.com/midea-ai/RDFC-GAN)]

室内墙面和地板常出现成片缺测，空洞中心缺少邻域深度，彩色纹理又未必对应几何起伏。RDFC-GAN 的几何分支利用曼哈顿世界假设约束主要平面法向，生成分支通过彩色与深度之间的循环映射补充局部结构。

```math
\mathcal L_{\rm RGB}=\lVert G_r(G(d_{\rm raw},r))-r\rVert_1.
```

上式取循环损失中的彩色图像重建项。生成器 $G$ 由原始深度和彩色图像 $r$ 估计稠密深度，反向映射 $G_r$ 再重建彩色图像。该约束促使深度表示保留跨模态结构，平面法向则为缺少实测点的大面积区域提供方向约束。

<a name="paper-ppft"></a>

### PPFT · 偏振引导深度增强

**CVPR 2024**　[[论文](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf)] [[代码](https://github.com/lastbasket/Polarization-Prompt-Fusion-Tuning)] [[数据](https://github.com/Junggy/HAMMER-dataset)]

镜面和透明表面常使主动深度测量失效。偏振状态与表面法向相关，但这种关系还受观察方向影响。PPFT 将四个方向的偏振强度 $I$、线偏振角、线偏振度和视线方向 $V$ 拼接成提示，给已有深度补全网络提供额外的几何线索。

```math
P=\mathrm{concat}(I,\phi,\rho,V).
```

空间分支将偏振信息注入深度特征，通道分支再依据主干特征更新提示。论文在 HAMMER 上分别处理 D435 主动双目、L515 直接飞行时间和 Helios 间接飞行时间的深度图，每次只使用一种深度输入。

<a name="paper-p2p-bridge"></a>

### P2P-Bridge · 移动扫描点云去噪

**ECCV 2024**　[[论文](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf)] [[代码](https://github.com/matvogel/P2P-Bridge)]

即使两组点云已经配准，同一数组下标也可能对应两个不同的表面。若直接按下标构造中间状态，部分点会在不相关的表面之间移动。P2P-Bridge 在训练时先为点数相同的带噪块和参考块寻找总欧氏距离最小的一一匹配。

```math
\pi^*=\underset{\pi\in S_N}{\arg\min}\sum_{i=1}^N\lVert x_T^i-x_0^{\pi(i)}\rVert_2.
```

式中 $S_N$ 是所有排列的集合。按最优对应关系重排参考点后，模型在两个点集之间采样中间状态，学习逐步恢复表面位置。推理从实测点云出发，参考点只在训练时用于构建对应关系，彩色图像特征可作为附加条件。

[返回年度索引](#年度索引)

## 2023

<a name="paper-udtof"></a>

### UD-ToFnet · 复数域恢复与深度细化

[TPAMI 2023](https://doi.org/10.1109/TPAMI.2022.3209905)　·　[数据](https://github.com/wudiqx106/UD-ToF-Dataset)

显示面板会衰减回波并引入模糊，影响相位估计。对于调制频率为 $f$ 的间接飞行时间相机，沿视线的距离 $d$ 由包裹相位 $\phi$ 和整周期数 $k$ 共同决定，其中 $c$ 为光速。

```math
d=\frac{c}{4\pi f}\,(\phi+2\pi k).
```

**高频测量提供精细的距离估计，低频测量帮助消除周期歧义。** 调制频率越高，同一相位扰动引起的测距偏差越小，但无模糊量程 $c/(2f)$ 也越短。UD-ToFnet 用复值网络对 100 MHz 原始测量去噪、去模糊，再借助 20 MHz 测量确定高频相位的周期数。

解包裹后，多尺度深度增强模块将特征按通道分为四组。其中三组分别通过 3×3、5×5 和 7×7 卷积提取不同范围的结构信息，第四组保留原始特征。融合这些特征后，网络可以同时利用局部轮廓和周围表面的深度关系来修复几何细节。

<a name="paper-dvsr"></a>

### DVSR / HVSR · 视频深度超分辨率

**CVPR 2023**　[[论文](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf)] [[代码](https://github.com/facebookresearch/DVSR)] [[项目](https://zhsun0357.github.io/consistent_dtof_video/)]

一个测距分区可能同时接收前景和背景的回波。单个深度值容易丢失较弱的峰，而直方图能保留两组到达时间，却无法确定各自对应的像素。DVSR 借助彩色视频传播低分辨率深度特征，HVSR 进一步使用压缩直方图。

```math
\mathcal D(h,\widehat h)=\lVert C_h-C_{\widehat h}\rVert_1.
```

HVSR 将预测深度块重新投影为直方图，比较实测或模拟直方图 $h$ 与预测直方图的累积分布。式中 $C$ 表示累积分布函数。分布差异为置信度估计提供依据，彩色轮廓与相邻帧则帮助确定不同距离在图像中的空间归属。

<a name="paper-cai"></a>

### Cai 等 · 透明物体深度修复

**ICCV 2023**　[[论文](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf)]

相机透过玻璃测得的深度可能来自后方物体。直接把这些点作为玻璃表面的观测，会使多帧重建出现错层。作者先根据掩码排除透明区域，将其余可信深度反投影成背景点云。式中 $K$ 是相机内参矩阵。

```math
P(u,v)=d(u,v)\,K^{-1}[u,v,1]^{\mathsf T}.
```

相邻视角的彩色特征按候选深度重投影，形成平面扫描代价体。背景点云提供绝对尺度，多视角匹配提供表面位置线索。训练阶段再引入法向约束，使连续帧预测的局部朝向更一致。这里的主动双目指实拍深度来自 D435i。

<a name="paper-project-to-adapt"></a>

### Project to Adapt · 投影伪影与稀疏补全

**IJCV 2023**　[[论文](https://link.springer.com/article/10.1007/s11263-022-01726-1)]

激光雷达可能看见被相机前景遮挡的背景点。把这些点投影到彩色图像后，近处物体内部就会出现较远的深度。作者在 CARLA 中模拟两个传感器的视点差异和稀疏采样方式，使训练输入也包含这类投影伪影。

```math
d_m=\min_{q\in W_p}d(q),\qquad d_m\le d(p)\le d_m+\theta.
```

真实数据上的监督来自筛选后的稀疏测量。局部窗口 $W_p$ 内最近的有效深度为 $d_m$，阈值 $\theta$ 表示允许的表面厚度。只保留区间内的点，可以减少背景误投对监督的干扰。该筛选依赖邻域内存在可信前景点这一条件。

[返回年度索引](#年度索引)

## 2022

<a name="paper-radu"></a>

### RADU · 沿相机射线去噪

**CVPR 2022**　[[论文](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf)] [[代码](https://github.com/schellmi42/RADU)]

图像上的相邻像素可能分属相距很远的两个表面。RADU 先将飞行时间测量反投影到三维空间，再通过点卷积估计特征和测距修正量。三维邻域由当前点的位置决定，因此会随深度的修正而变化。

```math
p_j^{\mathrm{out}}=p_j^{\mathrm{in}}+\alpha\tanh(s_j)\,r_j.
```

对第 $j$ 个点，网络预测标量 $s_j$，沿相机射线 $r_j$ 移动该点，步长由 $\alpha$ 限制。这一约束把位置修正限定在测距方向上。每轮更新都能改变点与邻域的三维关系，同时保持原来的像素对应。

<a name="paper-rdf-gan"></a>

### RDF-GAN · 室内深度补全

**CVPR 2022**　[[论文](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf)] [[代码](https://github.com/midea-ai/RDFC-GAN)]

随机抽取稀疏点通常会在空洞附近留下可用观测，真实室内相机却可能在反光或弱回波表面连续失效。RDF-GAN 在训练时模拟成片缺测，用局部分支恢复有邻域支持的深度，并通过彩色引导的生成分支估计较大空洞中的结构。

```math
\widehat d=\frac{e^{c_l}d_l+e^{c_f}d_f}{e^{c_l}+e^{c_f}}.
```

两个分支分别预测深度 $d_l$ 和 $d_f$，同时输出置信度分数 $c_l$ 和 $c_f$。归一化后，两项权重之和为一。模型能够在每个像素调整对局部测量和彩色结构的依赖，避免对整幅图使用同一套融合比例。

[返回年度索引](#年度索引)

## 数据集

下表列出各论文使用的主要数据集。三篇屏下成像论文中，SUD-ToF 和 RUD-ToF 分别提供合成与实测屏下数据，FLAT 用于常规飞行时间深度去噪，NYUv2 和 DIML 用于深度超分辨率。

| 论文 | 任务 | 数据集与采集方式 |
| --- | --- | --- |
| [LFRD²†](#paper-lfrd-cf) | 屏下深度恢复 | SUD-ToF、RUD-ToF、FLAT、NYUv2、DIML |
| [DEPTHOR++](#paper-depthor-plus) | 异常测距识别 | Hypersim（模拟）、ZJU-L5、自采 dToF、Mirror3D-NYU 与 HAMMER（重采样） |
| [PriorDA](#paper-priorda) | 实测低分辨率深度恢复 | 实测低分辨率输入为 ARKitScenes、RGB-D-D，另含 NYUv2、ScanNet、ETH3D、DIODE、KITTI |
| [SIMPC](#paper-simpc) | 镜像点一致性去噪 | PUNet、PCNet（合成噪声），Paris-Rue-Madame、Kinect（实测） |
| [LFRD²](#paper-lfrd) | 屏下深度恢复 | SUD-ToF、RUD-ToF、FLAT、NYUv2 |
| [GIGA-ToF](#paper-giga) | 跨帧图融合 | DVToF（合成）、Kinect v2 实采序列 |
| [DEPTHOR](#paper-depthor) | 稀疏测距增强 | Hypersim（模拟）、ZJU-L5、自采 dToF |
| [SVDC](#paper-svdc) | 视频深度补全 | TartanAir、Dynamic Replica、MIPI、DyDToF（模拟稀疏测距） |
| [U-CAN](#paper-ucan) | 无监督点云去噪 | PUNet（合成噪声）、Paris-Rue-Madame（实测） |
| [MTDNet](#paper-mtdnet) | 多帧多径校正 | ToF-FlyingThings3D、Cornell Box、HAMMER |
| [BimodalPS](#paper-bimodalps) | 相移条纹多径分离 | 双光路仿真与自采相移结构光场景 |
| [RDFC-GAN](#paper-rdfc-gan) | 平面约束与室内补全 | NYU-Depth V2（Kinect v1）、SUN RGB-D（多设备） |
| [PPFT](#paper-ppft) | 偏振引导深度增强 | HAMMER（D435、L515、Helios 分别输入），NYU-Depth V2 用于主干预训练 |
| [P2P-Bridge](#paper-p2p-bridge) | 移动扫描点云去噪 | ScanNet++、ARKitScenes（实测），PU-Net、PC-Net（合成噪声） |
| [UD-ToFnet](#paper-udtof) | 屏下深度恢复 | SUD-ToF、RUD-ToF、FLAT |
| [DVSR / HVSR](#paper-dvsr) | 视频深度超分辨率 | TartanAir、Replica、DyDToF（模拟观测） |
| [Cai 等](#paper-cai) | 透明物体深度修复 | 自建 Blender 透明物体序列、RealSense D435i 实拍序列 |
| [Project to Adapt](#paper-project-to-adapt) | 投影伪影与稀疏补全 | CARLA（仿真）、KITTI 深度补全（实测） |
| [RADU](#paper-radu) | 沿相机射线去噪 | Agresti S1–S5、FLAT、Cornell-Box |
| [RDF-GAN](#paper-rdf-gan) | 室内深度补全 | NYU-Depth V2（Kinect v1）、SUN RGB-D（多设备） |

[返回年度索引](#年度索引)
