## Hi there <span style="animation: wave 2s infinite;">👋</span>, I am Melaku!
<h1 align="center">🔬 Melaku Garsamo</h1>
<p align="center">
  <em> Protein Engineer • Machine Learning Scientist • Computational Biologist </em><br>
  <strong>Creator of <a href="https://github.com/mgarsamo/EmbedDiff_ESM">EmbedDiff-ESM</a> 🧬 and <a href="https://github.com/mgarsamo/EmbedDiff-Dayhoff">EmbedDiff-Dayhoff</a> 🔄</strong><br>
  <a href="https://mgarsamo.github.io/EmbedDiff_ESM/embeddiff_esm2_summary_report.html"><img src="https://img.shields.io/badge/📊%20View%20EmbedDiff-ESM%20Report-orange"></a>
  <a href="https://mgarsamo.github.io/EmbedDiff-Dayhoff/index.html"><img src="https://img.shields.io/badge/📊%20View%20Dayhoff%20Report-blue"></a>
</p>

---

### 👋 About Me

🔬 I'm a hybrid protein engineer and ML scientist with deep experience in both wet-lab experimentation and machine learning for protein design.  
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

👉 [EmbedDiff-ESM report](https://mgarsamo.github.io/EmbedDiff_ESM/embeddiff_esm2_summary_report.html)  
👉 [EmbedDiff-Dayhoff report](https://mgarsamo.github.io/EmbedDiff-Dayhoff/embeddiff_dayhoff_summary_report.html)  

---

## 📑 Comparative Benchmark: EmbedDiff-ESM2 vs EmbedDiff-Dayhoff  

I developed and compared two parallel **latent diffusion pipelines for de novo protein design**, each conditioned on a different pretrained embedding backbone: **EmbedDiff-ESM2**, which leverages Meta's ESM-2 protein language model trained at evolutionary scale, and **EmbedDiff-Dayhoff**, which uses Microsoft's Dayhoff-3B model trained on clustered UniRef with substitution-aware geometry. Both pipelines share the same workflow—embedding natural protein sequences into latent space, training a denoising diffusion model to learn biologically meaningful manifolds, and decoding embeddings into amino acid sequences with a Transformer-based decoder—followed by rigorous multi-metric evaluation. Unlike traditional structure-based or template-driven design approaches, EmbedDiff explores protein sequence space without structural supervision, enabling us to test how different embedding backbones influence novelty, plausibility, and functional diversity. To benchmark generated sequences, I combined **perplexity scoring with ProtT5**, **t-SNE domain clustering**, **logistic regression probes**, **entropy vs identity trade-offs**, **cosine similarity distributions**, **domain overlays**, and **AlphaFold2 structural validation**, providing a holistic view of backbone performance. Our results show that both models produce very high-perplexity sequences, confirming that diffusion pushes into novel sequence space beyond the immediate training manifold, while global plausibility remains comparable between ESM-2 and Dayhoff. At the local level, however, differences emerge: ESM-2 tends to generate more conservative, higher-identity outputs that preserve natural priors, whereas Dayhoff explores higher-entropy, more divergent solutions. Together, these findings demonstrate that **embedding choice directly steers generative exploration of protein space**, with ESM-2 offering stability and conservation, and Dayhoff driving evolutionary exploration—two complementary strategies for advancing generative protein engineering.  

---

## 🧭 Domain-Colored t-SNE (Overview)  
> **Takeaway:** ESM-2 embeddings produce slightly tighter domain separation, while Dayhoff preserves broader evolutionary diversity in latent space.  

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


---
## ✅ Logistic Regression Backbone Check (Classification Sanity)  
> **Takeaway:** Both backbones retain strong class separability, validating that embeddings encode sufficient biological signal for downstream classifiers.  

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

## 🔬 Latent Diffusion Training — Cross-Entropy Loss  
> **Takeaway:** Training dynamics are comparable across backbones, with both models converging steadily under diffusion noise scheduling.  

<table>
<tr>
<td align="center"><b>ESM-2</b></td>
<td align="center"><b>Dayhoff</b></td>
</tr>
<tr>
<td><img src="https://github.com/mgarsamo/EmbedDiff_ESM/raw/main/figures/fig2b_loss_esm2.png" width="100%"></td>
<td><img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/fig2b_loss_dayhoff.png" width="100%"></td>
</tr>
</table>

----

## 🧮 Entropy vs Sequence Identity  
> **Takeaway:** Both backbones show a comparable global entropy–identity distribution.  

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
> **Takeaway:** Identity and cosine similarity histograms reveal overlapping regimes for both ESM-2 and Dayhoff.  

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



## 🧩 Domain Overlay — Real vs Generated (t-SNE)  
> **Takeaway:** Generated sequences cluster near real domains but backbone choice shifts how tightly generated points adhere to natural evolutionary space.  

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



## 🧮 Perplexity (ESM-2 vs Dayhoff Results)  
> **Takeaway:** Despite absolute perplexity being high for both, distributions overlap strongly—suggesting backbone choice does not dramatically alter global plausibility.  

<table>
<tr>
<td align="center"><b> ESM-2 vs Dayhoff</b></td>
</tr>
<tr>
<td>
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/identity_score_overlay_comparison_esm2_vs_dayhoff.png" alt="Identity Comparison" width="100%">
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/entropy_overlay_comparison_esm2_vs_dayhoff.png" alt="Entropy Comparison" width="100%">
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/perplexity_comprehensive_comparison.png" alt="Perplexity Comparison" width="100%">
</td>
</tr>
</table>

---

## 🧬 AlphaFold2 Structural Validation (ESM-2 vs Dayhoff)
> **Takeaway:** Dayhoff shows slight structural advantages with higher mean pLDDT (62.41 vs 60.50) and pTM scores (0.596 vs 0.559), though differences are not statistically significant—validating both models produce comparable structural quality.

<table>
<tr>
<td align="center"><b>Structural Quality Comparison</b></td>
</tr>
<tr>
<td>
  <img src="https://github.com/mgarsamo/EmbedDiff-Dayhoff/raw/main/figures/af2_esm_vs_dayhoff_comparison.png" alt="AlphaFold2 Structural Validation" width="100%">
</td>
</tr>
</table>

**Key Structural Metrics:**
- **High-confidence sequences (pLDDT > 70):** Dayhoff 25% vs ESM-2 12.5%
- **Good structural quality (pTM > 0.5):** Both models ~75-88%
- **Statistical significance:** Not significant (p > 0.05), confirming comparable quality
- **Winner:** Dayhoff by small margins, but both models validate as viable alternatives

---

> These side-by-side comparisons reveal how the **embedding backbone** steers generative design — domain separation, entropy/identity trade-offs, similarity structure, and structural quality all shift with the latent geometry learned by ESM-2 vs Dayhoff.

---

### 🌍 Let's Connect

- 🔗 <a href="https://www.linkedin.com/in/melaku-g-85009268/">LinkedIn</a>  
- ✉️ melaku.garsamo@gmail.com  
- 🧬 <a href="https://github.com/mgarsamo?tab=repositories">GitHub Projects</a>  

---

<!--
**mgarsamo/mgarsamo** is a ✨ special ✨ repository because its `README.md` appears on your GitHub profile.
-->
