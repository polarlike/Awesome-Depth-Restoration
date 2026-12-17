# Sensor Depth Restoration and Denoising

[简体中文](README.md)　·　**English**

This repository collects research on **depth restoration and denoising** across sensors and acquisition methods. It focuses on papers from leading conferences and journals in computer vision, computational imaging and image processing. The collection is designed to help readers find related work, compare algorithms and follow developments over time.

The scope spans raw sensor measurements, depth maps and 3D point clouds. Methods for the same task can have different input requirements. Some need raw measurements at multiple phase offsets, others work with a single depth map, and some use a color image for structural guidance.

Papers are grouped by **sensor and acquisition method**, with the newest publications first in each group. Select a method for a close reading of the paper, its assumptions and the evidence behind its results. Links to papers, code and datasets appear alongside each entry.

**Sensor index**　·　[Year index](NOTES.en.md#year-index)　·　[Reading notes](NOTES.en.md)　·　[Comparative reading](NOTES.en.md#reading-guide)　·　[BibTeX](references.bib)

## Indirect time of flight (iToF) · Under-display imaging

| Year | Venue | Method | Approach | Resources |
| --- | --- | --- | --- | --- |
| 2026 | IJCV | [LFRD²†](NOTES.en.md#2026) | Update memory recursively with an exponential kernel. | [Paper](https://doi.org/10.1007/s11263-026-03074-w) |
| 2025 | ICCV | [LFRD²](NOTES.en.md#2025) | Weight past depth corrections with fractional reaction–diffusion. | [Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf) · [Code](https://github.com/wudiqx106/LFRD2) |
| 2023 | TPAMI | [UD-ToFnet](NOTES.en.md#2023) | Restore complex measurements, then refine depth at multiple scales. | [Paper](https://doi.org/10.1109/TPAMI.2022.3209905) · [Data](https://github.com/wudiqx106/UD-ToF-Dataset) |

## Other acquisition methods

| Sensor | Coverage |
| --- | --- |
| Direct time of flight (dToF) | No papers yet |
| Structured light | No papers yet |
| Active stereo | No papers yet |
| LiDAR | No papers yet |

<details>
<summary>Adding a paper</summary>

Choose the primary acquisition method. List the paper in reverse publication order using the conference year or journal issue year. Link the publisher and verified author resources. Add the corresponding reading notes and BibTeX entry, then mirror the update in the Chinese index.

</details>
