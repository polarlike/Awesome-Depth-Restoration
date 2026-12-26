# Awesome-Depth-Restoration

**English**　·　[简体中文](README.zh-CN.md)　·　[BibTeX](references.bib)

A curated list of papers on **depth restoration and denoising**, organized by sensor type and year, with separate sections for cross-sensor methods and preprints.

[iToF](#indirect-time-of-flight)　·　[dToF](#direct-time-of-flight)　·　[SPAD](#single-photon-imaging)　·　[Structured Light](#structured-light)　·　[Active Stereo](#active-stereo)　·　[LiDAR](#lidar)　·　[Cross-Sensor & General](#cross-sensor-and-general-depth-restoration)　·　[Preprints](#preprints)

<details>
  <summary>Year Index</summary>

- **2026**　[LFRD²†](https://doi.org/10.1007/s11263-026-03074-w) · [BayesToF](https://doi.org/10.1364/OE.596035) · [DVSS](https://doi.org/10.1364/AO.619818) · [Visual ToF](https://doi.org/10.1109/TPAMI.2026.3688946) · [GiFDEN](https://doi.org/10.1109/TPAMI.2026.3722249) · [Optimal iToF Coding](https://openaccess.thecvf.com/content/CVPR2026/papers/Luo_Revisiting_Optimal_Coding_for_I-ToF_under_Practical_Sensor_Constraints_CVPR_2026_paper.pdf) · [Structure-Aware CS](https://doi.org/10.1109/TIM.2026.3652690) · [SAM-iToF](https://doi.org/10.1109/LSP.2025.3633583) · [DeepToF-HDR](https://doi.org/10.1109/TIM.2025.3650246) · [DEPTHOR++](https://doi.org/10.1109/TPAMI.2026.3759378) · [dToF-DMDC](https://vclab.kaist.ac.kr/cvpr2026p3/dtof_dense_depth_main.pdf) · [LiteSense](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_LiteSense_Lifting_Lightweight_ToF_with_RGB_for_High-Resolution_Metric_Depth_CVPR_2026_paper.pdf) · [PIDNN](https://doi.org/10.1109/TPAMI.2026.3654264) · [LiToFNet](https://ojs.aaai.org/index.php/AAAI/article/download/37513/41475) · [PILF](https://doi.org/10.1007/978-3-032-37592-6_22) · [SP-TransientBench](https://doi.org/10.1007/978-3-032-37461-5_6) · [FAR](https://doi.org/10.1109/TCI.2026.3744277) · [SP-NADF](https://doi.org/10.1109/TCI.2026.3723045) · [AURORA-KITTI](https://doi.org/10.1016/j.inffus.2026.104830) · [SIMPC](https://proceedings.mlr.press/v306/zhang26il.html) · [LingBot-Depth](https://doi.org/10.1007/978-3-032-37035-8_25) · [PriorDA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html) · [Any2Full](https://doi.org/10.1007/978-3-032-37464-6_24) · [CDM](https://openreview.net/pdf?id=sWyX1BpeN4) · [AdaDS](https://arxiv.org/abs/2602.09510) · [MetricAnything](https://doi.org/10.1007/978-3-032-37016-7_16) · [LDCM](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c2166d01fe4bcd694aba89f608737678-Abstract-Conference.html) · [MobiFuse](https://doi.org/10.1109/TMC.2025.3601357)
- **2026 Preprints**　[ADEPT](https://arxiv.org/abs/2612.21774) · [D2ToF](https://arxiv.org/abs/2611.18243) · [UA-Depth](https://arxiv.org/abs/2611.01645) · [LingBot-Vision](https://arxiv.org/abs/2607.05247)
- **2025**　[LFRD²](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf) · [GIGA-ToF](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf) · [DepthCAD](https://arxiv.org/abs/2503.19448) · [DEPTHOR](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf) · [SVDC](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf) · [U-CAN](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html)
- **2024**　[MTDNet](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf) · [BimodalPS](https://doi.org/10.1109/TPAMI.2022.3206265) · [RDFC-GAN](https://doi.org/10.1109/TPAMI.2024.3388004) · [PPFT](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf) · [P2P-Bridge](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf) · [G2-MonoDepth](https://doi.org/10.1109/TPAMI.2023.3346466)
- **2023**　[UD-ToFnet](https://doi.org/10.1109/TPAMI.2022.3209905) · [DVSR / HVSR](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf) · [Consistent Depth Prediction](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf) · [Project to Adapt](https://link.springer.com/article/10.1007/s11263-022-01726-1) · [HAMMER](https://openaccess.thecvf.com/content/CVPR2023/papers/Jung_On_the_Importance_of_Accurate_Geometry_Data_for_Dense_3D_CVPR_2023_paper.pdf)
- **2022**　[RADU](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf) · [RDF-GAN](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf)

</details>

## Indirect Time of Flight

- **[LFRD²†](https://doi.org/10.1007/s11263-026-03074-w)** · Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond (IJCV 2026)
- **[BayesToF](https://doi.org/10.1364/OE.596035)**: multiresolution denoising of indirect time-of-flight distance maps (Optics Express 2026)
- **[DVSS](https://doi.org/10.1364/AO.619818)** · Reliable iToF depth sensing via sensor-intrinsic uncertainty modeling and state-space restoration (Applied Optics 2026 online, 2027 issue)
- **[Visual ToF](https://doi.org/10.1109/TPAMI.2026.3688946)** · Learned Optimal Visual Time-of-Flight Imaging With Fisher Information Guidance (TPAMI 2026)
- **[GiFDEN](https://doi.org/10.1109/TPAMI.2026.3722249)** · High Frame Rate iToF-Flow-Based Depth Imaging Enabled by Local Linear Transfer (TPAMI 2026)
- **[Optimal iToF Coding](https://openaccess.thecvf.com/content/CVPR2026/papers/Luo_Revisiting_Optimal_Coding_for_I-ToF_under_Practical_Sensor_Constraints_CVPR_2026_paper.pdf)** · Revisiting Optimal Coding for I-ToF under Practical Sensor Constraints (CVPR 2026)
- **[Structure-Aware CS](https://doi.org/10.1109/TIM.2026.3652690)** · A Structure-Aware Compressed Sensing Framework for Robust Multipath Suppression in Indirect ToF Imaging (IEEE TIM 2026)
- **[SAM-iToF](https://doi.org/10.1109/LSP.2025.3633583)**: SAM-Guided iToF Depth Recovery of Transparent and Mirror Objects (IEEE SPL 2026)
- **[DeepToF-HDR](https://doi.org/10.1109/TIM.2025.3650246)** · Learning-Based High Dynamic Range Imaging for Time-of-Flight Cameras (IEEE TIM 2026)
- **[LFRD²](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)** · Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond (ICCV 2025) · [Code](https://github.com/wudiqx106/LFRD2)
- **[GIGA-ToF](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf)** · Consistent Time-of-Flight Depth Denoising via Graph-Informed Geometric Attention (ICCV 2025) · [Code](https://github.com/davidweidawang/GIGA-ToF)
- **[DepthCAD](https://arxiv.org/abs/2503.19448)** · Towards Robust Time-of-Flight Depth Denoising with Confidence-Aware Diffusion Model (ICME 2025) · [Code](https://github.com/BadbeardHe/DepthCAD)
- **[MTDNet](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf)** · Exploiting Dual-Correlation for Multi-frame Time-of-Flight Denoising (ECCV 2024) · [Code](https://github.com/gtdong-ustc/multi-frame-tof-denoising)
- **[UD-ToFnet](https://doi.org/10.1109/TPAMI.2022.3209905)** · Depth Restoration in Under-Display Time-of-Flight Imaging (TPAMI 2023) · [Data](https://github.com/wudiqx106/UD-ToF-Dataset)
- **[RADU](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf)**: Ray-Aligned Depth Update Convolutions for ToF Data Denoising (CVPR 2022) · [Code](https://github.com/schellmi42/RADU)

## Direct Time of Flight

- **[DEPTHOR++](https://doi.org/10.1109/TPAMI.2026.3759378)**: Robust Depth Enhancement From a Real-World Lightweight dToF and RGB Guidance (TPAMI 2026) · [arXiv](https://arxiv.org/abs/2509.26498)
- **[dToF-DMDC](https://vclab.kaist.ac.kr/cvpr2026p3/dtof_dense_depth_main.pdf)** · Dense Metric Depth Completion from Sparse Direct Time-of-Flight Sensors (CVPR 2026) · [Code](https://github.com/KAIST-VCLAB/dToF-DMDC) · [Project](https://vclab.kaist.ac.kr/cvpr2026p3/)
- **[LiteSense](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_LiteSense_Lifting_Lightweight_ToF_with_RGB_for_High-Resolution_Metric_Depth_CVPR_2026_paper.pdf)**: Lifting Lightweight ToF with RGB for High-Resolution Metric Depth Estimation (CVPR 2026) · [Code](https://github.com/TJ-CVRSG/LiteSense)
- **[DEPTHOR](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf)**: Depth Enhancement from a Practical Light-Weight dToF Sensor and RGB Image (ICCV 2025) · [Code](https://github.com/ShadowBbBb/Depthor)
- **[SVDC](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf)**: Consistent Direct Time-of-Flight Video Depth Completion with Frequency Selective Fusion (CVPR 2025) · [Code](https://github.com/Lan1eve/SVDC)
- **[DVSR / HVSR](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf)** · Consistent Direct Time-of-Flight Video Depth Super-Resolution (CVPR 2023) · [Code](https://github.com/facebookresearch/DVSR) · [Project](https://zhsun0357.github.io/consistent_dtof_video/)

## Single-Photon Imaging

- **[PIDNN](https://doi.org/10.1109/TPAMI.2026.3654264)** · Single-Photon Imaging in Complex Scenarios via Physics-Informed Deep Neural Networks (TPAMI 2026)
- **[LiToFNet](https://ojs.aaai.org/index.php/AAAI/article/download/37513/41475)** · A Paradigm Shift in High-Resolution Depth Estimation Using SPAD-Based LiDAR Histograms: From Signal Filtering to Lightweight Similarity Learning (AAAI 2026) · [Code](https://github.com/knu-bigdata/litofnet)
- **[PILF](https://doi.org/10.1007/978-3-032-37592-6_22)** · Learning to Suppress SPAD-Based LiDAR Flare (ECCV 2026) · [arXiv](https://arxiv.org/abs/2607.03247)
- **[SP-TransientBench](https://doi.org/10.1007/978-3-032-37461-5_6)**: A Real-Captured Single Photon Perception Benchmark (ECCV 2026) · [Data](https://huggingface.co/datasets/shuinb/SP-TransientBench) · [Project](https://shuinb.github.io/SP-TransientBench/) · [arXiv](https://arxiv.org/abs/2606.18952)
- **[FAR](https://doi.org/10.1109/TCI.2026.3744277)** · Fisher–Rao Adaptive Reconstruction for Single-Photon LiDAR in Challenging Environments (IEEE TCI 2026)
- **[SP-NADF](https://doi.org/10.1109/TCI.2026.3723045)** · Single-Photon Neural Assumed-Density Filter for Dynamic Scene Reconstruction (IEEE TCI 2026)

## Structured Light

- **[BimodalPS](https://doi.org/10.1109/TPAMI.2022.3206265)**: Causes and Corrections for Bimodal Multi-Path in Phase-Shifting Structured Light Scanners (TPAMI 2024)
- **[RDFC-GAN](https://doi.org/10.1109/TPAMI.2024.3388004)**: RGB-Depth Fusion CycleGAN for Indoor Depth Completion (TPAMI 2024) · [Code](https://github.com/midea-ai/RDFC-GAN)
- **[RDF-GAN](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf)** · RGB-Depth Fusion GAN for Indoor Depth Completion (CVPR 2022) · [Code](https://github.com/midea-ai/RDFC-GAN)

## Active Stereo

- **[PPFT](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf)** · Robust Depth Enhancement via Polarization Prompt Fusion Tuning (CVPR 2024) · [Code](https://github.com/lastbasket/Polarization-Prompt-Fusion-Tuning) · [Data](https://github.com/Junggy/HAMMER-dataset) · [Project](https://lastbasket.github.io/PPFT/)
- **[Consistent Depth Prediction](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf)** for Transparent Object Reconstruction from RGB-D Camera (ICCV 2023)

## LiDAR

- **[AURORA-KITTI](https://doi.org/10.1016/j.inffus.2026.104830)**: Any-weather depth completion and denoising (Information Fusion 2026 online, 2027 issue) · [Code](https://github.com/Warwick-Jocelyn/AURORA-KITTI) · [Data](https://huggingface.co/datasets/JocelynW/AURORA-KITTI)
- **[SIMPC](https://proceedings.mlr.press/v306/zhang26il.html)**: Learning Self-Induced Mirror-Point Consistency for Unsupervised Point Cloud Denoising (ICML 2026)
- **[U-CAN](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html)**: Unsupervised Point Cloud Denoising with Consistency-Aware Noise2Noise Matching (NeurIPS 2025) · [Project](https://gloriasze.github.io/U-CAN/)
- **[P2P-Bridge](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf)**: Diffusion Bridges for 3D Point Cloud Denoising (ECCV 2024) · [Code](https://github.com/matvogel/P2P-Bridge)
- **[Project to Adapt](https://link.springer.com/article/10.1007/s11263-022-01726-1)**: Domain Adaptation for Depth Completion from Noisy and Sparse Sensor Data (IJCV 2023)

## Cross-Sensor and General Depth Restoration

- **[LingBot-Depth](https://doi.org/10.1007/978-3-032-37035-8_25)** · Masked Depth Modeling for Spatial Perception (ECCV 2026) · [Code](https://github.com/Robbyant/lingbot-depth) · [Data](https://huggingface.co/datasets/robbyant/mdm_depth) · [arXiv](https://arxiv.org/abs/2601.17895)
- **[PriorDA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html)** · Depth Anything with Any Prior (ICLR 2026) · [Code](https://github.com/SpatialVision/Prior-Depth-Anything) · [Project](https://prior-depth-anything.github.io/)
- **[Any2Full](https://doi.org/10.1007/978-3-032-37464-6_24)** · Any to Full: Prompting Depth Anything for Depth Completion in One Stage (ECCV 2026) · [Code](https://github.com/zhiyuandaily/Any2Full) · [arXiv](https://arxiv.org/abs/2603.05711)
- **[CDM](https://openreview.net/pdf?id=sWyX1BpeN4)** · Manipulation as in Simulation: Enabling Accurate Geometry Perception in Robots (ICLR 2026) · [Code](https://github.com/ByteDance-Seed/manip-as-in-sim-suite) · [Project](https://manipulation-as-in-simulation.github.io/)
- **[AdaDS](https://arxiv.org/abs/2602.09510)** · Metric Depth Estimation from Arbitrarily Degraded Low-Resolution Depth Prompts (NeurIPS 2026) · [Code](https://github.com/w2kun/AdaDS)
- **[MetricAnything](https://doi.org/10.1007/978-3-032-37016-7_16)**: Scaling Metric Depth Pretraining with Noisy Heterogeneous Sources (ECCV 2026) · [Code](https://github.com/metric-anything/metric-anything) · [arXiv](https://arxiv.org/abs/2601.22054)
- **[LDCM](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c2166d01fe4bcd694aba89f608737678-Abstract-Conference.html)** · Large Depth Completion Model from Sparse Observations (ICLR 2026) · [Code](https://github.com/aigc3d/LDCM) · [Project](https://pkqbajng.github.io/ldcm/)
- **[MobiFuse](https://doi.org/10.1109/TMC.2025.3601357)**: A High-Precision On-Device Depth Perception System With Multi-Data Fusion (IEEE TMC 2026) · [arXiv](https://arxiv.org/abs/2412.13848)
- **[G2-MonoDepth](https://doi.org/10.1109/TPAMI.2023.3346466)**: A General Framework of Generalized Depth Inference From Monocular RGB+X Data (TPAMI 2024) · [Code](https://github.com/Wang-xjtu/G2-MonoDepth)
- **[HAMMER](https://openaccess.thecvf.com/content/CVPR2023/papers/Jung_On_the_Importance_of_Accurate_Geometry_Data_for_Dense_3D_CVPR_2023_paper.pdf)** · On the Importance of Accurate Geometry Data for Dense 3D Vision Tasks (CVPR 2023) · [Data](https://github.com/Junggy/HAMMER-dataset)

## Preprints

- **[ADEPT](https://arxiv.org/abs/2612.21774)**: Robust Generative Depth Estimation from Any Depth Prompt (arXiv 2026-12)
- **[D2ToF](https://arxiv.org/abs/2611.18243)**: One-Step Diffusion for Depth Super-Resolution from Lightweight Single-Photon LiDAR Waveforms (arXiv 2026-11)
- **[UA-Depth](https://arxiv.org/abs/2611.01645)**: Uncertainty-Aware Depth Restoration for Material-Agnostic Object Manipulation (arXiv 2026-11)
- **[LingBot-Vision](https://arxiv.org/abs/2607.05247)** · Vision Pretraining for Dense Spatial Perception (arXiv 2026-07) · [Code](https://github.com/Robbyant/lingbot-vision) · [Project](https://technology.robbyant.com/lingbot-vision)
