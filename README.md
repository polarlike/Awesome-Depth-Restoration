# 深度恢复与去噪

**简体中文**　·　[English](README.en.md)

本仓库汇集**深度恢复与去噪**领域的论文、代码、数据集和研读笔记，按传感器类型与采集方式分类。

## 目录

[年度索引](NOTES.md#年度索引)　·　[研读笔记](NOTES.md)　·　[数据集](NOTES.md#数据集)　·　[参考文献](references.bib)

- [间接飞行时间](#间接飞行时间)（iToF） · 6 篇  
  屏下成像、连续帧与多径校正
- [直接飞行时间](#直接飞行时间)（dToF） · 4 篇  
  低分辨率测距与视频恢复
- [结构光](#结构光) · 3 篇  
  相移解码与室内深度补全
- [主动双目](#主动双目) · 2 篇  
  反光与透明表面
- [激光雷达](#激光雷达)（LiDAR） · 5 篇  
  点云去噪与稀疏深度恢复

## 间接飞行时间

<a name="屏下深度恢复"></a>

间接飞行时间相机通过调制光的相位差测距。屏下成像涉及显示面板引起的衰减和模糊，常规采集还需处理多径干扰、散粒噪声和运动。另见 [PPFT](NOTES.md#paper-ppft) 在 HAMMER 上的偏振引导深度增强。

**面向屏下飞行时间成像及相关任务的高效时间分数阶扩散网络**  
*Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng*  
**IJCV 2026**　·　LFRD²†　·　屏下深度恢复　[[论文](https://doi.org/10.1007/s11263-026-03074-w)] [[研读](NOTES.md#paper-lfrd-cf)]  
利用指数核递推更新历史项，减少深度细化过程中的计算量和存储开销。

**面向屏下飞行时间成像及相关任务的可学习分数阶反应扩散动力学**  
*Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia*  
**ICCV 2025**　·　LFRD²　·　屏下深度恢复　[[论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)] [[代码](https://github.com/wudiqx106/LFRD2)] [[研读](NOTES.md#paper-lfrd)]  
利用幂律核对历次深度增量加权，结合空间扩散与反应项迭代细化深度。

**基于图结构几何注意力的时序一致飞行时间深度去噪**  
*Weida Wang, Changyong He, Jin Zeng, Di Qiu*  
**ICCV 2025**　·　GIGA-ToF　·　跨帧图融合　[[论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf)] [[预印本](https://arxiv.org/abs/2506.23542)] [[代码](https://github.com/davidweidawang/GIGA-ToF)] [[研读](NOTES.md#paper-giga)]  
跨帧传递像素间的几何关联，在同相与正交分量上分别去噪。

**利用帧内与帧间相关性的多帧飞行时间去噪**  
*Guanting Dong, Yueyi Zhang, Xiaoyan Sun, Zhiwei Xiong*  
**ECCV 2024**　·　MTDNet　·　多帧多径校正　[[论文](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf)] [[代码](https://github.com/gtdong-ustc/multi-frame-tof-denoising)] [[研读](NOTES.md#paper-mtdnet)]  
利用帧内与帧间匹配估计多径偏差，再通过逐像素滤波抑制散粒噪声。

**屏下飞行时间成像中的深度恢复**  
*Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia*  
**TPAMI 2023**　·　UD-ToFnet　·　屏下深度恢复　[[论文](https://doi.org/10.1109/TPAMI.2022.3209905)] [[数据](https://github.com/wudiqx106/UD-ToF-Dataset)] [[研读](NOTES.md#paper-udtof)]  
在复数域联合去噪与去模糊，经双频相位解包裹后，在深度域进行多尺度细化。

**面向飞行时间数据去噪的射线对齐深度更新卷积**  
*Michael Schelling, Pedro Hermosilla, Timo Ropinski*  
**CVPR 2022**　·　RADU　·　沿相机射线去噪　[[论文](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf)] [[代码](https://github.com/schellmi42/RADU)] [[研读](NOTES.md#paper-radu)]  
沿相机射线更新三维点的位置，在保持像素投影的同时修正测距偏差。

## 直接飞行时间

直接飞行时间相机记录光脉冲的往返时间。DEPTHOR 系列处理真实分区测距中的缺测与错位。SVDC、DVSR 和 HVSR 使用模拟观测研究跨帧补全与超分辨率。另见 [PPFT](NOTES.md#paper-ppft) 在 HAMMER 上的偏振引导深度增强。

**轻量级直接飞行时间传感器的鲁棒深度增强与彩色图像引导**  
*Jijun Xiang, Longliang Liu, Xuan Zhu, Xianqi Wang, Min Lin, Xin Yang*  
**TPAMI 2026（在线发表）**　·　DEPTHOR++　·　异常测距识别　[[论文](https://doi.org/10.1109/TPAMI.2026.3759378)] [[预印本](https://arxiv.org/abs/2509.26498)] [[研读](NOTES.md#paper-depthor-plus)]  
比较实测距离与单目先验的远近次序，结合局部结构筛除异常测距。

**结合轻量级直接飞行时间传感器与彩色图像的深度增强**  
*Jijun Xiang, Xuan Zhu, Xianqi Wang, Yu Wang, Hong Zhang, Fei Guo, Xin Yang*  
**ICCV 2025**　·　DEPTHOR　·　稀疏测距增强　[[论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf)] [[代码](https://github.com/ShadowBbBb/Depthor)] [[研读](NOTES.md#paper-depthor)]  
把分区测距映射为稀疏深度点，以彩色图像和单目几何先验引导稠密恢复。

**基于频率选择性融合的直接飞行时间视频时序一致深度补全**  
*Xuan Zhu, Jijun Xiang, Xianqi Wang, Longliang Liu, Yu Wang, Hong Zhang, Fei Guo, Xin Yang*  
**CVPR 2025**　·　SVDC　·　视频深度补全　[[论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf)] [[代码](https://github.com/Lan1eve/SVDC)] [[研读](NOTES.md#paper-svdc)]  
根据局部空间频率选择融合范围，并约束重叠窗口中同一帧的预测一致性。

**直接飞行时间视频的时序一致深度超分辨率**  
*Zhanghao Sun, Wei Ye, Jinhui Xiong, Gyeongmin Choe, Jialiang Wang, Shuochen Su, Rakesh Ranjan*  
**CVPR 2023**　·　DVSR / HVSR　·　视频深度超分辨率　[[论文](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf)] [[代码](https://github.com/facebookresearch/DVSR)] [[项目](https://zhsun0357.github.io/consistent_dtof_video/)] [[研读](NOTES.md#paper-dvsr)]  
利用彩色视频细化分区深度，并用到达时间直方图检验局部深度分布。

## 结构光

结构光相机通过投影图案建立对应关系。BimodalPS 处理相移测量中的多径干扰。两篇室内补全论文按 NYU-Depth V2 的 Kinect v1 观测归类，另使用包含多种设备的 SUN RGB-D。

**相移结构光扫描中双峰多径的成因与校正**  
*Yu Zhang, Daniel L. Lau*  
**TPAMI 2024**　·　BimodalPS　·　相移条纹多径分离　[[论文](https://doi.org/10.1109/TPAMI.2022.3206265)] [[研读](NOTES.md#paper-bimodalps)]  
利用两条光路的相位干涉，从跨越深度边界的像素中分离前后景测量。

**融合彩色与深度信息的室内深度补全循环生成对抗网络**  
*Haowen Wang, Zhengping Che, Yufan Yang, Mingyuan Wang, Zhiyuan Xu, Xiuquan Qiao, Mengshi Qi, Feifei Feng, Jian Tang*  
**TPAMI 2024**　·　RDFC-GAN　·　平面约束与室内补全　[[论文](https://doi.org/10.1109/TPAMI.2024.3388004)] [[预印本](https://arxiv.org/abs/2306.03584)] [[代码](https://github.com/midea-ai/RDFC-GAN)] [[研读](NOTES.md#paper-rdfc-gan)]  
结合平面法向约束与彩色图像重建，恢复室内大面积缺测区域。

**用于室内深度补全的彩色与深度信息融合生成对抗网络**  
*Haowen Wang, Mingyuan Wang, Zhengping Che, Zhiyuan Xu, Xiuquan Qiao, Mengshi Qi, Feifei Feng, Jian Tang*  
**CVPR 2022**　·　RDF-GAN　·　室内深度补全　[[论文](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf)] [[代码](https://github.com/midea-ai/RDFC-GAN)] [[研读](NOTES.md#paper-rdf-gan)]  
分别估计局部深度和彩色引导深度，按逐像素置信度融合两种预测。

## 主动双目

主动双目通过投射红外纹理辅助匹配。这里收录使用 RealSense D435 或 D435i 深度图的工作。PPFT 还分别使用了间接和直接飞行时间相机的测量。

**基于偏振提示融合调优的鲁棒深度增强**  
*Kei Ikemura, Yiming Huang, Felix Heide, Zhaoxiang Zhang, Qifeng Chen, Chenyang Lei*  
**CVPR 2024**　·　PPFT　·　偏振引导深度增强　[[论文](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf)] [[代码](https://github.com/lastbasket/Polarization-Prompt-Fusion-Tuning)] [[数据](https://github.com/Junggy/HAMMER-dataset)] [[研读](NOTES.md#paper-ppft)]  
用偏振和视线信息补充表面朝向线索，分别增强三种传感器的深度图。

**基于 RGB-D 相机的透明物体重建与跨帧一致深度预测**  
*Yuxiang Cai, Yifan Zhu, Haiwei Zhang, Bo Ren*  
**ICCV 2023**　·　Cai 等　·　透明物体深度修复　[[论文](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf)] [[研读](NOTES.md#paper-cai)]  
利用背景深度确定尺度，再通过多视角匹配恢复透明物体的表面。

## 激光雷达

这里收录激光扫描点云去噪、低分辨率深度图恢复及稀疏测距补全。SIMPC 和 U-CAN 是通用点云方法，均在 Paris-Rue-Madame 移动激光扫描数据上验证。PriorDA 按 ARKitScenes 实测低分辨率输入归类。

**融合任意深度先验的通用深度估计**  
*Zehan Wang, Siyu Chen, Lihe Yang, Jialei Wang, Ziang Zhang, Hengshuang Zhao, Zhou Zhao*  
**ICLR 2026**　·　PriorDA　·　实测低分辨率深度恢复　[[论文](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html)] [[代码](https://github.com/SpatialVision/Prior-Depth-Anything)] [[研读](NOTES.md#paper-priorda)]  
在局部拟合相对深度与实测深度之间的尺度和偏移，再细化缺测区域。

**基于自诱导镜像点一致性学习的无监督点云去噪**  
*Chengwei Zhang, Xueyi Zhang, Tao Jiang, Xinhao Xu, Wenjie Li, Fubo Zhang, Longyong Chen*  
**ICML 2026**　·　SIMPC　·　镜像点一致性去噪　[[论文](https://proceedings.mlr.press/v306/zhang26il.html)] [[预印本](https://arxiv.org/abs/2605.26894)] [[研读](NOTES.md#paper-simpc)]  
为每个噪声点构造镜像点，约束两条去噪路径指向相同的表面位置。

**基于一致性感知噪声匹配的无监督点云去噪**  
*Junsheng Zhou, Xingyu Shi, Haichuan Song, Yi Fang, Yu-Shen Liu, Zhizhong Han*  
**NeurIPS 2025**　·　U-CAN　·　无监督点云去噪　[[论文](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html)] [[项目](https://gloriasze.github.io/U-CAN/)] [[研读](NOTES.md#paper-ucan)]  
通过跨观测点集匹配与输出一致性约束，从多份含噪观测中学习表面几何。

**用于三维点云去噪的扩散桥**  
*Mathias Vogel, Keisuke Tateno, Marc Pollefeys*  
**ECCV 2024**　·　P2P-Bridge　·　移动扫描点云去噪　[[论文](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf)] [[代码](https://github.com/matvogel/P2P-Bridge)] [[研读](NOTES.md#paper-p2p-bridge)]  
在带噪与参考点集之间建立一一对应，学习从实测点云到干净表面的扩散桥。

**面向含噪稀疏传感器数据的深度补全域适应方法**  
*Adrian Lopez-Rodriguez, Benjamin Busam, Krystian Mikolajczyk*  
**IJCV 2023**　·　Project to Adapt　·　投影伪影与稀疏补全　[[论文](https://link.springer.com/article/10.1007/s11263-022-01726-1)] [[研读](NOTES.md#paper-project-to-adapt)]  
模拟相机与激光雷达的视点差异，过滤落入前景轮廓的背景深度。

---

<details>
<summary>收录原则</summary>

优先收录计算机视觉、计算成像与机器学习领域主要会议和期刊的论文，关注原始测量恢复、深度图与点云去噪，以及基于退化观测的补全和超分辨率。跨传感器论文按代表性采集场景归类，每篇只计一次。各类论文按发表年份倒序排列，会议采用举办年份，期刊采用卷期年份，尚未编入卷期的论文按正式在线发表年份列出。中文页采用译题，正式题名见[参考文献](references.bib)。

</details>
