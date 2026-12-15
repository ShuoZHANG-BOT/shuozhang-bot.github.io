---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a Ph.D. student in the Department of Mathematics and Statistics at Texas Tech University, advised by Dr. Senwei Liang. Before that, I received my B.S. in Applied Statistics from Henan University of Technology.

My research is in **scientific machine learning** and **AI for science**. I study how cheap physical knowledge can stand in for expensive simulation data when training neural operators, and how to discover physical laws as compact, interpretable formulas. Before my Ph.D., I worked on robust vision-language-action models, spiking neural networks, and computer vision during research internships at Westlake University and HKUST(GZ).

**Research interests**
- **Data-efficient scientific machine learning:** neural operators, physics-informed learning, and fast surrogate PDE solvers.
- **Interpretable discovery:** learning physical laws as explicit mathematical formulas.
- **Robust learning:** models that stay reliable under noise and distribution shift.

# 🔥 News
- *2026.12*: &nbsp;📄 New preprint on how much physics pretraining a label is worth in neural operators is on [arXiv](https://arxiv.org/abs/2612.19569).
- *2026.11*: &nbsp;📄 Our preprint on using cheap physics for data-efficient neural operators is on [arXiv](https://arxiv.org/abs/2611.10217).
- *2026.08*: &nbsp;🎉 Started my Ph.D. in Mathematics at Texas Tech University.
- *2025.11*: &nbsp;🤖 RobustVLA, on robustness-aware RL post-training for vision-language-action models, is on [arXiv](https://arxiv.org/abs/2511.01331).

# 📌 Representative Work

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/papers/exchange_law.jpg' alt="Spectral division of labor between physics pretraining and label fine-tuning" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[Cheap Physics and Costly Labels in Neural Operators: How Much Physics Pretraining Is a Label Worth?](https://arxiv.org/abs/2612.19569)**

**Shuo Zhang**, Senwei Liang

[**Paper**](https://arxiv.org/abs/2612.19569) \| [**Code**](https://github.com/ShuoZHANG-BOT/physlabel-exchange)

- A spectral analysis of physics pretraining followed by label fine-tuning: labels erase pretrained error, including the discretization floor, on the frequencies they cover.
- An **exchange law**: adding labels can decrease, leave unchanged, or even increase the pretraining needed, depending on factors such as PDE order and input smoothness.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/papers/rethinking_pi_init.jpg' alt="Overview of Physics-Informed Initialization (PI-Init)" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[Rethinking How to Leverage Cheap Physics for Data-Efficient Neural Operators](https://arxiv.org/abs/2611.10217)**

**Shuo Zhang**, Senwei Liang

[**Paper**](https://arxiv.org/abs/2611.10217) \| [**Code**](https://github.com/ShuoZHANG-BOT/CheapPhysics-NO)

- **PI-Init:** pretrain a neural operator with physics-informed losses on unlabeled inputs, then fine-tune it on a few labeled solutions.
- Up to 62.7% lower error at the same label budget, and comparable or better accuracy with 90% fewer labels than supervised-only training.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/papers/robustvla.jpg' alt="Overview of RobustVLA" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**[RobustVLA: Robustness-Aware Reinforcement Post-Training for Vision-Language-Action Models](https://arxiv.org/abs/2511.01331)**

H. Zhang, **Shuo Zhang**, J. Jin, Q. Zeng, R. Li, D. Wang

[**Paper**](https://arxiv.org/abs/2511.01331)

- Lightweight online RL post-training that makes vision-language-action (VLA) models robust to observation noise and action perturbations.
- Theory-guided Jacobian and smoothness regularizers improve robustness in simulation and on real robots.
</div>
</div>

# 📝 Publications

### 🗓️ 2026
* **Cheap Physics and Costly Labels in Neural Operators: How Much Physics Pretraining Is a Label Worth?**<br>
  **S. Zhang**, S. Liang.<br>
  *arXiv preprint arXiv:2612.19569*, 2026.<br>
  [ [arXiv](https://arxiv.org/abs/2612.19569) ] [ [Code](https://github.com/ShuoZHANG-BOT/physlabel-exchange) ]

* **Rethinking How to Leverage Cheap Physics for Data-Efficient Neural Operators**<br>
  **S. Zhang**, S. Liang.<br>
  *arXiv preprint arXiv:2611.10217*, 2026.<br>
  [ [arXiv](https://arxiv.org/abs/2611.10217) ] [ [Code](https://github.com/ShuoZHANG-BOT/CheapPhysics-NO) ]

* **REST-SNN: Regularized and Efficient Spatio-Temporal Attention for Robust Spiking Neural Networks**<br>
  Y. Zhang\*, **S. Zhang\***, Y. Wang, R. Fan, U. Nauman, C. Zhu. (\* Equal contribution)<br>
  *Neurocomputing*, Vol. 705, 134938, 2026.<br>
  [ [Paper](https://doi.org/10.1016/j.neucom.2026.134938) ]

* **RST-SNN: Robust Spatial Temporal Attention for Spiking Neural Networks**<br>
  **S. Zhang**, B. Zhang, Z. Fu, K. Pang.<br>
  *IEEE International Conference on Image Processing (ICIP)*, 2026.<br>
  [ [Paper](https://doi.org/10.1109/ICIP61757.2026.11630530) ]

* **Embedding Propagation Physics in Neural Operators for Multi-Source Sound Localization Across Microphone Arrays**<br>
  M. Wang, B. Zhang, Z. Fu, **S. Zhang†**. († Corresponding author)<br>
  *arXiv preprint arXiv:2612.20261*, 2026.<br>
  [ [arXiv](https://arxiv.org/abs/2612.20261) ] [ [Code](https://github.com/ShuoZHANG-BOT/GKNO) ]

* **CRL-VLA: Continual Vision-Language-Action Learning**<br>
  Q. Zeng, **S. Zhang**, H. Zhang, R. Wang, H. Zhao, L. Zhao, R. Li, D. Wang, et al.<br>
  *arXiv preprint arXiv:2602.03445*, 2026.<br>
  [ [arXiv](https://arxiv.org/abs/2602.03445) ]

* **IGBT micro-void instance segmentation method based on global-local attention and cascaded fusion network**<br>
  B. Zhang, Y. Li, S. Liu, C. Wei, B. Liu, **S. Zhang**, M. Zhang, C. Fan.<br>
  *Applied Soft Computing*, Vol. 204, 116757, 2026.<br>
  [ [Paper](https://doi.org/10.1016/j.asoc.2026.116757) ]

* **How compound climate shocks reshape urban resilience and scenario-adaptive pathways: New insights from the Yangtze River Economic Belt**<br>
  Z. Fu, F. Gao, Y. Li, **S. Zhang**, T. Wang.<br>
  *Environmental Impact Assessment Review*, Vol. 121, 108563, 2026.<br>
  [ [Paper](https://doi.org/10.1016/j.eiar.2026.108563) ]

* **Triple-goal governance of urban agglomerations under SDG 11: A causal inference and deep reinforcement learning framework**<br>
  Z. Fu, B. Qiu, **S. Zhang**, Y. K. Ma, T. Wang.<br>
  *Journal of Cleaner Production*, Vol. 564, 148510, 2026.<br>
  [ [Paper](https://doi.org/10.1016/j.jclepro.2026.148510) ]

### 🗓️ 2025
* **RobustVLA: Robustness-aware reinforcement post-training for vision-language-action models**<br>
  H. Zhang, **S. Zhang**, J. Jin, Q. Zeng, R. Li, D. Wang.<br>
  *arXiv preprint arXiv:2511.01331*, 2025.<br>
  [ [arXiv](https://arxiv.org/abs/2511.01331) ]

* **HGAN: Monocular 3D object depth completion method via hierarchical geometric-aware network**<br>
  C. Li, X. Xie, **S. Zhang**, J. Chen.<br>
  *Measurement Science and Technology*, Vol. 36, No. 6, 065108, 2025.<br>
  [ [Paper](https://doi.org/10.1088/1361-6501/addc04) ]

# 🎖 Honors and Awards
- **Graduate Recruitment Fellowship**, Texas Tech University.

# 📖 Education
- *2026.08 – Present*, Ph.D. in Mathematics, Texas Tech University, USA. Advisor: Dr. Senwei Liang.
- *2022.09 – 2026.06*, B.S. in Applied Statistics, Henan University of Technology, China.

# 💬 Invited Talks
- *2025*, Invited oral presentation, 8th International Symposium on Big Data and Applied Statistics (ISBDAS).

# 💻 Internships
- *2025.06 – 2026.03*, Research Intern, Machine Intelligence Lab, Westlake University, China.
- *2025.01 – 2025.06*, Research Intern, Humanoid Computing Lab, HKUST (Guangzhou), China.
