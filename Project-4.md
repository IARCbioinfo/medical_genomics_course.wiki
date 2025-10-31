# **Project 4: Exploring morpho-molecular classification of Lung Neuroendocrine Tumours (LNETs)**

## 1. Overview

This research project extends the [LUAD practical](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Practical-2) on **AI foundation models in computational pathology** to a rarer and biologically distinct disease: **lung neuroendocrine tumours (LNETs)**, also called **lung carcinoids**.

In this project you will reuse similar approaches — unsupervised exploration and supervised prediction from **whole-slide images (WSI)** using **TRIDENT** and **foundation model embeddings** — to investigate the morphological and molecular heterogeneity of lung carcinoids.  

## 2. Background and rationale

Lung neuroendocrine tumours (LNETs) are **rare malignancies**, representing roughly **2–3 % of all lung cancers**.  
They include **typical carcinoids (TC)** and **atypical carcinoids (AC)** — both *well-differentiated* neuroendocrine tumours — as opposed to **small-cell** and **large-cell neuroendocrine carcinomas (SCLC, LCNEC)**, which are *poorly differentiated* and much more aggressive.

LNETs typically occur in **non-smokers or light smokers** and are **increasing in incidence**, partly due to improved detection and diagnostic awareness.  Clinically, they often present with **non-specific or hormone-related symptoms** (e.g. cough, recurrent infections, carcinoid syndrome), leading to **delayed diagnosis**.  While many patients have excellent long-term survival, **a subset experience recurrence or metastasis years after surgery**, making **risk stratification and long-term follow-up challenging**.  

Despite their relatively indolent appearance, it remains **difficult to predict which patients will relapse**, as the current histopathological classification based on **mitotic count and necrosis** only partially captures tumour aggressiveness.

### From morphology to molecular taxonomy

The molecular landscape of LNETs was first comprehensibely characterized by **Alcala N. *et al.*, *Nature Communications* 2019**, [*Integrative and comparative genomic analyses identify molecular subtypes of lung carcinoids*](https://www.nature.com/articles/s41467-019-11276-9).   This landmark study identified three reproducible molecular subtypes — **A1, A2, and B** — associated with distinct genomic alterations, methylation patterns, and clinical behaviours. These molecular groups provided the foundation for a **molecular taxonomy** more predictive of biology and outcome than the classical WHO categories.

Building upon this, our team revisited LNET classification in subsequent multi-omics and AI studies:

- **Mathian E. *et al.*, *ESMO Open* 2024** [*Assessment of the current and emerging criteria for the histopathological classification of lung neuroendocrine tumours*](https://www.esmoopen.com/article/S2059-7029(24)01360-7/fulltext)  
  → Demonstrated the limitations of current morphological criteria (mitotic count, necrosis) and the **low reproducibility** among expert pathologists. Deep-learning models trained directly on H&E slides also **failed to accurately separate typical from atypical carcinoids**, confirming the inherent difficulty of this boundary.

- **Sexton-Oates A. *et al.*, *medRxiv* 2025** [*A clinically relevant morpho-molecular classification of lung neuroendocrine tumours*](https://www.medrxiv.org/content/10.1101/2025.07.18.25331556v1)  
  → Better described the molecular groups and the supra-carinoids in particular, and showed that, although morphology poorly captures the TC–AC distinction, **deep-learning representations correlate strongly with the molecular groups A1, A2, B**.

Together, these studies suggest that **morphological signals predictive of molecular identity exist**, but lie beyond the current human visual diagnosis criteria. With the emergence of large-scale **foundation models**, it is now possible to test whether **general-purpose pathology representations** can capture these deeper morpho-molecular axes.

## 3. Objectives

The project’s main goal is to **re-evaluate lung carcinoids through the lens of foundation model embeddings** and determine whether new AI representations can better reveal molecular and prognostic structure. The core objectives are:

1. **Data exploration**
   - Use the **provided TRIDENT embeddings** (pre-computed from WSI tiles to save computation time) to perform unsupervised analysis (e.g., UMAP, PCA).  
   - Examine whether the resulting structure reflects:
     - histological type (TC vs AC),
     - molecular groups (A1, A2, B),
     - recurrence-free survival (RFS).
     - other important biological or molecular features (see point 3 below)

2. **Predictive modelling**
   - Train and evaluate simple classifiers to predict:
     - **Histological type** (TC vs AC)  
     - **Molecular subtype** (A1, A2, B)  
     - **Recurrence-free survival group** (high vs low RFS)  
   - Compare performance with the metrics reported in **Figure 3b–c** of the *medRxiv* preprint (Barlow-Twins and RoFormer-MIL).

3. **Exploratory extensions**
   - Investigate whether embeddings can predict additional features such as:
     - **Immune archetypes**  
     - **MEN1 mutation status**  
     - **TERT expression level**  
     - **supra-carcinoids** 
     - ...

## 4. Open questions

You should be able to answer some of these questions, at least partially at the end of the project:
- Do modern **foundation model embeddings** (e.g. from CONCH) provide higher separability or generalisation than previous self-supervised approaches?  
- Why can AI models recover **molecular** but not **histological** distinctions in carcinoids?  
- Are **supra-carcinoids** morphologically similar or distinct entities?  
- Can morphological representations reveal **prognostic sub-groups** within the same molecular class?  
- What implications would such findings have for **patient follow-up and relapse surveillance**?
