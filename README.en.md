# Depth Restoration and Denoising

[简体中文](README.md)　·　**English**

A collection of papers, code, datasets and reading notes on **depth restoration and denoising**, organized by sensor type and acquisition method.

## Contents

[Year Index](NOTES.en.md#year-index)　·　[Reading Notes](NOTES.en.md)　·　[Datasets](NOTES.en.md#datasets)　·　[BibTeX](references.bib)

- [Indirect Time of Flight](#indirect-time-of-flight) (iToF)
  - [Under-Display Depth Restoration](#under-display-depth-restoration)
- Direct Time of Flight (dToF) · *No entries yet*
- Structured Light · *No entries yet*
- Active Stereo · *No entries yet*
- LiDAR · *No entries yet*

## Indirect Time of Flight

### Under-Display Depth Restoration

Under-display ToF cameras receive light through a display panel that attenuates the signal and can introduce multipath interference. Restoration methods target the raw measurements, the estimated depth map, or both.

**Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond**  
*Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng*  
**IJCV 2026**　·　LFRD²†　[[Paper](https://doi.org/10.1007/s11263-026-03074-w)] [[Notes](NOTES.en.md#2026)]  
An exponential memory kernel accumulates depth increments recursively, reducing the cost of storing and processing past updates.

**Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond**  
*Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia*  
**ICCV 2025**　·　LFRD²　[[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)] [[Code](https://github.com/wudiqx106/LFRD2)] [[Notes](NOTES.en.md#2025)]  
A power-law kernel weights past depth increments during iterative refinement with learned spatial diffusion and a reaction term.

**Depth Restoration in Under-Display Time-of-Flight Imaging**  
*Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia*  
**TPAMI 2023**　·　UD-ToFnet　[[Paper](https://doi.org/10.1109/TPAMI.2022.3209905)] [[Data](https://github.com/wudiqx106/UD-ToF-Dataset)] [[Notes](NOTES.en.md#2023)]  
A complex-valued network denoises and deblurs raw measurements before dual-frequency phase unwrapping and multi-scale depth refinement.

---

<details>
<summary>Inclusion Criteria</summary>

The collection focuses on papers from leading computer vision and computational imaging conferences and journals. Topics include raw measurement restoration, depth map refinement and point cloud denoising. Within each category, papers are listed in reverse chronological order by conference year or journal issue year. Follow-up papers are listed separately when they introduce a new method.

</details>
