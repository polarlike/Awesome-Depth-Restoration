# 传感器深度恢复与去噪

**简体中文**　·　[English](README.en.md)

按传感器和采集方式整理深度恢复与去噪论文，关注测量误差从哪里来，以及算法如何在去噪时保留物体边界。

[按年份浏览](NOTES.md)　·　[专题导读](NOTES.md#屏下深度恢复导读)　·　[引用文献](references.bib)

## 间接飞行时间（iToF）

### 屏下采集

| 年份 | 发表 | 方法笔记 | 核心思路 | 资源 |
| --- | --- | --- | --- | --- |
| 2026 | IJCV | [LFRD²](NOTES.md#2026) | 用指数衰减核递推更新历史信息。 | [原文](https://doi.org/10.1007/s11263-026-03074-w) |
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
