# Depth Restoration and Denoising

**English**　·　[简体中文](README.zh-CN.md)

A collection of papers, code, datasets and reading notes on **depth restoration and denoising**, organized by sensor type and acquisition method.

## Contents

[Year Index](NOTES.en.md#year-index)　·　[Reading Notes](NOTES.en.md)　·　[Datasets](NOTES.en.md#datasets)　·　[BibTeX](references.bib)

- [Indirect Time of Flight](#indirect-time-of-flight) · 6 papers  
  Under-display imaging, temporal denoising and multipath correction
- [Direct Time of Flight](#direct-time-of-flight) · 4 papers  
  Low-resolution ranges and video restoration
- [Structured Light](#structured-light) · 3 papers  
  Phase decoding and indoor depth completion
- [Active Stereo](#active-stereo) · 2 papers  
  Reflective and transparent surfaces
- [LiDAR](#lidar) · 5 papers  
  Point cloud denoising and sparse depth recovery

## Indirect Time of Flight

<a name="under-display-depth-restoration"></a>

Indirect ToF estimates range from the phase shift of modulated light. Under-display imaging introduces attenuation and blur. Other work in this section addresses multipath interference, shot noise and motion. See also [PPFT](NOTES.en.md#paper-ppft) on HAMMER.

**Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond**  
*Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng*  
**IJCV 2026**　·　LFRD²†　·　Under-display restoration　[[Paper](https://doi.org/10.1007/s11263-026-03074-w)] [[Notes](NOTES.en.md#paper-lfrd-cf)]  
An exponential memory kernel accumulates depth increments recursively, reducing the cost of storing and processing past updates.

**Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond**  
*Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia*  
**ICCV 2025**　·　LFRD²　·　Under-display restoration　[[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)] [[Code](https://github.com/wudiqx106/LFRD2)] [[Notes](NOTES.en.md#paper-lfrd)]  
A power-law kernel weights past depth increments during iterative refinement with learned spatial diffusion and a reaction term.

**Consistent Time-of-Flight Depth Denoising via Graph-Informed Geometric Attention**  
*Weida Wang, Changyong He, Jin Zeng, Di Qiu*  
**ICCV 2025**　·　GIGA-ToF　·　Temporal graph fusion　[[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf)] [[Preprint](https://arxiv.org/abs/2506.23542)] [[Code](https://github.com/davidweidawang/GIGA-ToF)] [[Notes](NOTES.en.md#paper-giga)]  
Transfer neighborhood relationships between frames and denoise the in-phase and quadrature components separately.

**Exploiting Dual-Correlation for Multi-frame Time-of-Flight Denoising**  
*Guanting Dong, Yueyi Zhang, Xiaoyan Sun, Zhiwei Xiong*  
**ECCV 2024**　·　MTDNet　·　Multi-frame multipath correction　[[Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf)] [[Code](https://github.com/gtdong-ustc/multi-frame-tof-denoising)] [[Notes](NOTES.en.md#paper-mtdnet)]  
Estimate multipath bias from spatial and temporal matches, then use per-pixel filters to suppress shot noise.

**Depth Restoration in Under-Display Time-of-Flight Imaging**  
*Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia*  
**TPAMI 2023**　·　UD-ToFnet　·　Under-display restoration　[[Paper](https://doi.org/10.1109/TPAMI.2022.3209905)] [[Data](https://github.com/wudiqx106/UD-ToF-Dataset)] [[Notes](NOTES.en.md#paper-udtof)]  
A complex-valued network denoises and deblurs raw measurements before dual-frequency phase unwrapping and multi-scale depth refinement.

**RADU: Ray-Aligned Depth Update Convolutions for ToF Data Denoising**  
*Michael Schelling, Pedro Hermosilla, Timo Ropinski*  
**CVPR 2022**　·　RADU　·　Ray-aligned denoising　[[Paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf)] [[Code](https://github.com/schellmi42/RADU)] [[Notes](NOTES.en.md#paper-radu)]  
Correct range along each camera ray while preserving the projection of each point.

## Direct Time of Flight

Direct ToF measures the round-trip time of light pulses. DEPTHOR and DEPTHOR++ address real zone measurements. SVDC, DVSR and HVSR study video completion and super-resolution with simulated observations. See also [PPFT](NOTES.en.md#paper-ppft) on HAMMER.

**DEPTHOR++: Robust Depth Enhancement From a Real-World Lightweight dToF and RGB Guidance**  
*Jijun Xiang, Longliang Liu, Xuan Zhu, Xianqi Wang, Min Lin, Xin Yang*  
**TPAMI 2026 (online)**　·　DEPTHOR++　·　Anomalous range detection　[[Paper](https://doi.org/10.1109/TPAMI.2026.3759378)] [[Preprint](https://arxiv.org/abs/2509.26498)] [[Notes](NOTES.en.md#paper-depthor-plus)]  
Filter anomalous ranges by comparing depth order and local structure against a monocular prior.

**DEPTHOR: Depth Enhancement from a Practical Light-Weight dToF Sensor and RGB Image**  
*Jijun Xiang, Xuan Zhu, Xianqi Wang, Yu Wang, Hong Zhang, Fei Guo, Xin Yang*  
**ICCV 2025**　·　DEPTHOR　·　Sparse range enhancement　[[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf)] [[Code](https://github.com/ShadowBbBb/Depthor)] [[Notes](NOTES.en.md#paper-depthor)]  
Map zone measurements to sparse metric points and guide dense reconstruction with color and monocular geometry.

**SVDC: Consistent Direct Time-of-Flight Video Depth Completion with Frequency Selective Fusion**  
*Xuan Zhu, Jijun Xiang, Xianqi Wang, Longliang Liu, Yu Wang, Hong Zhang, Fei Guo, Xin Yang*  
**CVPR 2025**　·　SVDC　·　Video depth completion　[[Paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf)] [[Code](https://github.com/Lan1eve/SVDC)] [[Notes](NOTES.en.md#paper-svdc)]  
Select the fusion scale by local spatial frequency and enforce agreement across overlapping video windows.

**Consistent Direct Time-of-Flight Video Depth Super-Resolution**  
*Zhanghao Sun, Wei Ye, Jinhui Xiong, Gyeongmin Choe, Jialiang Wang, Shuochen Su, Rakesh Ranjan*  
**CVPR 2023**　·　DVSR / HVSR　·　Video depth super-resolution　[[Paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf)] [[Code](https://github.com/facebookresearch/DVSR)] [[Project](https://zhsun0357.github.io/consistent_dtof_video/)] [[Notes](NOTES.en.md#paper-dvsr)]  
Refine low-resolution ranges with color video and check local depth distributions against time-of-arrival histograms.

## Structured Light

Structured light recovers correspondences from projected patterns. BimodalPS separates mixed phase measurements. The indoor completion papers use Kinect v1 data from NYU-Depth V2 as well as the mixed-sensor SUN RGB-D dataset.

**BimodalPS: Causes and Corrections for Bimodal Multi-Path in Phase-Shifting Structured Light Scanners**  
*Yu Zhang, Daniel L. Lau*  
**TPAMI 2024**　·　BimodalPS　·　Phase-shifting multipath separation　[[Paper](https://doi.org/10.1109/TPAMI.2022.3206265)] [[Notes](NOTES.en.md#paper-bimodalps)]  
Use phase interference to separate foreground and background measurements within one mixed pixel.

**RDFC-GAN: RGB-Depth Fusion CycleGAN for Indoor Depth Completion**  
*Haowen Wang, Zhengping Che, Yufan Yang, Mingyuan Wang, Zhiyuan Xu, Xiuquan Qiao, Mengshi Qi, Feifei Feng, Jian Tang*  
**TPAMI 2024**　·　RDFC-GAN　·　Indoor completion with planar constraints　[[Paper](https://doi.org/10.1109/TPAMI.2024.3388004)] [[Preprint](https://arxiv.org/abs/2306.03584)] [[Code](https://github.com/midea-ai/RDFC-GAN)] [[Notes](NOTES.en.md#paper-rdfc-gan)]  
Combine surface-normal constraints with color reconstruction to fill large holes in indoor depth maps.

**RGB-Depth Fusion GAN for Indoor Depth Completion**  
*Haowen Wang, Mingyuan Wang, Zhengping Che, Zhiyuan Xu, Xiuquan Qiao, Mengshi Qi, Feifei Feng, Jian Tang*  
**CVPR 2022**　·　RDF-GAN　·　Indoor depth completion　[[Paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf)] [[Code](https://github.com/midea-ai/RDFC-GAN)] [[Notes](NOTES.en.md#paper-rdf-gan)]  
Fuse local depth estimates and color-guided predictions using pixelwise confidence.

## Active Stereo

Active stereo projects infrared texture to aid matching. These studies use depth from a RealSense D435 or D435i. PPFT also evaluates indirect and direct ToF measurements separately.

**Robust Depth Enhancement via Polarization Prompt Fusion Tuning**  
*Kei Ikemura, Yiming Huang, Felix Heide, Zhaoxiang Zhang, Qifeng Chen, Chenyang Lei*  
**CVPR 2024**　·　PPFT　·　Polarization-guided enhancement　[[Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf)] [[Code](https://github.com/lastbasket/Polarization-Prompt-Fusion-Tuning)] [[Data](https://github.com/Junggy/HAMMER-dataset)] [[Notes](NOTES.en.md#paper-ppft)]  
Use polarization and viewing direction to refine depth from three sensor types in separate experiments.

**Consistent Depth Prediction for Transparent Object Reconstruction from RGB-D Camera**  
*Yuxiang Cai, Yifan Zhu, Haiwei Zhang, Bo Ren*  
**ICCV 2023**　·　Cai et al.　·　Transparent object depth repair　[[Paper](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf)] [[Notes](NOTES.en.md#paper-cai)]  
Anchor metric scale with background depth and recover transparent surfaces through multi-view matching.

## LiDAR

This section covers point clouds, low-resolution depth maps and sparse projected ranges. SIMPC and U-CAN are general denoisers evaluated on Paris-Rue-Madame mobile laser scans. PriorDA is included for its measured low-resolution ARKitScenes inputs.

**Depth Anything with Any Prior**  
*Zehan Wang, Siyu Chen, Lihe Yang, Jialei Wang, Ziang Zhang, Hengshuang Zhao, Zhou Zhao*  
**ICLR 2026**　·　PriorDA　·　Measured depth upsampling　[[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html)] [[Code](https://github.com/SpatialVision/Prior-Depth-Anything)] [[Notes](NOTES.en.md#paper-priorda)]  
Fit local scale and shift between relative predictions and metric samples before refining missing regions.

**SIMPC: Learning Self-Induced Mirror-Point Consistency for Unsupervised Point Cloud Denoising**  
*Chengwei Zhang, Xueyi Zhang, Tao Jiang, Xinhao Xu, Wenjie Li, Fubo Zhang, Longyong Chen*  
**ICML 2026**　·　SIMPC　·　Mirror-point denoising　[[Paper](https://proceedings.mlr.press/v306/zhang26il.html)] [[Preprint](https://arxiv.org/abs/2605.26894)] [[Notes](NOTES.en.md#paper-simpc)]  
Construct a mirror point for each noisy point and align their denoised endpoints on the surface.

**U-CAN: Unsupervised Point Cloud Denoising with Consistency-Aware Noise2Noise Matching**  
*Junsheng Zhou, Xingyu Shi, Haichuan Song, Yi Fang, Yu-Shen Liu, Zhizhong Han*  
**NeurIPS 2025**　·　U-CAN　·　Unsupervised point denoising　[[Paper](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html)] [[Project](https://gloriasze.github.io/U-CAN/)] [[Notes](NOTES.en.md#paper-ucan)]  
Learn surface geometry by matching noisy observations and constraining the denoised outputs to agree.

**P2P-Bridge: Diffusion Bridges for 3D Point Cloud Denoising**  
*Mathias Vogel, Keisuke Tateno, Marc Pollefeys*  
**ECCV 2024**　·　P2P-Bridge　·　Mobile scan denoising　[[Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf)] [[Code](https://github.com/matvogel/P2P-Bridge)] [[Notes](NOTES.en.md#paper-p2p-bridge)]  
Match noisy and reference points before learning a diffusion bridge from a measured cloud to a clean surface.

**Project to Adapt: Domain Adaptation for Depth Completion from Noisy and Sparse Sensor Data**  
*Adrian Lopez-Rodriguez, Benjamin Busam, Krystian Mikolajczyk*  
**IJCV 2023**　·　Project to Adapt　·　Projection artifacts and completion　[[Paper](https://link.springer.com/article/10.1007/s11263-022-01726-1)] [[Notes](NOTES.en.md#paper-project-to-adapt)]  
Simulate camera–LiDAR viewpoint differences and filter background returns projected inside foreground silhouettes.

---

<details>
<summary>Inclusion Criteria</summary>

The collection prioritizes work from leading computer vision, computational imaging and machine learning venues that restores measured depth, raw ranging signals or point clouds. It includes completion and super-resolution from degraded measurements. Each paper is listed once under a representative acquisition setting. Within each sensor category, papers appear newest first by conference year or journal issue year. Online-first articles use their publication year until an issue is assigned.

</details>
