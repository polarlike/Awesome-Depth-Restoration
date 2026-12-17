# 传感器深度恢复与去噪

**简体中文**　·　[English](README.en.md)

本仓库整理不同传感器和采集方式下的**深度恢复与去噪**研究，优先收录计算机视觉、计算成像与图像处理领域主要会议和期刊发表的论文，方便读者查找相关工作、比较算法和追踪研究进展。

收录范围从传感器的原始测量延伸到深度图和三维点云。即使任务名称相同，方法对输入数据的要求也可能不同。例如，有些算法需要多相位原始测量，有些只需一张深度图，还有些会借助彩色图像提供的结构信息。

论文按**传感器与采集方式**分类，同类论文按发表年份倒序排列。点击方法名可查阅研读笔记，了解方法的假设、实验依据与适用条件。原文、代码与数据链接列在资源栏。

**传感器索引**　·　[年度索引](NOTES.md#年度索引)　·　[研读笔记](NOTES.md)　·　[专题对读](NOTES.md#屏下深度恢复导读)　·　[参考文献](references.bib)

## 间接飞行时间（iToF） · 屏下采集

| 年份 | 发表 | 方法 | 核心思路 | 资源 |
| --- | --- | --- | --- | --- |
| 2026 | IJCV | [LFRD²†](NOTES.md#2026) | 用指数衰减核递推更新历史信息。 | [原文](https://doi.org/10.1007/s11263-026-03074-w) |
| 2025 | ICCV | [LFRD²](NOTES.md#2025) | 用分数阶反应扩散汇总历次修正，逐步细化深度。 | [原文](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf) · [代码](https://github.com/wudiqx106/LFRD2) |
| 2023 | TPAMI | [UD-ToFnet](NOTES.md#2023) | 先修复复数域原始测量，再用多尺度网络细化深度。 | [原文](https://doi.org/10.1109/TPAMI.2022.3209905) · [数据](https://github.com/wudiqx106/UD-ToF-Dataset) |

## 其他采集方式

| 分类 | 收录情况 |
| --- | --- |
| 直接飞行时间（dToF） | 暂无收录 |
| 结构光 | 暂无收录 |
| 主动双目 | 暂无收录 |
| 激光雷达（LiDAR） | 暂无收录 |

<details>
<summary>如何添加论文</summary>

按主要采集方式归类，每类按发表年份从新到旧排列。会议采用会议年，期刊采用正式卷期年。添加原文和已核实的作者资源，补充年度笔记和引用条目，并同步更新英文索引。

</details>
