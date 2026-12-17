# Depth Restoration and Denoising

[简体中文](README.md)　·　**English**　　|　　[Year Index](NOTES.en.md#year-index)　·　[Reading Notes](NOTES.en.md)　·　[Comparative Analysis](NOTES.en.md#reading-guide)　·　[BibTeX](references.bib)

Depth restoration estimates scene geometry from noisy, biased or incomplete measurements. How these errors affect depth depends on the sensing principle. In single-frequency indirect time-of-flight imaging, a one-cycle phase unwrapping error shifts the estimated range by one full ambiguity interval. In rectified stereo, doubling the range quadruples the first-order depth error for a fixed disparity perturbation.

This index focuses on **raw measurement restoration, depth map refinement and point cloud denoising** at leading computer vision and computational imaging venues. The reading notes compare how each method models degradation, which observations it requires and how its evaluation measures geometric accuracy.

## Sensor Index

- [Indirect Time of Flight](#indirect-time-of-flight) (iToF)
  - [Under-Display Depth Restoration](#under-display-depth-restoration)
- Direct Time of Flight (dToF) · *No entries yet*
- Structured Light · *No entries yet*
- Active Stereo · *No entries yet*
- LiDAR · *No entries yet*

## Indirect Time of Flight

### Under-Display Depth Restoration

A display panel attenuates the return signal and can introduce multipath interference. UD-ToFnet corrects complex-valued measurements before phase unwrapping and refines depth afterwards. The two LFRD² models investigate how past updates influence iterative depth refinement.

**Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond**  
*Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng*  
**IJCV 2026**　·　LFRD²†　[[Paper](https://doi.org/10.1007/s11263-026-03074-w)] [[Notes](NOTES.en.md#2026)]  
An exponential memory kernel accumulates depth increments recursively, reducing the cost of storing and processing past updates.

**Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond**  
*Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia*  
**ICCV 2025**　·　LFRD²　[[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)] [[Code](https://github.com/wudiqx106/LFRD2)] [[Notes](NOTES.en.md#2025)]  
A time-fractional derivative weights past depth increments during refinement with learned spatial diffusion and a reaction term.

**Depth Restoration in Under-Display Time-of-Flight Imaging**  
*Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia*  
**TPAMI 2023**　·　UD-ToFnet　[[Paper](https://doi.org/10.1109/TPAMI.2022.3209905)] [[Data](https://github.com/wudiqx106/UD-ToF-Dataset)] [[Notes](NOTES.en.md#2023)]  
A complex-valued network denoises and deblurs raw measurements before dual-frequency phase unwrapping and multi-scale depth refinement.

---

<details>
<summary>Inclusion Criteria</summary>

Papers are grouped by their primary sensing modality and listed in reverse chronological order. Dates follow the conference year or journal issue. Journal extensions receive a separate entry when they introduce a substantive methodological change. Resource links point to the paper and verified author releases.

</details>
