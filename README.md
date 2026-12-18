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

- **[LFRD²†](https://doi.org/10.1007/s11263-026-03074-w)** · IJCV 2026 · Qiao et al.
- **[LFRD²](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)** · ICCV 2025 · Qiao et al. · [Code](https://github.com/wudiqx106/LFRD2)
- **[GIGA-ToF](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf)** · ICCV 2025 · Wang et al. · [Code](https://github.com/davidweidawang/GIGA-ToF)
- **[MTDNet](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf)** · ECCV 2024 · Dong et al. · [Code](https://github.com/gtdong-ustc/multi-frame-tof-denoising)
- **[UD-ToFnet](https://doi.org/10.1109/TPAMI.2022.3209905)** · TPAMI 2023 · Qiao et al. · [Data](https://github.com/wudiqx106/UD-ToF-Dataset)
- **[RADU](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf)** · CVPR 2022 · Schelling et al. · [Code](https://github.com/schellmi42/RADU)

## Direct Time of Flight

- **[DEPTHOR++](https://doi.org/10.1109/TPAMI.2026.3759378)** · TPAMI 2026 (online) · Xiang et al.
- **[DEPTHOR](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf)** · ICCV 2025 · Xiang et al. · [Code](https://github.com/ShadowBbBb/Depthor)
- **[SVDC](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf)** · CVPR 2025 · Zhu et al. · [Code](https://github.com/Lan1eve/SVDC)
- **[DVSR / HVSR](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf)** · CVPR 2023 · Sun et al. · [Code](https://github.com/facebookresearch/DVSR) · [Project](https://zhsun0357.github.io/consistent_dtof_video/)

## Structured Light

- **[BimodalPS](https://doi.org/10.1109/TPAMI.2022.3206265)** · TPAMI 2024 · Zhang & Lau
- **[RDFC-GAN](https://doi.org/10.1109/TPAMI.2024.3388004)** · TPAMI 2024 · Wang et al. · [Code](https://github.com/midea-ai/RDFC-GAN)
- **[RDF-GAN](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf)** · CVPR 2022 · Wang et al. · [Code](https://github.com/midea-ai/RDFC-GAN)

## Active Stereo

- **[PPFT](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf)** · CVPR 2024 · Ikemura et al. · [Code](https://github.com/lastbasket/Polarization-Prompt-Fusion-Tuning) · [Data](https://github.com/Junggy/HAMMER-dataset)
- **[Consistent Depth Prediction](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf)** · ICCV 2023 · Cai et al.

## LiDAR

- **[PriorDA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html)** · ICLR 2026 · Wang et al. · [Code](https://github.com/SpatialVision/Prior-Depth-Anything)
- **[SIMPC](https://proceedings.mlr.press/v306/zhang26il.html)** · ICML 2026 · Zhang et al.
- **[U-CAN](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html)** · NeurIPS 2025 · Zhou et al. · [Project](https://gloriasze.github.io/U-CAN/)
- **[P2P-Bridge](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf)** · ECCV 2024 · Vogel et al. · [Code](https://github.com/matvogel/P2P-Bridge)
- **[Project to Adapt](https://link.springer.com/article/10.1007/s11263-022-01726-1)** · IJCV 2023 · Lopez-Rodriguez et al.
