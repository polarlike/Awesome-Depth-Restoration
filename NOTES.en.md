# Reading Notes

[简体中文](NOTES.md)　·　**English**　　|　　[Sensor Index](README.en.md)　·　[Datasets](#datasets)　·　[BibTeX](references.bib)

## Year Index

[2026 · LFRD²†](#2026)　　[2025 · LFRD²](#2025)　　[2023 · UD-ToFnet](#2023)

## 2026

**LFRD²† · Exponential memory and one-step recurrence**　[IJCV](https://doi.org/10.1007/s11263-026-03074-w)

The ICCV model uses a power-law kernel to weight past depth corrections. As refinement proceeds, the weight of each correction decays at a rate that depends on its age. Computing the history term directly therefore requires revisiting all earlier increments at every step.

The journal extension introduces the Caputo–Fabrizio derivative with an exponential kernel. The network predicts a fractional order $\alpha$ for each pixel and holds it fixed across iterations. All previous increments at that pixel then decay by the same factor $r$ at each step. For depth $u_t$ at iteration $t$ and a unit step size, the memory state $m_t$ follows this recurrence.

```math
m_t=r\,m_{t-1}+\frac{1-r}{\alpha}(u_t-u_{t-1}),\qquad r=e^{-\alpha/(1-\alpha)},\quad m_0=0.
```

**A single memory map summarizes the full history.** Expanding the recurrence gives relative weights of $1, r, r^2$ for the three most recent increments. Older contributions can be stored together, and the exponential kernel gives less weight to the distant past than the power-law kernel. At fixed resolution, computing the history term over $T$ iterations takes $O(T)$ work instead of $O(T^2)$, with constant storage for the memory state.

## 2025

**LFRD² · Fractional reaction–diffusion**　[ICCV](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)　·　[Code](https://github.com/wudiqx106/LFRD2)

LFRD² models depth refinement as a reaction–diffusion process. Adjacent pixels can lie on different surfaces at an object boundary. The model uses return amplitude, image features and sampling offsets to predict continuous convolution coefficients, adapting spatial propagation to local structure. The reaction term pulls the estimate toward the initial depth to limit drift.

Time here counts refinement steps on a single depth map. A Caputo derivative incorporates past corrections, with a learned fractional order $\alpha$ at each pixel. The L1 discretization assigns the following relative weight to an increment made $k$ steps ago.

```math
w_k=(k+1)^{1-\alpha}-k^{1-\alpha},\qquad k=0,1,\ldots,\quad 0<\alpha<1.
```

**Identical depth estimates can have different histories.** Consider two pixels with the same initial depth. One increases and then decreases by the same amount. The other stays fixed. The two corrections at the first pixel have opposite signs, but the more recent one carries greater weight, so they do not cancel. The next update can therefore differ even when the current depths and neighborhoods match.

## 2023

**UD-ToFnet · Complex-domain restoration and depth refinement**　[TPAMI](https://doi.org/10.1109/TPAMI.2022.3209905)　·　[Data](https://github.com/wudiqx106/UD-ToF-Dataset)

A display panel attenuates and blurs the return signal, making phase estimation more difficult. In an indirect time-of-flight camera with modulation frequency $f$, the line-of-sight distance $d$ depends on the wrapped phase $\phi$ and the integer cycle count $k$. Here $c$ denotes the speed of light.

```math
d=\frac{c}{4\pi f}\,(\phi+2\pi k).
```

**The higher frequency provides finer range estimates, while the lower frequency helps resolve cycle ambiguity.** For a given phase perturbation, increasing the frequency reduces the range error but also shortens the unambiguous range $c/(2f)$. UD-ToFnet uses a complex-valued network to denoise and deblur the 100 MHz measurements. It uses the 20 MHz measurements to determine the cycle count for the higher frequency.

After phase unwrapping, a multiscale depth enhancement block splits the feature channels into four branches. Three use 3×3, 5×5 and 7×7 convolutions, while the fourth passes its features through unchanged. Fusing the branches lets the network refine geometric detail using both local contours and the shape of the surrounding surfaces.

## Datasets

| Dataset | Task | Methods |
| --- | --- | --- |
| SUD-ToF (synthetic), RUD-ToF (real) | Under-display depth restoration | LFRD²†, LFRD², UD-ToFnet |
| FLAT | Conventional ToF depth denoising | LFRD²†, LFRD², UD-ToFnet |
| NYUv2 | Depth super-resolution | LFRD²†, LFRD² |
| DIML | Depth super-resolution | LFRD²† |

[Back to Year Index](#year-index)
