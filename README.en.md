# Sensor Depth Restoration and Denoising

[简体中文](README.md)　·　**English**

A reading list organized by sensor and acquisition method. The notes trace how depth errors arise and how restoration methods preserve object boundaries while removing noise.

[Browse by year](NOTES.en.md)　·　[Reading guide](NOTES.en.md#reading-guide)　·　[BibTeX](references.bib)

## Indirect time of flight (iToF)

### Under-display imaging

| Year | Venue | Notes | Approach | Resources |
| --- | --- | --- | --- | --- |
| 2026 | IJCV | [LFRD²](NOTES.en.md#2026) | Update memory recursively with an exponential kernel. | [Paper](https://doi.org/10.1007/s11263-026-03074-w) |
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
