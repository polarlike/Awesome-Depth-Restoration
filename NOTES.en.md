# Papers by year

[简体中文](NOTES.md) · **English**　　[Browse by sensor](README.en.md) · [BibTeX](references.bib)

[2026](#2026)　·　[2025](#2025)　·　[2023](#2023)　·　[Reading guide](#reading-guide)

## 2026

### LFRD² · IJCV

[Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond](https://doi.org/10.1007/s11263-026-03074-w)

Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng

**How can a model update its memory efficiently?** The conference version explicitly combines depth changes from earlier iterations. The journal paper adds a variant based on the Caputo–Fabrizio derivative. Its exponentially decaying kernel makes a recursive update possible.

Suppose each step retains half the previous memory. For depth changes of +4 mm and −1 mm, the second update gives 0.5 × 4 − 1 = 1 mm. This example illustrates the principle with a fixed decay rate. The recurrence updates memory once per step, while depth refinement can still take many steps.

The [publisher’s abstract](https://link.springer.com/article/10.1007/s11263-026-03074-w) reports five benchmarks covering synthetic and real under-display data, conventional ToF denoising and depth super-resolution. The authors label their public repository ICCV 2025. A separate journal implementation remains unverified.

## 2025

### LFRD² · ICCV

[Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)

Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia

**Can two identical depth values have different histories?** A pixel moves from 1,000 mm to 990 mm and back. Another stays at 1,000 mm throughout. Weighting changes from earlier iterations lets the model distinguish these trajectories.

For under-display imaging, UD-ToFnet first estimates depth from raw measurements. Section 3.2 discretizes the Caputo derivative using the L1 scheme and predicts the fractional order dynamically. Diffusion controls spatial interactions, a reaction term draws the estimate toward its initial value, and the memory term combines previous corrections. Time here measures iterations on one depth map.

SUD-ToF and RUD-ToF evaluate under-display restoration. FLAT tests conventional ToF denoising and NYUv2 tests depth super-resolution. Interpret the metrics separately for each task.

[Author code](https://github.com/wudiqx106/LFRD2) · [Preprint](https://arxiv.org/abs/2511.01704)

## 2023

### UD-ToFnet · TPAMI

[Depth Restoration in Under-Display Time-of-Flight Imaging](https://doi.org/10.1109/TPAMI.2022.3209905)

Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia

**Why denoise before computing depth?** An indirect time-of-flight camera estimates distance from the phase shift of modulated light. In an under-display setup the light crosses the panel twice, weakening the return. Raw measurements retain amplitude and phase information that can help correct noise and blur.

Figure 5 shows the two processing stages. A complex-valued network restores the 100 MHz measurements. The 20 MHz measurements help resolve phase ambiguity. A multi-scale network refines the resulting depth map. SUD-ToF simulates the degradation, while RUD-ToF contains real captures with and without the panel.

[Datasets and loading scripts](https://github.com/wudiqx106/UD-ToF-Dataset) · [Publication record](https://pubmed.ncbi.nlm.nih.gov/36155477/). The authors’ repository uses a 2022 label. This index follows the 2023 journal issue.

## Reading guide

Consider a cup in front of a wall. Small fluctuations on the cup may be noise. A sharp change at the rim separates two real surfaces. Averaging across it can place pixels in empty space.

Start with [2023](#2023) to understand the measurements, follow [2025](#2025) to see how past corrections influence depth, then read [2026](#2026) to examine the cost of updating memory.

### Does lower average error mean sharper boundaries?

[Table 5 of the ICCV paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf) reports these ablations on RUD-ToF.

| Configuration | MAE (mm) | RMSE (mm) |
| --- | ---: | ---: |
| Initial network | 17.29 | 31.11 |
| Refinement without the fractional term | 17.00 | 30.99 |
| Full model | **16.73** | **30.94** |

The full refinement reduces MAE by **0.56 mm** relative to the initial network. The last two rows isolate a smaller difference of **0.27 mm** associated with retaining the fractional term.

To check the rim, compare input, restored and reference depths along the same line. Inspect the location, height and width of the transition. Then measure errors separately on and off edges using one fixed reference mask.

[Back to the index](README.en.md)
