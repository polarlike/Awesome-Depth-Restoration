# 论文研读

**简体中文**　·　[English](NOTES.en.md)　　|　　[传感器索引](README.md)　·　[数据集](#数据集)　·　[参考文献](references.bib)

## 年度索引

[2026 · LFRD²†](#2026)　　[2025 · LFRD²](#2025)　　[2023 · UD-ToFnet](#2023)

## 2026

**LFRD²† · 指数记忆与单步递推**　[IJCV](https://doi.org/10.1007/s11263-026-03074-w)

期刊版引入 Caputo–Fabrizio 导数。每个像素的阶数 $\alpha$ 在迭代中保持不变，因此该像素的历史增量每轮都按同一比例衰减。设 $u_t$ 为第 $t$ 轮深度。取单位步长时，只需将上一轮的记忆 $m_{t-1}$ 乘以衰减系数 $r$，再加上本轮的加权深度增量。

```math
m_t=r\,m_{t-1}+\frac{1-r}{\alpha}(u_t-u_{t-1}),\qquad r=e^{-\alpha/(1-\alpha)},\quad m_0=0.
```

## 2025

**LFRD² · 分数阶反应扩散**　[ICCV](https://openaccess.thecvf.com/content/ICCV2025/papers/Qiao_Learnable_Fractional_Reaction-Diffusion_Dynamics_for_Under-Display_ToF_Imaging_and_Beyond_ICCV_2025_paper.pdf)　·　[代码](https://github.com/wudiqx106/LFRD2)

扩散项控制深度信息在邻域内的传播，反应项限制当前估计与初始深度的偏差。这里的时间对应单张深度图的迭代步。网络逐像素预测阶数 $\alpha$，决定过去的修正对当前更新的影响。对 Caputo 导数作 L1 离散后，滞后 $k$ 步的深度增量所占的相对权重为

```math
w_k=(k+1)^{1-\alpha}-k^{1-\alpha},\qquad k=0,1,\ldots,\quad 0<\alpha<1.
```

## 2023

**UD-ToFnet · 复数域恢复与深度细化**　[TPAMI](https://doi.org/10.1109/TPAMI.2022.3209905)　·　[数据](https://github.com/wudiqx106/UD-ToF-Dataset)

沿视线的距离 $d$ 由包裹相位 $\phi$ 与整周期数 $k$ 共同决定。UD-ToFnet 先在复数域对 100 MHz 测量去噪、去模糊，再用 20 MHz 测量辅助确定周期数，最后通过多尺度网络细化深度图。下式中 $c$ 为光速，$f$ 为调制频率。

```math
d=\frac{c}{4\pi f}\,(\phi+2\pi k).
```

## 数据集

| 数据集 | 任务 | 方法 |
| --- | --- | --- |
| SUD-ToF（合成）、RUD-ToF（实采） | 屏下深度恢复 | LFRD²†、LFRD²、UD-ToFnet |
| FLAT | 常规 ToF 深度图去噪 | LFRD²†、LFRD²、UD-ToFnet |
| NYUv2 | 深度超分辨率 | LFRD²†、LFRD² |
| DIML | 深度超分辨率 | LFRD²† |

[返回年度索引](#年度索引)
