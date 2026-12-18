# Reading Notes

[简体中文](NOTES.md)　·　**English**　　|　　[Sensor Index](README.en.md)　·　[Datasets](#datasets)　·　[BibTeX](references.bib)

## Year Index

| Year | Paper | Venue | Sensor | Task |
| --- | --- | --- | --- | --- |
| **[2026](#2026)** | [LFRD²†](#paper-lfrd-cf) | IJCV | iToF | Under-display restoration |
|  | [DEPTHOR++](#paper-depthor-plus) | TPAMI (online) | dToF | Anomalous range detection |
|  | [PriorDA](#paper-priorda) | ICLR | LiDAR | Measured depth upsampling |
|  | [SIMPC](#paper-simpc) | ICML | LiDAR | Mirror-point denoising |
| **[2025](#2025)** | [LFRD²](#paper-lfrd) | ICCV | iToF | Under-display restoration |
|  | [GIGA-ToF](#paper-giga) | ICCV | iToF | Temporal graph fusion |
|  | [DEPTHOR](#paper-depthor) | ICCV | dToF | Sparse range enhancement |
|  | [SVDC](#paper-svdc) | CVPR | dToF | Video depth completion |
|  | [U-CAN](#paper-ucan) | NeurIPS | LiDAR | Unsupervised point denoising |
| **[2024](#2024)** | [MTDNet](#paper-mtdnet) | ECCV | iToF | Multi-frame multipath correction |
|  | [BimodalPS](#paper-bimodalps) | TPAMI | Structured light | Phase-shifting multipath separation |
|  | [RDFC-GAN](#paper-rdfc-gan) | TPAMI | Structured light | Indoor completion with planar constraints |
|  | [PPFT](#paper-ppft) | CVPR | Active stereo | Polarization-guided enhancement |
|  | [P2P-Bridge](#paper-p2p-bridge) | ECCV | LiDAR | Mobile scan denoising |
| **[2023](#2023)** | [UD-ToFnet](#paper-udtof) | TPAMI | iToF | Under-display restoration |
|  | [DVSR / HVSR](#paper-dvsr) | CVPR | dToF | Video depth super-resolution |
|  | [Cai et al.](#paper-cai) | ICCV | Active stereo | Transparent object depth repair |
|  | [Project to Adapt](#paper-project-to-adapt) | IJCV | LiDAR | Projection artifacts and completion |
| **[2022](#2022)** | [RADU](#paper-radu) | CVPR | iToF | Ray-aligned denoising |
|  | [RDF-GAN](#paper-rdf-gan) | CVPR | Structured light | Indoor depth completion |

## 2026

<a name="paper-lfrd-cf"></a>

### LFRD²† · Exponential memory and one-step recurrence

[IJCV 2026](https://doi.org/10.1007/s11263-026-03074-w)

LFRD² (ICCV 2025) weights past depth increments with a power-law kernel. Each weight decays at a rate that depends on how many iterations have elapsed since the correction. Computing the history term directly requires revisiting all previous increments at every step.

LFRD²† (IJCV 2026) uses the exponential kernel of the Caputo–Fabrizio derivative. The network predicts a fractional order $\alpha$ for each pixel and holds it fixed across iterations. At a given pixel, the weights of all past increments therefore decay by the same factor $r$ at each step. Let $u_t$ denote the depth estimate at iteration $t$. With a unit step size, the memory state $m_t$ satisfies the following recurrence.

```math
m_t=r\,m_{t-1}+\frac{1-r}{\alpha}(u_t-u_{t-1}),\qquad r=e^{-\alpha/(1-\alpha)},\quad m_0=0.
```

**One memory map captures the weighted history.** The three most recent increments have relative weights $1, r, r^2$. Since all past weights decay by the same factor, the model can rescale the accumulated history once and add the latest correction. At fixed resolution, this reduces the cost of computing the history term over $T$ iterations from $O(T^2)$ to $O(T)$ and keeps storage for the history constant.

<a name="paper-depthor-plus"></a>

### DEPTHOR++ · Anomalous range detection

**TPAMI 2026 (online)**　[[Paper](https://doi.org/10.1109/TPAMI.2026.3759378)] [[Preprint](https://arxiv.org/abs/2509.26498)]

A lightweight direct ToF sensor can return plausible but misplaced ranges near a mirror. Treating every return as a reliable metric constraint can spread a local error into a large region. DEPTHOR++ simulates missing, displaced and anomalous measurements during training and checks their reliability at inference.

```math
G_i=\tanh\!\left(\frac{|G_i^{\rm abs}-G_i^{\rm rel}|}{\delta}\right),\qquad A_i=G_i+S_i.
```

The monocular prior and sensor can disagree in scale while preserving relative order. The model compares their rank scores at each sample, with $\delta$ controlling sensitivity, then adds a structural inconsistency score $S_i$. An adaptive threshold rejects suspicious returns before dense reconstruction.

<a name="paper-priorda"></a>

### PriorDA · Measured depth upsampling

**ICLR 2026**　[[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/990a88cb9b87b9d8e9922d6a24aa41f7-Abstract-Conference.html)] [[Code](https://github.com/SpatialVision/Prior-Depth-Anything)]

A monocular prediction captures relative geometry, but the scale error can vary across the image. For each missing location $q$, PriorDA fits a local scale $s_q$ and shift $t_q$ using nearby valid measurements. Distance weighting gives closer observations more influence on the metric alignment.

```math
\widehat D(q)=s_q D_{\rm pred}(q)+t_q.
```

Changes in the neighbor set can introduce discontinuities in the initial fill. A conditional model refines the aligned map with image geometry. The LiDAR entry here refers to measured low-resolution ARKitScenes inputs. The framework also handles sparse points and missing regions.

<a name="paper-simpc"></a>

### SIMPC · Mirror-point denoising

**ICML 2026**　[[Paper](https://proceedings.mlr.press/v306/zhang26il.html)] [[Preprint](https://arxiv.org/abs/2605.26894)]

Two scans of one surface rarely sample identical locations. A set-level distance can still allow individual points to slide along a surface. SIMPC predicts a displacement $d_i$ for a noisy point $x_i$, then extends that displacement by the same amount to construct a mirror point.

```math
\tilde x_i=x_i+2d_i,\qquad \mathcal L_{\rm MPC}=\sum_i\lVert\hat x_i-\bar x_i\rVert_2^2.
```

The model excludes the seed point when finding neighbors for the mirror in the original cloud. The loss brings the two denoised endpoints together. This gives a pointwise correspondence alongside set-level geometry constraints. The method is general and is also evaluated on mobile laser scans.

[Back to Year Index](#year-index)

## 2025

<a name="paper-lfrd"></a>

### LFRD² · Fractional reaction–diffusion

[ICCV 2025](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)　·　[Code](https://github.com/wudiqx106/LFRD2)

LFRD² models depth refinement as a reaction–diffusion process. Adjacent pixels can lie on different surfaces at an object boundary. The model uses return amplitude, image features and sampling offsets to predict continuous convolution coefficients, adapting spatial propagation to local structure. The reaction term pulls the estimate toward the initial depth to limit drift.

The time variable indexes successive refinements of a single depth map. A Caputo derivative incorporates past corrections, with a learned fractional order $\alpha$ at each pixel. The L1 discretization assigns the following relative weight to an increment made $k$ steps ago.

```math
w_k=(k+1)^{1-\alpha}-k^{1-\alpha},\qquad k=0,1,\ldots,\quad 0<\alpha<1.
```

**Pixels with the same depth can receive different updates.** Consider two pixels with the same initial depth. The depth at one pixel increases and then decreases by the same amount, while the depth at the other stays fixed. The two corrections at the first pixel have opposite signs, but the more recent one carries greater weight, so they do not cancel. The history term retains this difference even after the two depth estimates coincide.

<a name="paper-giga"></a>

### GIGA-ToF · Temporal graph fusion

**ICCV 2025**　[[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Consistent_Time-of-Flight_Depth_Denoising_via_Graph-Informed_Geometric_Attention_ICCV_2025_paper.pdf)] [[Preprint](https://arxiv.org/abs/2506.23542)] [[Code](https://github.com/davidweidawang/GIGA-ToF)]

Camera motion changes the range to a surface point even when its image correspondence is exact. Averaging aligned depths can therefore mix motion with measurement noise. GIGA-ToF transfers neighborhood relationships by constructing separate graphs for the in-phase and quadrature measurements.

```math
\widehat W_{t-1}=A_t(W_{t-1}+I)A_t^{\mathsf T}.
```

Here $A_t$ maps current pixels to the previous frame and $W_{t-1}$ is the previous adjacency matrix. The identity term connects pixels that share a match. The other term connects pixels whose matches are neighbors. Confidence-weighted graph fusion then guides a graph Laplacian filter on the current measurements.

<a name="paper-depthor"></a>

### DEPTHOR · Sparse range enhancement

**ICCV 2025**　[[Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Xiang_DEPTHOR_Depth_Enhancement_from_a_Practical_Light-Weight_dToF_Sensor_and_ICCV_2025_paper.pdf)] [[Code](https://github.com/ShadowBbBb/Depthor)]

A single range zone covers many color pixels. Broadcasting one reading across a zone that spans foreground and background can blur the boundary. DEPTHOR maps zone measurements to sparse metric points and uses color and a monocular prior to supply spatial structure.

```math
\widehat d(p)=\sum_{i=1}^{N}k_i(p)c_i.
```

The model predicts nonuniform depth bins for each image. The center of bin $i$ is $c_i$ and the pixel-specific weight is $k_i(p)$. Distinct mixtures, followed by multiscale neighborhood propagation, allow pixels in the same sensor zone to lie on different surfaces.

<a name="paper-svdc"></a>

### SVDC · Video depth completion

**CVPR 2025**　[[Paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_SVDC_Consistent_Direct_Time-of-Flight_Video_Depth_Completion_with_Frequency_Selective_CVPR_2025_paper.pdf)] [[Code](https://github.com/Lan1eve/SVDC)]

Adjacent frames can supply missing observations, but small alignment errors mix features across object boundaries. SVDC processes aligned features with two kernel sizes and adapts the fusion weights to local spatial frequency.

```math
F_{\rm fused}=A\odot F_s+(1-A)\odot F_l.
```

The attention map $A$ favors the small-kernel features $F_s$ near sharp transitions and the large-kernel features $F_l$ on smooth surfaces. A separate consistency loss compares predictions of the same frame in overlapping windows, reducing discontinuities when the window changes.

<a name="paper-ucan"></a>

### U-CAN · Unsupervised point denoising

**NeurIPS 2025**　[[Paper](https://papers.neurips.cc/paper_files/paper/2025/hash/8b3dcec3fab2e51203ded2f387867735-Abstract-Conference.html)] [[Project](https://gloriasze.github.io/U-CAN/)]

Two noisy scans of one object have no fixed sampling order. U-CAN learns a sequence of point displacements and uses Earth Mover’s Distance $D$ to match the point sets. The observations $P_a$ and $P_b$ yield denoised clouds $C_a$ and $C_b$.

```math
\begin{aligned}\mathcal L_{\rm N2N}&=D(C_a,P_b)+D(C_b,P_a),\\\mathcal L_{\rm DC}&=D(C_a,C_b).\end{aligned}
```

The first loss supervises each output with the other noisy observation. The second compares the outputs directly, encouraging them to agree on the shared geometry despite the different noise patterns. The paper also applies this general approach to real street scans.

[Back to Year Index](#year-index)

## 2024

<a name="paper-mtdnet"></a>

### MTDNet · Multi-frame multipath correction

**ECCV 2024**　[[Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/03302.pdf)] [[Code](https://github.com/gtdong-ustc/multi-frame-tof-denoising)]

Multipath interference produces systematic range bias, while shot noise causes random fluctuations. MTDNet extracts multiscale features from depth and return amplitude, then compares locations both within a frame and across adjacent frames.

```math
C(x,x')=\frac{1}{d^2} F_t(x)^{\mathsf T} F_{t+1}(x').
```

The expression uses features $F_t$ at one scale and a normalization factor $d$. Using two features from the same frame gives the spatial counterpart. The network combines both correlations to predict residuals and confidence at several scales. A kernel prediction stage then filters the remaining shot noise.

<a name="paper-bimodalps"></a>

### BimodalPS · Phase-shifting multipath separation

**TPAMI 2024**　[[Paper](https://doi.org/10.1109/TPAMI.2022.3206265)]

At a depth discontinuity, a camera pixel can receive light from two projector positions. Decoding a single phase may yield a depth on neither surface. BimodalPS treats the boundary measurement as a mixture of two light paths.

```math
z=a_1e^{\mathrm i\phi_1}+a_2e^{\mathrm i\phi_2},\quad |z|^2=a_1^2+a_2^2+2a_1a_2\cos(\phi_1-\phi_2).
```

A simplified phasor model makes the interference explicit. Each path has modulation amplitude $a_j$ and phase $\phi_j$. Constructive and destructive interference change the squared magnitude as the phase difference varies. Multiple projected patterns reveal these variations and allow separate depth estimates for the two surfaces.

<a name="paper-rdfc-gan"></a>

### RDFC-GAN · Indoor completion with planar constraints

**TPAMI 2024**　[[Paper](https://doi.org/10.1109/TPAMI.2024.3388004)] [[Preprint](https://arxiv.org/abs/2306.03584)] [[Code](https://github.com/midea-ai/RDFC-GAN)]

Missing measurements on walls and floors can leave large holes with little nearby depth support. Color texture alone can also suggest false relief. RDFC-GAN constrains dominant surface normals under a Manhattan-world assumption and complements them with a cyclic mapping between color and depth.

```math
\mathcal L_{\rm RGB}=\lVert G_r(G(d_{\rm raw},r))-r\rVert_1.
```

The expression isolates the color reconstruction term of the cycle loss. The generator $G$ predicts dense depth from raw depth and color $r$. The reverse mapping $G_r$ reconstructs the image. This encourages the predicted depth to retain shared structure, while normals constrain the orientation of large surfaces.

<a name="paper-ppft"></a>

### PPFT · Polarization-guided enhancement

**CVPR 2024**　[[Paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Ikemura_Robust_Depth_Enhancement_via_Polarization_Prompt_Fusion_Tuning_CVPR_2024_paper.pdf)] [[Code](https://github.com/lastbasket/Polarization-Prompt-Fusion-Tuning)] [[Data](https://github.com/Junggy/HAMMER-dataset)]

Reflective and transparent surfaces often disrupt active depth measurements. Polarization carries information about surface normals, but the relationship depends on viewing direction. PPFT concatenates four polarization intensities $I$, angle and degree of linear polarization, and viewing direction $V$ to guide a pretrained completion network.

```math
P=\mathrm{concat}(I,\phi,\rho,V).
```

A spatial branch injects polarization cues into the depth features. A channel branch updates the prompt using backbone features. The HAMMER experiments use one depth input at a time, from D435 active stereo, L515 direct ToF or Helios indirect ToF.

<a name="paper-p2p-bridge"></a>

### P2P-Bridge · Mobile scan denoising

**ECCV 2024**　[[Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00203.pdf)] [[Code](https://github.com/matvogel/P2P-Bridge)]

Even in registered clouds, the same array index may refer to different surfaces. Interpolating by index can therefore send points through unrelated geometry. During training, P2P-Bridge matches equal-sized noisy and reference patches by minimizing total Euclidean distance.

```math
\pi^*=\underset{\pi\in S_N}{\arg\min}\sum_{i=1}^N\lVert x_T^i-x_0^{\pi(i)}\rVert_2.
```

Here $S_N$ is the set of permutations. The assignment reorders the reference points before intermediate bridge states are sampled. At inference, the reverse process starts from the measured cloud and needs no reference points. Image features can provide additional conditioning.

[Back to Year Index](#year-index)

## 2023

<a name="paper-udtof"></a>

### UD-ToFnet · Complex-domain restoration and depth refinement

[TPAMI 2023](https://doi.org/10.1109/TPAMI.2022.3209905)　·　[Data](https://github.com/wudiqx106/UD-ToF-Dataset)

A display panel attenuates and blurs the return signal, making phase estimation more difficult. In an indirect time-of-flight camera with modulation frequency $f$, the line-of-sight distance $d$ depends on the wrapped phase $\phi$ and the integer cycle count $k$. Here $c$ denotes the speed of light.

```math
d=\frac{c}{4\pi f}\,(\phi+2\pi k).
```

**The higher frequency provides finer range estimates, while the lower frequency helps resolve cycle ambiguity.** For a given phase perturbation, increasing the frequency reduces the range error but also shortens the unambiguous range $c/(2f)$. UD-ToFnet denoises and deblurs the 100 MHz measurements with a complex-valued network. The 20 MHz measurements guide phase unwrapping by resolving the cycle count at 100 MHz.

After phase unwrapping, a multiscale depth enhancement block splits the feature channels into four branches. Three use 3×3, 5×5 and 7×7 convolutions, while the fourth passes its features through unchanged. Fusing the branches lets the network refine geometric detail using both local contours and the shape of the surrounding surfaces.

<a name="paper-dvsr"></a>

### DVSR / HVSR · Video depth super-resolution

**CVPR 2023**　[[Paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.pdf)] [[Code](https://github.com/facebookresearch/DVSR)] [[Project](https://zhsun0357.github.io/consistent_dtof_video/)]

A sensor zone can receive returns from two surfaces. One range value can discard the weaker peak, whereas an arrival-time histogram retains both peaks without telling which pixels produced them. DVSR propagates low-resolution depth features through color video. HVSR additionally exploits compressed histograms.

```math
\mathcal D(h,\widehat h)=\lVert C_h-C_{\widehat h}\rVert_1.
```

HVSR projects a predicted depth patch back into a histogram and compares its cumulative distribution with that of the input histogram $h$. Here $C$ denotes a cumulative distribution. The discrepancy informs confidence estimation, while color boundaries and nearby frames help assign the ranges to individual pixels.

<a name="paper-cai"></a>

### Cai et al. · Transparent object depth repair

**ICCV 2023**　[[Paper](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Consistent_Depth_Prediction_for_Transparent_Object_Reconstruction_from_RGB-D_Camera_ICCV_2023_paper.pdf)]

A range measured through glass may belong to the object behind it. Treating that return as a glass surface creates inconsistent layers in a multi-frame reconstruction. A mask excludes the transparent region, and the remaining depths are backprojected using the intrinsic matrix $K$.

```math
P(u,v)=d(u,v)\,K^{-1}[u,v,1]^{\mathsf T}.
```

Features from neighboring color views are reprojected at candidate depths to form a plane-sweep cost volume. The background cloud supplies metric scale, while multi-view matches locate the surface. An auxiliary normal branch constrains orientation during training. Active stereo refers to the D435i used for the real input sequences.

<a name="paper-project-to-adapt"></a>

### Project to Adapt · Projection artifacts and completion

**IJCV 2023**　[[Paper](https://link.springer.com/article/10.1007/s11263-022-01726-1)]

A LiDAR may see a background point hidden from the color camera. Projection then places a distant return inside a foreground silhouette. The authors simulate this viewpoint difference and sparse sampling in CARLA so that training inputs contain similar artifacts.

```math
d_m=\min_{q\in W_p}d(q),\qquad d_m\le d(p)\le d_m+\theta.
```

For supervision on real data, the filter takes the nearest valid depth $d_m$ in a local window $W_p$ and allows a thickness $\theta$. Retaining points in this interval reduces the influence of projected background returns. The rule depends on having a reliable foreground sample in the window.

[Back to Year Index](#year-index)

## 2022

<a name="paper-radu"></a>

### RADU · Ray-aligned denoising

**CVPR 2022**　[[Paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Schelling_RADU_Ray-Aligned_Depth_Update_Convolutions_for_ToF_Data_Denoising_CVPR_2022_paper.pdf)] [[Code](https://github.com/schellmi42/RADU)]

Adjacent pixels may lie on surfaces far apart in 3D. RADU backprojects the initial range estimates and applies point convolutions to predict features and range corrections. The 3D neighborhoods evolve as the coordinates change.

```math
p_j^{\mathrm{out}}=p_j^{\mathrm{in}}+\alpha\tanh(s_j)\,r_j.
```

The network predicts a scalar $s_j$ for point $j$. The ray $r_j$ fixes the direction of motion and $\alpha$ bounds the step. Each update can change the point’s proximity to neighboring surfaces while retaining its original image projection.

<a name="paper-rdf-gan"></a>

### RDF-GAN · Indoor depth completion

**CVPR 2022**　[[Paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Wang_RGB-Depth_Fusion_GAN_for_Indoor_Depth_Completion_CVPR_2022_paper.pdf)] [[Code](https://github.com/midea-ai/RDFC-GAN)]

Uniform random sampling often leaves usable measurements near each gap. Indoor sensors can instead lose entire patches on reflective or weakly returning surfaces. RDF-GAN simulates structured missing regions and combines a local depth branch with a color-conditioned generative branch.

```math
\widehat d=\frac{e^{c_l}d_l+e^{c_f}d_f}{e^{c_l}+e^{c_f}}.
```

The two branches predict depths $d_l$ and $d_f$ together with confidence scores $c_l$ and $c_f$. Normalization gives weights that sum to one. The contribution of measured neighbors and color structure can then vary between a well-supported surface and the interior of a large hole.

[Back to Year Index](#year-index)

## Datasets

The table lists the main datasets used in each paper. SUD-ToF contains simulated under-display measurements and RUD-ToF contains real captures. For the three under-display papers, FLAT covers conventional ToF denoising, while NYUv2 and DIML cover depth super-resolution where listed.

| Paper | Task | Datasets and acquisition |
| --- | --- | --- |
| [LFRD²†](#paper-lfrd-cf) | Under-display restoration | SUD-ToF, RUD-ToF, FLAT, NYUv2, DIML |
| [DEPTHOR++](#paper-depthor-plus) | Anomalous range detection | Hypersim (simulated), ZJU-L5, in-house dToF, resampled Mirror3D-NYU and HAMMER |
| [PriorDA](#paper-priorda) | Measured depth upsampling | Measured low-resolution inputs from ARKitScenes and RGB-D-D. Additional tests on NYUv2, ScanNet, ETH3D, DIODE and KITTI |
| [SIMPC](#paper-simpc) | Mirror-point denoising | PUNet and PCNet (synthetic noise), Paris-Rue-Madame and Kinect (real scans) |
| [LFRD²](#paper-lfrd) | Under-display restoration | SUD-ToF, RUD-ToF, FLAT, NYUv2 |
| [GIGA-ToF](#paper-giga) | Temporal graph fusion | DVToF (synthetic), real Kinect v2 sequences |
| [DEPTHOR](#paper-depthor) | Sparse range enhancement | Hypersim (simulated), ZJU-L5, in-house dToF |
| [SVDC](#paper-svdc) | Video depth completion | TartanAir, Dynamic Replica, MIPI and DyDToF (simulated sparse ranges) |
| [U-CAN](#paper-ucan) | Unsupervised point denoising | PUNet (synthetic noise), Paris-Rue-Madame (real scans) |
| [MTDNet](#paper-mtdnet) | Multi-frame multipath correction | ToF-FlyingThings3D, Cornell Box, HAMMER |
| [BimodalPS](#paper-bimodalps) | Phase-shifting multipath separation | Two-path simulations and captured phase-shifting scans |
| [RDFC-GAN](#paper-rdfc-gan) | Indoor completion with planar constraints | NYU-Depth V2 (Kinect v1), SUN RGB-D (mixed sensors) |
| [PPFT](#paper-ppft) | Polarization-guided enhancement | HAMMER (D435, L515 and Helios separately), NYU-Depth V2 for backbone pretraining |
| [P2P-Bridge](#paper-p2p-bridge) | Mobile scan denoising | ScanNet++ and ARKitScenes (real scans), PU-Net and PC-Net (synthetic noise) |
| [UD-ToFnet](#paper-udtof) | Under-display restoration | SUD-ToF, RUD-ToF, FLAT |
| [DVSR / HVSR](#paper-dvsr) | Video depth super-resolution | TartanAir, Replica and DyDToF (simulated measurements) |
| [Cai et al.](#paper-cai) | Transparent object depth repair | Synthetic transparent-object sequences in Blender and real RealSense D435i sequences |
| [Project to Adapt](#paper-project-to-adapt) | Projection artifacts and completion | CARLA (simulated), KITTI Depth Completion (real scans) |
| [RADU](#paper-radu) | Ray-aligned denoising | Agresti S1–S5, FLAT, Cornell-Box |
| [RDF-GAN](#paper-rdf-gan) | Indoor depth completion | NYU-Depth V2 (Kinect v1), SUN RGB-D (mixed sensors) |

[Back to Year Index](#year-index)
