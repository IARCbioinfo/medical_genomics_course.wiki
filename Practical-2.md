# Practical 2: AI Foundation Models in Computational Pathology — Application to Lung Adenocarcinoma (LUAD)

## 1. Introduction

### Lung cancer and its major subtypes

Lung cancer remains the **leading cause of cancer-related death worldwide**, responsible for approximately 1.8 million deaths each year ([GLOBOCAN 2022](https://acsjournals.onlinelibrary.wiley.com/doi/full/10.3322/caac.21834)). It encompasses several biologically distinct diseases, broadly divided into:

- **Small-cell lung carcinoma (SCLC)** — about 15% of cases, usually very aggressive and strongly associated with smoking.
- **Non-small-cell lung carcinoma (NSCLC)** — around 85% of cases, including:
  - **Lung adenocarcinoma (LUAD)**  
  - **Lung squamous cell carcinoma (LUSC)**  

Among them, **LUAD** is the most common subtype (≈40–50% of all lung cancers). It typically develops in the **peripheral regions** of the lungs and, although often associated with smoking, it also occurs in **non-smokers**, especially in women and in Asian populations.  In contrast, **LUSC** usually arises in the **central bronchi** and shows a stronger correlation with heavy tobacco exposure.

Distinguishing LUAD from LUSC is a **routine diagnostic task** for pathologists using **hematoxylin–eosin (H&E) stained slides**. Their characteristic morphology (glandular structures in LUAD vs keratin pearls and intercellular bridges in LUSC) makes visual diagnosis relatively straightforward. Consequently, LUAD–LUSC classification is often used as a **benchmark for computational pathology models**, though it is an **“easy task”** for trained pathologists.

In this practical, we will **go beyond this basic classification** and explore more **clinically meaningful applications** of artificial intelligence in pathology.

## 2. The importance of *EGFR* in lung adenocarcinoma

The *EGFR* gene (*Epidermal Growth Factor Receptor*) encodes a transmembrane receptor tyrosine kinase involved in **cell proliferation, survival, and differentiation**. Activating mutations in *EGFR* lead to continuous signaling through pathways such as **MAPK** and **PI3K–AKT**, promoting uncontrolled tumour growth. *EGFR* mutations occur in roughly **10–15% of LUAD cases in Western populations**, and up to **40–50% in East Asian patients**, and are **more common in never-smokers** (and in women and East-Asian populations) than in smokers ([Ko 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9632177/)). There is also growing evidence that **ambient air pollution (PM2.5)** can **promote** EGFR-mutant LUAD in people who have never smoked ([Hill *et al.*, *Nature* 2023](https://pubmed.ncbi.nlm.nih.gov/37020004/)).

 The discovery of *EGFR* mutations in the early 2000s revolutionized lung cancer therapy by introducing **targeted treatments** known as **EGFR tyrosine kinase inhibitors (TKIs)** ([Lynch *et al.*, *NEJM* 2004](https://doi.org/10.1056/NEJMoa040938); [Paez *et al.*, *Science* 2004](https://doi.org/10.1126/science.1099314)). These drugs — such as *gefitinib*, *erlotinib*, or *osimertinib* — block aberrant EGFR signaling and can lead to **dramatic tumour shrinkage and prolonged survival** compared with standard chemotherapy. First-line **osimertinib** (a 3rd-generation EGFR-TKI) has dramatically improved survival outcomes in *EGFR*-mutant lung adenocarcinoma. The **FLAURA2** trial combining **osimertinib + platinum-based chemotherapy** reported a **median OS of 47.5 months**—nearly **double** the survival observed before the TKI era, when platinum chemotherapy alone yielded a **median OS of 23.6 months** ([Maemondo *et al.*, *NEJM* 2010](https://pubmed.ncbi.nlm.nih.gov/20573926/); [FLAURA2 WCLC 2025 abstract](https://www.jto.org/article/S1556-0864(25)01065-2/abstract); [AstraZeneca Press Release, 2025](https://www.astrazeneca.com/media-centre/press-releases/2025/tagrisso-plus-chemotherapy-demonstrated-a-median-overall-survival-of-nearly-four-years.html)).
  

In clinical practice, *EGFR* status is typically determined through **molecular testing** (DNA sequencing, PCR, or next-generation sequencing). However, these tests require **specialized equipment, time, and cost**, and may not be available in all hospitals — particularly in low-resource settings.

Routine histology is available for every case. If AI could **screen for *EGFR* mutation status directly from H&E**:
- results could be **fast** and **low-cost**,
- triage could **prioritize** confirmatory molecular testing,
- and settings with limited molecular infrastructure could **benefit sooner**.

## 3. Predicting survival from histology

Beyond molecular alterations, a key clinical question is: **how aggressive is this tumour?**  
Predicting **patient survival** or **prognosis** is central to treatment decisions. Current prognostic factors (tumour stage, grade, etc.) explain only part of the variability in outcomes.

WSIs encode tumour morphology, microenvironment, and spatial organization that correlate with **prognosis**. Recent advances in **deep learning** have demonstrated that **AI models can extract subtle patterns from histology that correlate with survival**, sometimes capturing signals beyond human perception (e.g., pan-cancer TCGA analysis: [Wulczyn *et al.*, *PLOS ONE* 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7299324/)).  


## 4. Data and tools for this practical

### Whole-slide images (WSI): CPTAC-LUAD on The Cancer Imaging Archive (TCIA)
  👉 https://www.cancerimagingarchive.net/collection/cptac-luad/

### Curated labels (EGFR status, survival) Patho-Bench / CPTAC_LUAD on Hugging Face  
  👉 https://huggingface.co/datasets/MahmoodLab/Patho-Bench/tree/main/cptac_luad


### TRIDENT — Toolkit for WSI processing & embeddings
  👉 https://github.com/mahmoodlab/TRIDENT  

### Patho-Bench — Standardized benchmark for pathology FMs
  👉 https://github.com/mahmoodlab/Patho-Bench  
**Dataset hub:** https://huggingface.co/datasets/MahmoodLab/Patho-Bench

### Scikit-learn: Machine learning in Python
  👉  https://scikit-learn.org/stable/

### Scikit-survival: a Python module for survival analysis
  👉  https://scikit-survival.readthedocs.io/en/stable/

### Preprint (arXiv) (introduces **TRIDENT** and **Patho-Bench**)
*Accelerating Data Processing and Benchmarking of AI Models for Pathology* , [arXiv:2502.06750](https://arxiv.org/abs/2502.06750).

## 5. What you will do

1. **WSI preprocessing**
   - Separate tissue and background
   - Split slides into tiles
   - Create tile and slide embeddings

2. **Unsupervised exploration**  
   - Extract **foundation-model embeddings** from LUAD WSIs with TRIDENT.  
   - Visualize structure (e.g., PCA, UMAP), cluster slides/tiles, and relate clusters to clinical variables.

3. **Supervised prediction**  
   - **EGFR mutation:** train and evaluate slide-level models to predict mutation status from H&E.  
   - **Survival:** build and assess models for risk stratification (e.g., Cox loss, C-index).

You will gain hands-on experience with **WSI data handling**, **foundation model embeddings**, **weakly-supervised slide modeling**, and **clinical evaluation**.
