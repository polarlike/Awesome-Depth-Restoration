# Reading Notes

[简体中文](NOTES.md)　·　**English**　　|　　[Sensor Index](README.en.md)　·　[Datasets](#datasets)　·　[BibTeX](references.bib)

## Year Index

[2026 · LFRD²†](#2026)　　[2025 · LFRD²](#2025)　　[2023 · UD-ToFnet](#2023)

## 2026

**LFRD²† · Exponential memory and one-step recurrence**　[IJCV](https://doi.org/10.1007/s11263-026-03074-w)

The journal extension uses the Caputo–Fabrizio derivative. Each pixel retains the same fractional order $\alpha$ throughout refinement, so all past increments at that pixel decay by the same factor $r$ at each step. For depth $u_t$ at iteration $t$ and unit step size, the memory update combines the previous state with the latest depth increment.

```math
m_t=r\,m_{t-1}+\frac{1-r}{\alpha}(u_t-u_{t-1}),\qquad r=e^{-\alpha/(1-\alpha)},\quad m_0=0.
```

## 2025

**LFRD² · Fractional reaction–diffusion**　[ICCV](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)　·　[Code](https://github.com/wudiqx106/LFRD2)

Diffusion propagates depth information across neighboring pixels. The reaction term pulls the estimate toward the initial depth. Time indexes refinement steps on a single depth map. A learned per-pixel order $\alpha$ controls how strongly past corrections influence the update. In the L1 discretization of the Caputo derivative, an increment from $k$ steps ago has relative weight

```math
w_k=(k+1)^{1-\alpha}-k^{1-\alpha},\qquad k=0,1,\ldots,\quad 0<\alpha<1.
```

## 2023

**UD-ToFnet · Complex-domain restoration and depth refinement**　[TPAMI](https://doi.org/10.1109/TPAMI.2022.3209905)　·　[Data](https://github.com/wudiqx106/UD-ToF-Dataset)

Range $d$ depends on both the wrapped phase $\phi$ and the integer cycle count $k$. UD-ToFnet denoises and deblurs the 100 MHz measurements in the complex domain, uses the 20 MHz measurements to resolve the cycle count, then refines depth with a multiscale network. Here $c$ denotes the speed of light and $f$ the modulation frequency.

```math
d=\frac{c}{4\pi f}\,(\phi+2\pi k).
```

## Datasets

| Dataset | Task | Methods |
| --- | --- | --- |
| SUD-ToF (synthetic), RUD-ToF (real) | Under-display depth restoration | LFRD²†, LFRD², UD-ToFnet |
| FLAT | Conventional ToF depth denoising | LFRD²†, LFRD², UD-ToFnet |
| NYUv2 | Depth super-resolution | LFRD²†, LFRD² |
| DIML | Depth super-resolution | LFRD²† |

[Back to Year Index](#year-index)
