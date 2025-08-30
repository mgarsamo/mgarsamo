## Hi there <span style="animation: wave 2s infinite;">👋</span>, I am Melaku!
<h1 align="center">🔬 Melaku Garsamo</h1>
<p align="center">
  <em> Protein Engineer • Machine Learning Scientist • Computational Biologist </em><br>
  <strong>Creator of <a href="https://github.com/mgarsamo/EmbedDiff_ESM">EmbedDiff-ESM</a> 🧬 and <a href="https://github.com/mgarsamo/EmbedDiff-Dayhoff">EmbedDiff-Dayhoff</a> 🔄</strong><br>
  <a href="https://mgarsamo.github.io/EmbedDiff_ESM/embeddiff_summary_report.html"><img src="https://img.shields.io/badge/📊%20View%20EmbedDiff-ESM%20Report-orange"></a>
  <a href="https://mgarsamo.github.io/EmbedDiff-Dayhoff/embeddiff_dayhoff_summary_report.html"><img src="https://img.shields.io/badge/📊%20View%20Dayhoff%20Report-blue"></a>
</p>

---

### 👋 About Me

🔬 I’m a hybrid protein engineer and ML scientist with deep experience in both wet-lab experimentation and machine learning for protein design.  
I bridge **experimental biochemistry** with **generative AI**, building next-gen tools to accelerate biologics discovery.

- 🧠 Currently developing: **EmbedDiff-ESM** (ESM-2 backbone) and **EmbedDiff-Dayhoff** (Dayhoff ablation) — exploring how protein LMs affect generative design
- 🧬 Passionate about generative AI in biotech & synthetic biology
- 🧪 Experienced in sequence modeling, folding, and structure–function pipelines

---

### 🔧 Skills & Tools

- **Languages**: Python, PyTorch, R, SQL, Bash  
- **Tools**: Git, Docker, VS Code, Conda, Jupyter, SnapGene, PyMOL, Prism, ELN, Tableau  
- **ML/BioAI**: ESM-2, Dayhoff Atlas, AlphaFold, Transformers, Diffusion Models, t-SNE, BLAST  

### 🧪 Wet Lab Expertise

- Enzyme characterization: Km, Vmax, kcat  
- Thermal stability: Prometheus Panta, residual activity assays  
- Protein visualization: SDS-PAGE, Western blot  
- Molecular biology: PCR, qPCR, SDM, Golden Gate, high-throughput cloning  
- PPIs: FRET assays  
- Automation: Tecan, Echo, LabChip, ZAG  
- Purification: SEC-MALS, IEX, affinity (FPLC/ÄKTA)  
- Biophysics: DLS, BLI (Octet® RH96), FT-IR, TGA  
- Quantification: MS, analytical SEC (HPLC)  
- Microscopy: confocal, SEM, EDS  
- Crystallization & genotype screening, Agrobacterium methods  

---

### 🚀 Featured Projects

#### [📦 EmbedDiff-ESM](https://github.com/mgarsamo/EmbedDiff_ESM) + [🔄 EmbedDiff-Dayhoff](https://github.com/mgarsamo/EmbedDiff-Dayhoff)

Complementary pipelines for **de novo protein design with diffusion models**, probing how ESM-2 vs Microsoft Dayhoff-3B shape generative outcomes.

👉 [EmbedDiff-ESM report](https://mgarsamo.github.io/EmbedDiff_ESM/embeddiff_summary_report.html)  
👉 [EmbedDiff-Dayhoff report](https://mgarsamo.github.io/EmbedDiff-Dayhoff/embeddiff_dayhoff_summary_report.html)  


---

## 🧩 Domain Overlay — Real vs Generated (t-SNE)

<table>
<tr>
<td align="center"><b>ESM-2</b></td>
<td align="center"><b>Dayhoff</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5f_tsne_domain_overlay_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5f_tsne_domain_overlay_dayhoff.png" width="100%"></td>
</tr>
</table>


---
## ✅ Logistic Regression Backbone Check (Classification Sanity)

<table>
<tr>
<td align="center"><b>ESM-2</b></td>
<td align="center"><b>Dayhoff</b></td>
</tr>
<tr>
<td>
  <img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/logreg_confusion_matrix_esm2.png" width="100%">
  <br>
  <img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/logreg_per_class_recall_esm2.png" width="100%">
</td>
<td>
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/logreg_confusion_matrix_dayhoff.png" width="100%">
  <br>
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/logreg_per_class_recall_dayhoff.png" width="100%">
</td>
</tr>
</table>

---

## 🔬 Decoder Training — Cross-Entropy Loss

<table>
<tr>
<td align="center"><b>ESM-2</b></td>
<td align="center"><b>Dayhoff</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5a_decoder_loss_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5a_decoder_loss_dayhoff.png" width="100%"></td>
</tr>
</table>

---

## 🧪 Similarity Structure — Cosine & MDS

**Real–Real**

<table>
<tr>
<td align="center"><b>ESM-2 (cosine)</b></td>
<td align="center"><b>ESM-2 (MDS)</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5a_real_real_cosine_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5a_real_real_mds_esm2.png" width="100%"></td>
</tr>
</table>

<table>
<tr>
<td align="center"><b>Dayhoff (cosine)</b></td>
<td align="center"><b>Dayhoff (MDS)</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5a_real_real_cosine_dayhoff.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5a_real_real_mds_dayhoff.png" width="100%"></td>
</tr>
</table>

**Gen–Gen**

<table>
<tr>
<td align="center"><b>ESM-2 (cosine)</b></td>
<td align="center"><b>ESM-2 (MDS)</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5b_gen_gen_cosine_esm2.png" width="100%"></td>
</tr>
</table>

<table>
<tr>
<td align="center"><b>Dayhoff (cosine)</b></td>
<td align="center"><b>Dayhoff (MDS)</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5b_gen_gen_cosine_dayhoff.png" width="100%"></td>
</tr>
</table>

**Real–Gen (cross-set)**

<table>
<tr>
<td align="center"><b>ESM-2</b></td>
<td align="center"><b>Dayhoff</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5c_real_gen_cosine_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5c_real_gen_cosine_dayhoff.png" width="100%"></td>
</tr>
</table>

---

## 🧮 Entropy vs Sequence Identity

<table>
<tr>
<td align="center"><b>ESM-2</b></td>
<td align="center"><b>Dayhoff</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5c_entropy_scatter_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5c_entropy_scatter_dayhoff.png" width="100%"></td>
</tr>
</table>

---

## 📊 Identity & Similarity Distributions

<table>
<tr>
<td align="center"><b>ESM-2 — Identity</b></td>
<td align="center"><b>Dayhoff — Identity</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5b_identity_histogram_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5b_identity_histogram_dayhoff.png" width="100%"></td>
</tr>
</table>

<table>
<tr>
<td align="center"><b>ESM-2 — All cosine histograms</b></td>
<td align="center"><b>Dayhoff — All cosine histograms</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig5d_all_histograms_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig5d_all_histograms_dayhoff.png" width="100%"></td>
</tr>
</table>

---

## 🧭 Domain-Colored t-SNE (Overview)

<table>
<tr>
<td align="center"><b>ESM-2</b></td>
<td align="center"><b>Dayhoff</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig_tsne_by_domain_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig_tsne_by_domain_dayhoff.png" width="100%"></td>
</tr>
</table>

---



## 🧮 Perplexity (ESM-2 Placeholder vs Dayhoff Results)

> Replace the left placeholder with your ESM-2 perplexity plot once ready.

<table>
<tr>
<td align="center"><b>ESM-2 (placeholder)</b></td>
<td align="center"><b>Dayhoff (available)</b></td>
</tr>
<tr>
<td>
  <img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/perplexity_placeholder_esm2.png" alt="Perplexity Placeholder (ESM-2)" width="100%">
</td>
<td>
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/perplexity_comprehensive_comparison.png" alt="Perplexity Comparison (Dayhoff)" width="100%">
  <br>
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/perplexity_boxplot_dayhoff.png" alt="Perplexity Boxplot (Dayhoff)" width="49%">
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/perplexity_log_boxplot_dayhoff.png" alt="Perplexity Log-Scale Boxplot (Dayhoff)" width="49%">
</td>
</tr>
</table>

<!--
ESM-2 perplexity drop-in instructions:
1) Save your figure at: figures/perplexity_placeholder_esm2.png (or update the src path above).
2) Keep alt text descriptive: e.g., "Perplexity of generated sequences (ESM-2)".
3) If you also produce CSV (e.g., perplexity_scores.csv), link it in the repo for reproducibility.
-->

---

> These side-by-side comparisons reveal how the **embedding backbone** steers generative design — domain separation, entropy/identity trade-offs, and similarity structure all shift with the latent geometry learned by ESM-2 vs Dayhoff.

---

### 🌍 Let’s Connect

- 🔗 <a href="https://www.linkedin.com/in/melaku-g-85009268/">LinkedIn</a>  
- ✉️ melaku.garsamo@gmail.com  
- 🧬 <a href="https://github.com/mgarsamo?tab=repositories">GitHub Projects</a>  

---

<!--
**mgarsamo/mgarsamo** is a ✨ special ✨ repository because its `README.md` appears on your GitHub profile.
-->
