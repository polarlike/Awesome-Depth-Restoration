# Reading notes

[简体中文](NOTES.md)　·　**English**　｜　[Sensor index](README.en.md)　·　[Comparative reading](#reading-guide)　·　[BibTeX](references.bib)

## Year index

| Year | Paper | Focus |
| --- | --- | --- |
| [2026](#2026) | IJCV · LFRD²† | Exponential memory and regional differences in error |
| [2025](#2025) | ICCV · LFRD² | Spatial diffusion, the initial estimate and past increments |
| [2023](#2023) | TPAMI · UD-ToFnet | Propagation of measurement error and transfer evaluation |

## 2026

### LFRD²† · How exponential memory changes depth refinement

**One stored state can carry the influence of many earlier corrections.** This works because every old increment loses the same fraction of its weight at each step.

#### From a weighted sum to a recurrence

Let $u_t$ denote the depth at iteration $t$ and $\Delta u_t=u_t-u_{t-1}$ its latest correction. The journal extension introduces a Caputo–Fabrizio derivative. Consider one pixel with a unit time step, zero initial memory and an order $0<\alpha<1$ shared across iterations. Expanding the recurrence gives

```math
\begin{aligned}
r&=\exp\left(-\frac{\alpha}{1-\alpha}\right),\qquad b=\frac{1-r}{\alpha},\\
m_t&=b\,\Delta u_t+r\,m_{t-1}\\
&=b\sum_{j=0}^{t-1}r^j\Delta u_{t-j}.
\end{aligned}
```

The three latest corrections carry weights $b,\;br,\;br^2$, newest first. Since the ratio between successive weights is always $r$, older corrections can be combined and then discounted together. The power-law weights in the conference model lack this property. Switching to exponential memory changes the influence of earlier corrections as well as the computational cost.

#### Memory decay at a fixed fractional order

Both kernels weight past depth increments. To isolate the rate of decay, normalize the weight of a new increment to one. For a fixed pixel, a fixed order and unit time steps, the Caputo L1 discretization and the Caputo–Fabrizio (CF) recurrence give the following relative weights after $k$ steps.

```math
\begin{aligned}
w_{\mathrm{Caputo}}(k)&=(k+1)^{1-\alpha}-k^{1-\alpha},\\
w_{\mathrm{CF}}(k)&=\exp\!\left(-\frac{k\alpha}{1-\alpha}\right).
\end{aligned}
```

At α = 0.5, the relative weights after three steps are **26.8%** and **5.0%**, respectively. The exponential kernel retains a fixed fraction at each step. The power-law kernel loses a progressively smaller fraction as the increment ages. Identical order maps therefore imply different weighting of past updates. The weights alone do not establish which model will yield lower depth error.

At a fixed resolution, the cost of accumulating history over $T$ steps falls from $O(T^2)$ with explicit summation to $O(T)$ with the recurrence. End-to-end inference time also depends on feature extraction and spatial propagation.

#### Better boundaries and larger errors on the most corrupted pixels

RUD-ToF mean absolute error in millimeters. The change column subtracts the original model from the recursive variant.

| Region | LFRD² | LFRD²† | Change |
| --- | ---: | ---: | ---: |
| Full image | 16.73 | 16.67 | −0.06 |
| Depth boundaries | 25.84 | 25.25 | **−0.59** |
| Fine structures | 22.70 | 22.69 | −0.01 |
| Flat regions | 7.63 | 7.27 | −0.36 |
| Largest input errors | 25.72 | 26.04 | **+0.32** |

The full-image error falls by 0.06 mm. At depth boundaries it falls by 0.59 mm, yet the change on fine structures is only 0.01 mm. **Lower error near a boundary can coexist with a loss of shape.** For a narrow object, both edges can move inward while nearby background pixels become more accurate.

The boundary mask uses gradients of reference depth. The high-error mask selects the 20% of valid pixels with the largest input errors. These masks can overlap. The two averages alone cannot establish whether the most damaged boundaries improved. A useful test would split a fixed set of boundary pixels by initial error and compare the change in edge displacement in each group.

## 2025

### LFRD² · Spatial diffusion and memory across iterations

**Spatial diffusion controls how neighboring pixels interact. Fractional memory accounts for earlier corrections at the same pixel.** Time here counts refinement steps on one depth map, so even a single frame has a history.

#### From PM diffusion to fractional reaction–diffusion

For under-display restoration, UD-ToFnet supplies an initial depth $u_0$. Let $F_n$ combine diffusion and reaction at step $n$. In the L1 discretization of the Caputo derivative with unit time steps, the newest increment has weight $a_0=1$. Isolating it gives

```math
\begin{aligned}
F_n&=\nabla\cdot(g_n\nabla u_n)+\lambda(u_0-u_n),\\
\Delta u_{n+1}&=\Gamma(2-\alpha)F_n-\underbrace{\sum_{k=1}^{n}a_k\,\Delta u_{n+1-k}}_{H_n},\\
a_k&=(k+1)^{1-\alpha}-k^{1-\alpha}.
\end{aligned}
```

- **Diffusion** follows the Perona–Malik formulation. Lower learned conductance $g_n$ across an edge limits mixing between the two surfaces.
- **Reaction** draws the estimate back toward the initial depth with strength $\lambda$. This can limit excessive smoothing. A displaced initial contour can also make the reaction term oppose a useful correction.
- **History** combines signed increments from past steps. The update subtracts this sum from the scaled driving term. The order also changes the multiplier on $F_n$, affecting both the present response and the weights on earlier steps.

As α approaches 1, every historical weight with $k\geq 1$ tends to zero and the multiplier on the current driving term tends to one. Spatial diffusion and the pull toward the initial depth both remain. This limit separates the role of the fractional order from that of spatial conductance.

#### Why a round trip leaves a residual

Pixel A moves from 1,000 to 990 and back to 1,000 mm. Pixel B stays at 1,000 mm. At α = 0.5, the two most recent increments at A are +10 and −10 mm, newest first. Substitution gives

```math
\begin{aligned}
H_A&=10(\sqrt{2}-1)-10(\sqrt{3}-\sqrt{2})\\
&\approx 0.964\,\mathrm{mm},\qquad H_B=0.
\end{aligned}
```

With the same $F_n$, the next estimate at A lies **0.96 mm below** the one at B. The difference comes entirely from the order of the corrections. Suppose the current driving term is zero. If the true depth is 990 mm, the history term helps A. If it is 1,000 mm, that same term moves A away from an already correct value. Remembering a trajectory does not establish which step was accurate.

#### Interpreting the ablation

The three configurations below use RUD-ToF. Errors are in millimeters.

| Configuration | MAE | RMSE |
| --- | ---: | ---: |
| Initial network | 17.29 | 31.11 |
| Integer-order refinement | 17.00 | 30.99 |
| Full model | 16.73 | 30.94 |

The full refinement reduces MAE by **0.56 mm**. Integer-order refinement accounts for a 0.29 mm reduction relative to the initial network. Switching to fractional refinement gives another **0.27 mm**. Parameter count and computation also change, limiting the attribution of this difference to memory alone.

The continuous convolution branch already receives amplitude and depth features. Feeding it the current depth map directly raised MAE from 16.73 to 16.91 mm. This comparison concerns **how propagation parameters are estimated**. Depth remains the state being refined, so the result does not show that the full model can dispense with it.

## 2023

### UD-ToFnet · Phase perturbations and cycle errors

**Equal depths can come from measurements with very different reliability.** In indirect time-of-flight imaging, return amplitude affects the sensitivity of phase to measurement noise. Converting the measurement to depth alone discards that information.

#### What raw measurements retain

Let $I$ and $Q$ denote the in-phase and quadrature components, $A$ the amplitude and $\phi$ the phase. For nonzero amplitude and a small perturbation away from a phase discontinuity, the first-order expansion is

```math
\begin{aligned}
I+iQ&=A e^{i\phi},\qquad A^2=I^2+Q^2,\\
\delta\phi&\approx\frac{I\,\delta Q-Q\,\delta I}{A^2}.
\end{aligned}
```

If the two noise components are independent with equal standard deviation $\sigma$, the phase error has an approximate standard deviation of $\sigma/A$. In this small-noise regime, halving the return amplitude roughly doubles the phase uncertainty. Complex-domain restoration can use this amplitude cue before conversion to depth.

#### Why the two frequencies serve different purposes

Let $c$ be the speed of light, $f$ the modulation frequency and $k$ the integer cycle count selected during unwrapping. The ideal single-path model gives the range along the viewing ray and its error as

```math
\begin{aligned}
d&=\frac{c}{4\pi f}(\phi+2\pi k),\\
\Delta d&=\frac{c}{4\pi f}\Delta\phi+\frac{c}{2f}\Delta k.
\end{aligned}
```

At 100 MHz, a 0.01 radian phase error translates to about **2.39 mm**. A one-cycle error produces a shift of about **1.5 m**. The same depth metric includes both effects despite their very different scales.

UD-ToFnet restores the 100 MHz measurements with a complex-valued network, uses the 20 MHz measurements to help select the cycle count, then refines depth at multiple scales. Selecting cycles with reference depth removes part of the unwrapping problem. Such evaluations should be reported separately from those that use sensor measurements alone.

#### Separating pretraining from the training schedule

All four configurations use the real RUD-ToF test set. Synthetic pretraining uses SUD-ToF. Errors are in millimeters.

| Training procedure | MAE | RMSE |
| --- | ---: | ---: |
| Real data only, separate subnet training | 19.21 | 34.32 |
| Synthetic initialization, separate subnet training | 18.71 | 32.12 |
| Synthetic initialization, end-to-end training | 17.99 | 32.75 |
| Synthetic initialization, complex subnet first, then joint training | 17.29 | 31.11 |

With separate subnet training held fixed, synthetic pretraining reduces MAE by **0.50 mm**. The 1.92 mm gap between the first and last rows also includes changes in training order and joint optimization. All four configurations use real training data, so these results cannot establish zero-shot transfer performance.

The two middle rows tell a different story. End-to-end training lowers MAE by 0.72 mm while increasing RMSE by 0.63 mm. RMSE gives more weight to large errors. Error quantiles and the rate of cycle mistakes would help determine whether a small set of severe errors got worse.

## Reading guide

### Boundary displacement and transition width

A depth profile crossing a desk edge can shift sideways or broaden around a fixed center. Both effects can raise error near the boundary. An average over the region makes them difficult to separate.

**Proposed comparison**　Select profiles with a single depth step and stable surfaces on both sides. Fix the 10%, 50% and 90% thresholds using the reference foreground and background depths. For each iteration $t$, record the crossing positions along the same line. The 50% crossing defines the edge center.

```math
E_{\mathrm{shift}}(t)=|x_t-x_{\mathrm{ref}}|,\qquad W_t=|x_{90\%,t}-x_{10\%,t}|.
```

Here $x_t$ and $x_{\mathrm{ref}}$ denote the estimated and reference centers. Displacement and transition width are measured in pixels. Report the fraction of profiles with missing or multiple crossings separately to avoid selecting only easy boundaries.

| Observation | Interpretation |
| --- | --- |
| Displacement falls while transition width grows | Localization improves but the contour blurs |
| Displacement stays fixed while width approaches the reference | Sharpness improves but the location bias remains |
| Displacement falls and then rises | Later steps undo an earlier correction |

Hold initial depth, spatial propagation, iteration count and evaluation masks fixed. Compare integer-order refinement, power-law memory and exponential memory using the trajectory of edge displacement, transition width and signed increments. This separates **an edge that never reached the correct location** from **one that was corrected and then displaced again**.

<details>
<summary>Papers and resources</summary>

**IJCV 2026** · [Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond](https://doi.org/10.1007/s11263-026-03074-w)

Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng

Section 4.3 and Tables 1–3 cover the recurrence and regional results.

**ICCV 2025** · [Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)

Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia

[Code](https://github.com/wudiqx106/LFRD2) · [Preprint](https://arxiv.org/abs/2511.01704) · Section 3.2 and Tables 5–6 cover the update and ablations.

**TPAMI 2023** · [Depth Restoration in Under-Display Time-of-Flight Imaging](https://doi.org/10.1109/TPAMI.2022.3209905)

Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia

[Data and loading scripts](https://github.com/wudiqx106/UD-ToF-Dataset) · [Journal issue](https://pubmed.ncbi.nlm.nih.gov/36155477/) · Figure 5 and Tables 4–5 cover dual-frequency processing and training strategies.

</details>

[Sensor index](README.en.md)　·　[Year index](#year-index)　·　[BibTeX](references.bib)
