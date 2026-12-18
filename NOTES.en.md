# Reading Notes

[简体中文](NOTES.md)　·　**English**　　|　　[Sensor Index](README.en.md)　·　[Datasets](#datasets)　·　[BibTeX](references.bib)

## Year Index

[IJCV 2026 · LFRD²†](#2026)　　[ICCV 2025 · LFRD²](#2025)　　[TPAMI 2023 · UD-ToFnet](#2023)

## 2026

**LFRD²† · Exponential memory and one-step recurrence**　[IJCV](https://doi.org/10.1007/s11263-026-03074-w)

LFRD² (ICCV 2025) weights past depth increments with a power-law kernel. Each weight decays at a rate that depends on how many iterations have elapsed since the correction. Computing the history term directly requires revisiting all previous increments at every step.

LFRD²† (IJCV 2026) uses the exponential kernel of the Caputo–Fabrizio derivative. The network predicts a fractional order $\alpha$ for each pixel and holds it fixed across iterations. At a given pixel, the weights of all past increments therefore decay by the same factor $r$ at each step. Let $u_t$ denote the depth estimate at iteration $t$. With a unit step size, the memory state $m_t$ satisfies the following recurrence.

```math
m_t=r\,m_{t-1}+\frac{1-r}{\alpha}(u_t-u_{t-1}),\qquad r=e^{-\alpha/(1-\alpha)},\quad m_0=0.
```

**One memory map captures the weighted history.** The three most recent increments have relative weights $1, r, r^2$. Since all past weights decay by the same factor, the model can rescale the accumulated history once and add the latest correction. At fixed resolution, this reduces the cost of computing the history term over $T$ iterations from $O(T^2)$ to $O(T)$ and keeps storage for the history constant.

## 2025

**LFRD² · Fractional reaction–diffusion**　[ICCV](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)　·　[Code](https://github.com/wudiqx106/LFRD2)

LFRD² models depth refinement as a reaction–diffusion process. Adjacent pixels can lie on different surfaces at an object boundary. The model uses return amplitude, image features and sampling offsets to predict continuous convolution coefficients, adapting spatial propagation to local structure. The reaction term pulls the estimate toward the initial depth to limit drift.

The time variable indexes successive refinements of a single depth map. A Caputo derivative incorporates past corrections, with a learned fractional order $\alpha$ at each pixel. The L1 discretization assigns the following relative weight to an increment made $k$ steps ago.

```math
w_k=(k+1)^{1-\alpha}-k^{1-\alpha},\qquad k=0,1,\ldots,\quad 0<\alpha<1.
```

**Pixels with the same depth can receive different updates.** Consider two pixels with the same initial depth. The depth at one pixel increases and then decreases by the same amount, while the depth at the other stays fixed. The two corrections at the first pixel have opposite signs, but the more recent one carries greater weight, so they do not cancel. The history term retains this difference even after the two depth estimates coincide.

## 2023

**UD-ToFnet · Complex-domain restoration and depth refinement**　[TPAMI](https://doi.org/10.1109/TPAMI.2022.3209905)　·　[Data](https://github.com/wudiqx106/UD-ToF-Dataset)

A display panel attenuates and blurs the return signal, making phase estimation more difficult. In an indirect time-of-flight camera with modulation frequency $f$, the line-of-sight distance $d$ depends on the wrapped phase $\phi$ and the integer cycle count $k$. Here $c$ denotes the speed of light.

```math
d=\frac{c}{4\pi f}\,(\phi+2\pi k).
```

**The higher frequency provides finer range estimates, while the lower frequency helps resolve cycle ambiguity.** For a given phase perturbation, increasing the frequency reduces the range error but also shortens the unambiguous range $c/(2f)$. UD-ToFnet denoises and deblurs the 100 MHz measurements with a complex-valued network. The 20 MHz measurements guide phase unwrapping by resolving the cycle count at 100 MHz.

After phase unwrapping, a multiscale depth enhancement block splits the feature channels into four branches. Three use 3×3, 5×5 and 7×7 convolutions, while the fourth passes its features through unchanged. Fusing the branches lets the network refine geometric detail using both local contours and the shape of the surrounding surfaces.

## Datasets

| Dataset | Task | Methods |
| --- | --- | --- |
| SUD-ToF (synthetic), RUD-ToF (real) | Under-display depth restoration | LFRD²†, LFRD², UD-ToFnet |
| FLAT | Conventional ToF depth denoising | LFRD²†, LFRD², UD-ToFnet |
| NYUv2 | Depth super-resolution | LFRD²†, LFRD² |
| DIML | Depth super-resolution | LFRD²† |

[Back to Year Index](#year-index)
