# Awesome-Depth-Restoration

**English**　·　[简体中文](README.zh-CN.md)　·　[BibTeX](references.bib)

[iToF](#indirect-time-of-flight)　·　[dToF](#direct-time-of-flight)　·　[Structured Light](#structured-light)　·　[Active Stereo](#active-stereo)　·　[LiDAR](#lidar)

<details>
<summary>Year Index</summary>

- **2026**　[LFRD²†](https://doi.org/10.1007/s11263-026-03074-w) · [DEPTHOR++](https://doi.org/10.1109/TPAMI.2026.3759378) · [PriorDA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html) · [SIMPC](https://proceedings.mlr.press/v306/zhang26il.html)
- **2025**　[LFRD²](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf) · [GIGA-ToF](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf) · [DEPTHOR](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf) · [SVDC](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf) · [U-CAN](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html)
- **2024**　[MTDNet](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf) · [BimodalPS](https://doi.org/10.1109/TPAMI.2022.3206265) · [RDFC-GAN](https://doi.org/10.1109/TPAMI.2024.3388004) · [PPFT](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf) · [P2P-Bridge](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf)
- **2023**　[UD-ToFnet](https://doi.org/10.1109/TPAMI.2022.3209905) · [DVSR / HVSR](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf) · [Consistent Depth Prediction](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf) · [Project to Adapt](https://link.springer.com/article/10.1007/s11263-022-01726-1)
- **2022**　[RADU](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf) · [RDF-GAN](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf)

</details>

## Indirect Time of Flight

- **Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond**  
  [LFRD²†](https://doi.org/10.1007/s11263-026-03074-w) · IJCV 2026 · Qiao et al.
- **Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond**  
  [LFRD²](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf) · ICCV 2025 · Qiao et al. · [Code](https://github.com/wudiqx106/LFRD2)
- **Consistent Time-of-Flight Depth Denoising via Graph-Informed Geometric Attention**  
  [GIGA-ToF](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf) · ICCV 2025 · Wang et al. · [Code](https://github.com/davidweidawang/GIGA-ToF)
- **Exploiting Dual-Correlation for Multi-frame Time-of-Flight Denoising**  
  [MTDNet](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf) · ECCV 2024 · Dong et al. · [Code](https://github.com/gtdong-ustc/multi-frame-tof-denoising)
- **Depth Restoration in Under-Display Time-of-Flight Imaging**  
  [UD-ToFnet](https://doi.org/10.1109/TPAMI.2022.3209905) · TPAMI 2023 · Qiao et al. · [Data](https://github.com/wudiqx106/UD-ToF-Dataset)
- **RADU: Ray-Aligned Depth Update Convolutions for ToF Data Denoising**  
  [RADU](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf) · CVPR 2022 · Schelling et al. · [Code](https://github.com/schellmi42/RADU)

## Direct Time of Flight

- **DEPTHOR++: Robust Depth Enhancement From a Real-World Lightweight dToF and RGB Guidance**  
  [DEPTHOR++](https://doi.org/10.1109/TPAMI.2026.3759378) · TPAMI 2026 (online) · Xiang et al.
- **DEPTHOR: Depth Enhancement from a Practical Light-Weight dToF Sensor and RGB Image**  
  [DEPTHOR](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf) · ICCV 2025 · Xiang et al. · [Code](https://github.com/ShadowBbBb/Depthor)
- **SVDC: Consistent Direct Time-of-Flight Video Depth Completion with Frequency Selective Fusion**  
  [SVDC](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf) · CVPR 2025 · Zhu et al. · [Code](https://github.com/Lan1eve/SVDC)
- **Consistent Direct Time-of-Flight Video Depth Super-Resolution**  
  [DVSR / HVSR](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf) · CVPR 2023 · Sun et al. · [Code](https://github.com/facebookresearch/DVSR) · [Project](https://zhsun0357.github.io/consistent_dtof_video/)

## Structured Light

- **BimodalPS: Causes and Corrections for Bimodal Multi-Path in Phase-Shifting Structured Light Scanners**  
  [BimodalPS](https://doi.org/10.1109/TPAMI.2022.3206265) · TPAMI 2024 · Zhang & Lau
- **RDFC-GAN: RGB-Depth Fusion CycleGAN for Indoor Depth Completion**  
  [RDFC-GAN](https://doi.org/10.1109/TPAMI.2024.3388004) · TPAMI 2024 · Wang et al. · [Code](https://github.com/midea-ai/RDFC-GAN)
- **RGB-Depth Fusion GAN for Indoor Depth Completion**  
  [RDF-GAN](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf) · CVPR 2022 · Wang et al. · [Code](https://github.com/midea-ai/RDFC-GAN)

## Active Stereo

- **Robust Depth Enhancement via Polarization Prompt Fusion Tuning**  
  [PPFT](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf) · CVPR 2024 · Ikemura et al. · [Code](https://github.com/lastbasket/Polarization-Prompt-Fusion-Tuning) · [Data](https://github.com/Junggy/HAMMER-dataset)
- **Consistent Depth Prediction for Transparent Object Reconstruction from RGB-D Camera**  
  [Consistent Depth Prediction](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf) · ICCV 2023 · Cai et al.

## LiDAR

- **Depth Anything with Any Prior**  
  [PriorDA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html) · ICLR 2026 · Wang et al. · [Code](https://github.com/SpatialVision/Prior-Depth-Anything)
- **SIMPC: Learning Self-Induced Mirror-Point Consistency for Unsupervised Point Cloud Denoising**  
  [SIMPC](https://proceedings.mlr.press/v306/zhang26il.html) · ICML 2026 · Zhang et al.
- **U-CAN: Unsupervised Point Cloud Denoising with Consistency-Aware Noise2Noise Matching**  
  [U-CAN](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html) · NeurIPS 2025 · Zhou et al. · [Project](https://gloriasze.github.io/U-CAN/)
- **P2P-Bridge: Diffusion Bridges for 3D Point Cloud Denoising**  
  [P2P-Bridge](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf) · ECCV 2024 · Vogel et al. · [Code](https://github.com/matvogel/P2P-Bridge)
- **Project to Adapt: Domain Adaptation for Depth Completion from Noisy and Sparse Sensor Data**  
  [Project to Adapt](https://link.springer.com/article/10.1007/s11263-022-01726-1) · IJCV 2023 · Lopez-Rodriguez et al.
