# 按年份读论文

**简体中文** · [English](NOTES.en.md)　　[按传感器浏览](README.md) · [引用文献](references.bib)

[2026](#2026)　·　[2025](#2025)　·　[2023](#2023)　·　[屏下深度恢复导读](#屏下深度恢复导读)

## 2026

### LFRD² · IJCV

[Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond](https://doi.org/10.1007/s11263-026-03074-w)

Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng

**如何高效更新迭代历史？**　会议版在每轮细化时显式汇总此前的深度变化。期刊版增加了基于 Caputo–Fabrizio 导数的方案，利用指数衰减核递推更新记忆。

假设每步保留一半记忆，两次深度修正分别为 +4 和 −1 毫米。第二步只需计算 0.5 × 4 − 1 = 1 毫米。这个例子说明了固定衰减率下的递推原理。单步递推指每次更新历史的方式，深度图本身仍可迭代多轮。

[出版方摘要](https://link.springer.com/article/10.1007/s11263-026-03074-w)报告了五个基准，涉及合成和真实屏下深度恢复、常规飞行时间相机去噪与深度超分辨率。作者现有代码仓库标注为会议版，期刊版的独立实现尚未核实。

## 2025

### LFRD² · ICCV

[Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)

Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia

**当前深度相同，迭代过程也相同吗？**　一个像素的深度先从 1000 毫米变为 990 毫米，又回到 1000 毫米。另一个像素始终保持 1000 毫米。两者的当前值相同，历次变化却不同。对变化量加权，可以保留这种差异。

屏下实验先用 UD-ToFnet 从原始测量构建初始深度，再迭代细化。论文第 3.2 节用 L1 格式离散 Caputo 导数，动态预测分数阶阶数。扩散项控制邻域信息交换，反应项把估计拉向初始深度，历史项汇总此前的修正。这里的时间指同一张图的迭代步。

主任务在 SUD-ToF 和 RUD-ToF 上评估。FLAT 用于常规去噪，NYUv2 用于深度超分辨率。不同任务的误差应分开比较。

[作者代码](https://github.com/wudiqx106/LFRD2) · [预印本](https://arxiv.org/abs/2511.01704)

## 2023

### UD-ToFnet · TPAMI

[Depth Restoration in Under-Display Time-of-Flight Imaging](https://doi.org/10.1109/TPAMI.2022.3209905)

Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia

**为什么在解算深度之前去噪？**　间接飞行时间相机根据调制光的相位差估计距离。光线往返都要穿过显示屏，回波会减弱。原始测量保留了幅度和相位信息，便于在计算深度前处理噪声与模糊。

对照论文图 5，100 MHz 的复数测量进入复值网络，20 MHz 的测量辅助相位解包裹。得到初始深度后，多尺度网络进一步细化深度图。合成数据集 SUD-ToF 用于模拟退化，真实数据集 RUD-ToF 来自有屏和无屏的配对采集。

[作者数据及读取脚本](https://github.com/wudiqx106/UD-ToF-Dataset) · [正式卷期](https://pubmed.ncbi.nlm.nih.gov/36155477/)。作者仓库沿用 2022 年标记，本页按 2023 年正式卷期归档。

## 屏下深度恢复导读

试想一只放在墙前的杯子。杯身的小幅起伏可能来自噪声，杯沿的深度跳变却对应两个真实表面。如果跨边界平均，杯子和墙之间就会多出一圈虚假的深度。

初读建议顺着三个问题读。先看 [2023 年的工作](#2023) 如何处理原始测量，再看 [2025 年的工作](#2025) 如何利用每次修正，最后看 [2026 年的工作](#2026) 怎样减少历史项的计算量。

### 整图误差下降，能说明边界保住了吗？

[会议论文表 5](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf) 在 RUD-ToF 上报告了以下消融结果，单位为毫米。

| 设置 | 平均绝对误差 | 均方根误差 |
| --- | ---: | ---: |
| 初始网络 | 17.29 | 31.11 |
| 细化时去掉分数阶项 | 17.00 | 30.99 |
| 完整模型 | **16.73** | **30.94** |

整套细化方法使平均绝对误差降低 **0.56 毫米**。只看后两行，保留分数阶项对应的差值为 **0.27 毫米**。

判断杯沿是否保真，还要沿同一条线比较输入、恢复结果与参考深度，查看跳变位置、高度和过渡宽度。再用同一张参考边缘掩码，分别统计边缘与非边缘误差，才能看出收益集中在哪里。

[返回论文索引](README.md)
