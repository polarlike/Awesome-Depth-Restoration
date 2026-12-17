# Reading notes

[简体中文](NOTES.md)　·　**English**　｜　[Sensor index](README.en.md)　·　[Comparative reading](#reading-guide)　·　[BibTeX](references.bib)

## Year index

| Year | Paper | My question |
| --- | --- | --- |
| [2026](#2026) | IJCV · LFRD²† | What gets forgotten when one state carries the entire history? |
| [2025](#2025) | ICCV · LFRD² | What does fractional memory add to anisotropic diffusion? |
| [2023](#2023) | TPAMI · UD-ToFnet | What information do I lose if I compute depth first? |

## 2026

### LFRD²† · How much of the past should survive?

[IJCV paper](https://doi.org/10.1007/s11263-026-03074-w)　·　Section 4.3, Eqs. (19)–(20)　·　Tables 1–3, Fig. 8

Suppose the first few iterations have already moved a misplaced contour back to its true position. Does the next step need to revisit every correction? Reading the journal extension helped me separate two questions. **How much history must I store? How far back can a correction still matter?**

#### Why a single memory map is enough

The conference version uses a Caputo derivative to weight past depth increments with a power law. The journal paper adds a Caputo–Fabrizio variant with exponential decay. Each pixel has its own fractional order, and the same order map is used across iterations for a given input. Writing the memory in Eq. (19) as mₜ makes the two contributions visible.

```math
m_t=c_1(u_t-u_{t-1})+c_2m_{t-1},\qquad c_2=\exp\left(-\frac{\alpha}{1-\alpha}\right).
```

For a unit time step, an order of 0.2 retains about **78%** of the previous memory. At 0.8 it retains just **1.8%**. These percentages apply to the old state. The new correction has its own coefficient. In Fig. 8 I see lower orders near some contours. I can see why the model might keep corrections there for longer, but the map alone cannot tell me whether it is preserving a good correction or an early mistake.

Table 1 also changes how I read the efficiency claim. Across T iterations, the cost of accumulating history falls from O(T²) to O(T). That comparison covers the history term alone. Changing the kernel also changes the influence of old corrections, so I would evaluate speed and accuracy separately.

#### What the average hides

I compared the RUD-ToF mean absolute errors in Tables 2 and 3. All values are in millimeters. The last column subtracts the original result from the recursive one.

| Region | LFRD² | LFRD²† | Change |
| --- | ---: | ---: | ---: |
| Full image | 16.73 | 16.67 | −0.06 |
| Depth boundaries | 25.84 | 25.25 | **−0.59** |
| Fine structures | 22.70 | 22.69 | −0.01 |
| Flat regions | 7.63 | 7.27 | −0.36 |
| Largest input errors | 25.72 | 26.04 | **+0.32** |

I nearly dismissed the 0.06 mm change. What caught my eye was that the errors at boundaries and in the most corrupted regions moved in opposite directions. The boundary mask comes from gradients of reference depth. The high-error mask selects the 20% of valid pixels with the largest input errors. They can overlap.

**I would like to see the intersection.** Preserving an edge that was already in the right place and moving a badly displaced one back are different accomplishments. The two regional averages leave that question open.

## 2025

### LFRD² · Which neighbors matter, and how far back should I look?

[ICCV paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)　·　[Code](https://github.com/wudiqx106/LFRD2)　·　[Preprint](https://arxiv.org/abs/2511.01704)　·　Section 3.2, Tables 5–6

I wanted to understand exactly what fractional calculus changes in Perona–Malik (PM) diffusion. I kept looking at the coefficient that controls smoothing across an edge. Substituting Eq. (4) into Eq. (5) finally drew my attention to the time derivative on the left.

- **Across space**, PM diffusion controls how much neighboring pixels exchange. Here the network learns the diffusion coefficient. A reaction term draws the estimate toward its initial value, which makes me wonder what happens if that initial depth is biased.
- **Across iterations**, the Caputo derivative weights the changes made at one location in previous steps. A single frame has a history because the model refines it repeatedly.

#### Why a round trip does not cancel out

I tried a small calculation. Pixel A moves from 1,000 to 990 and back to 1,000 mm. Pixel B stays at 1,000 mm. If their present neighborhoods, initial values and other coefficients match, can their next estimates still differ?

At α = 0.5, the weights from Eq. (4) for the two previous increments in Eq. (6) are about 0.414 and 0.318, newest first. A lost 10 mm and then gained 10 mm. The later correction carries more weight.

```math
H_A \approx 0.414\times 10 + 0.318\times(-10)=0.96~\mathrm{mm},\qquad H_B=0.
```

Equation (6) **subtracts** this term. A would therefore end up about 0.96 mm below B at the next step. This example shows me what memory changes. Without a reference depth I still cannot say which estimate is more accurate.

#### How much of the 0.56 mm improvement is tied to fractional memory?

I went back to Table 5. These are the RUD-ToF results in millimeters.

| Configuration | MAE | RMSE |
| --- | ---: | ---: |
| Initial network | 17.29 | 31.11 |
| Integer-order refinement | 17.00 | 30.99 |
| Full model | 16.73 | 30.94 |

The first and last rows give **0.56 mm** for the whole refinement stage. For the fractional term, I find the **0.27 mm** gap between the last two rows more informative. The parameter count and computation also change, which limits how precisely I can attribute the difference.

Table 6 surprised me. With amplitude and depth features already available, supplying the current depth map directly to the continuous convolution branch raised MAE from 16.73 to 16.91 mm. Does that extra input make the branch more likely to reuse an existing estimate? This ablation concerns one branch. The model as a whole still uses depth.

## 2023

### UD-ToFnet · Why I check phase unwrapping first

[TPAMI paper](https://doi.org/10.1109/TPAMI.2022.3209905)　·　[Data and loading scripts](https://github.com/wudiqx106/UD-ToF-Dataset)　·　[Journal issue](https://pubmed.ncbi.nlm.nih.gov/36155477/)　·　Fig. 5, Tables 4–5

I first thought of under-display restoration as mapping one depth image to another. Then I pictured two pixels with identical depths. One has a strong return, the other barely rises above the noise. Would I trust them equally? Keeping only depth would discard that evidence about signal strength.

#### A small phase error or a whole cycle?

In Fig. 5, the two frequencies do different jobs. A complex-valued network restores the 100 MHz measurements. The 20 MHz measurements help determine how many phase cycles have elapsed. After unwrapping, a multi-scale network refines the initial depth.

In an ideal single-frequency model, one phase cycle corresponds to a one-way distance of c / (2f), where c is the speed of light and f is the modulation frequency. At 100 MHz that is about **1.5 meters**. Two points separated by that distance along a viewing ray can have the same wrapped phase. A small phase perturbation and an incorrect cycle count both contribute to depth error, but they call for different corrections.

I now check what information the unwrapping step uses. A method that selects the cycle using reference depth has access to extra information compared with one that uses a low-frequency measurement. I would report the two settings separately even if both use millimeters.

#### Which training procedure produced 17.29 mm?

When I saw 17.29 mm, I wanted to know what data the model had seen. Table 5 compares training strategies on the same RUD-ToF test set. Errors are in millimeters.

| Training procedure | MAE | RMSE |
| --- | ---: | ---: |
| Real data only, separate subnet training | 19.21 | 34.32 |
| Synthetic initialization, separate subnet training | 18.71 | 32.12 |
| Synthetic initialization, end-to-end training | 17.99 | 32.75 |
| Synthetic initialization, complex subnet first, then joint training | 17.29 | 31.11 |

I start with the first two rows. Holding separate subnet training fixed, synthetic pretraining reduces MAE by **0.50 mm**. The 1.92 mm gap between the first and last rows also includes a change in training procedure. For a model that has seen no real training samples, I would look at the direct transfer experiment in Table 4.

## Reading guide

### One boundary, three possible errors

To read these papers together, I would follow a horizontal line crossing the edge of a desk, from the input through the initial estimate and each refinement step.

| What I see | What I would check first |
| --- | --- |
| A point on the desk jumps by about one phase cycle | Raw phase, amplitude and the selected cycle count |
| The surface gets smoother but the edge moves into the background | Edge position, transition width and step height relative to the reference profile |
| The first few steps correct the edge and later steps move it away again | Signed depth increments and the directions of the reaction and memory terms |

I would hold initial depth, iteration count and evaluation masks fixed while comparing integer-order refinement, power-law memory and exponential memory. **Even if the final errors agree, I want to know when each method first found the edge and whether a later step undid a good correction.**

<details>
<summary>Titles and authors</summary>

**IJCV 2026** · [Efficient Time-Fractional Diffusion Network for Under-Display ToF Imaging and Beyond](https://doi.org/10.1007/s11263-026-03074-w)

Xin Qiao, Xing Wei, Matteo Poggi, Da-Yan Liu, He Kong, Chenyang Ge, Stefano Mattoccia, Nanning Zheng

**ICCV 2025** · [Learnable Fractional Reaction-Diffusion Dynamics for Under-Display ToF Imaging and Beyond](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)

Xin Qiao, Matteo Poggi, Xing Wei, Pengchao Deng, Yanhui Zhou, Stefano Mattoccia

**TPAMI 2023** · [Depth Restoration in Under-Display Time-of-Flight Imaging](https://doi.org/10.1109/TPAMI.2022.3209905)

Xin Qiao, Chenyang Ge, Pengchao Deng, Hao Wei, Matteo Poggi, Stefano Mattoccia

</details>

[Sensor index](README.en.md)　·　[Year index](#year-index)　·　[BibTeX](references.bib)
