# 深度恢复与去噪

**简体中文**　·　[English](README.en.md)　　|　　[年度索引](NOTES.md#年度索引)　·　[研读笔记](NOTES.md)　·　[方法比较](NOTES.md#屏下深度恢复导读)　·　[参考文献](references.bib)

深度恢复旨在从含噪、有偏或不完整的观测中估计场景几何。不同传感器的测距原理决定了观测误差的传播规律。在单频间接飞行时间成像中，相位解包裹时误判一个周期，所引入的测距误差等于系统的无模糊量程。在经极线校正的双目系统中，相同的微小视差扰动所引起的深度误差近似与目标深度的平方成正比。

本索引聚焦**原始测量恢复、深度图细化与三维点云去噪**，选录计算机视觉与计算成像领域主要会议和期刊的代表性论文。研读笔记结合成像模型与消融实验，分析不同方法的退化假设、输入条件及其对几何结构的保持能力。

## 传感器索引

- [间接飞行时间](#间接飞行时间)（iToF）
  - [屏下深度恢复](#屏下深度恢复)
- 直接飞行时间（dToF） · *暂无收录*
- 结构光 · *暂无收录*
- 主动双目 · *暂无收录*
- 激光雷达（LiDAR） · *暂无收录*

## 间接飞行时间

### 屏下深度恢复

显示面板会衰减回波信号，还可能引入多径干扰。UD-ToFnet 在相位解包裹前校正复数域观测，随后细化深度图。两版 LFRD² 则进一步考察历次深度修正如何影响当前迭代。

**面向屏下飞行时间成像及相关任务的高效时间分数阶扩散网络**  
*Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng*  
**IJCV 2026**　·　LFRD²†　[[论文](https://doi.org/10.1007/s11263-026-03074-w)] [[研读](NOTES.md#2026)]  
通过指数衰减核递推累积深度增量，降低迭代过程中历史项的计算与存储开销。

**面向屏下飞行时间成像及相关任务的可学习分数阶反应扩散动力学**  
*Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia*  
**ICCV 2025**　·　LFRD²　[[论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)] [[代码](https://github.com/wudiqx106/LFRD2)] [[研读](NOTES.md#2025)]  
以时间分数阶导数对历次深度增量加权，结合可学习的空间扩散与反应项细化深度。

**屏下飞行时间成像中的深度恢复**  
*Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia*  
**TPAMI 2023**　·　UD-ToFnet　[[论文](https://doi.org/10.1109/TPAMI.2022.3209905)] [[数据](https://github.com/wudiqx106/UD-ToF-Dataset)] [[研读](NOTES.md#2023)]  
在复数域联合去噪与去模糊，经双频相位解包裹后，在深度域进行多尺度细化。

---

<details>
<summary>收录原则</summary>

文献按主要测距原理分类，类内按发表年份倒序排列。会议论文采用会议年份，期刊论文采用正式卷期年份。期刊扩展版若引入新的方法或模型，则单独收录。中文页采用译题，正式题名与引文信息见[参考文献](references.bib)。

</details>
