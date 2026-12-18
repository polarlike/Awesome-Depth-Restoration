# 深度恢复与去噪

**简体中文**　·　[English](README.en.md)

本仓库汇集**深度恢复与去噪**领域的论文、代码、数据集和研读笔记，按传感器类型与采集方式分类。

## 目录

[年度索引](NOTES.md#年度索引)　·　[研读笔记](NOTES.md)　·　[数据集](NOTES.md#数据集)　·　[参考文献](references.bib)

- [间接飞行时间](#间接飞行时间)（iToF）
  - [屏下深度恢复](#屏下深度恢复)
- 直接飞行时间（dToF） · *暂无收录*
- 结构光 · *暂无收录*
- 主动双目 · *暂无收录*
- 激光雷达（LiDAR） · *暂无收录*

## 间接飞行时间

### 屏下深度恢复

屏下飞行时间成像中，显示面板会衰减回波信号，并可能引入多径干扰。恢复方法可以直接校正原始测量，也可以对解算后的深度图进行细化。

**面向屏下飞行时间成像及相关任务的高效时间分数阶扩散网络**  
*Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng*  
**IJCV 2026**　·　LFRD²†　[[论文](https://doi.org/10.1007/s11263-026-03074-w)] [[研读](NOTES.md#2026)]  
利用指数核递推更新历史项，减少深度细化过程中的计算量和存储开销。

**面向屏下飞行时间成像及相关任务的可学习分数阶反应扩散动力学**  
*Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia*  
**ICCV 2025**　·　LFRD²　[[论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)] [[代码](https://github.com/wudiqx106/LFRD2)] [[研读](NOTES.md#2025)]  
利用幂律核对历次深度增量加权，结合空间扩散与反应项迭代细化深度。

**屏下飞行时间成像中的深度恢复**  
*Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia*  
**TPAMI 2023**　·　UD-ToFnet　[[论文](https://doi.org/10.1109/TPAMI.2022.3209905)] [[数据](https://github.com/wudiqx106/UD-ToF-Dataset)] [[研读](NOTES.md#2023)]  
在复数域联合去噪与去模糊，经双频相位解包裹后，在深度域进行多尺度细化。

---

<details>
<summary>收录原则</summary>

优先收录计算机视觉与计算成像领域主要会议和期刊的论文，涵盖原始测量恢复、深度图细化与三维点云去噪。同类论文按发表年份倒序排列，年份以会议举办年或期刊卷期年为准。提出新方法的后续工作单独收录。中文页采用译题，正式题名见[参考文献](references.bib)。

</details>
