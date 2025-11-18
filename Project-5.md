# Project 5: Multimodal analysis of molecular data and encoded medical image data

## 1. Overview

This research project extends the computational pathology techniques introduced in the LUAD practical to a new question:  
**Can whole-slide image (WSI) foundation model embeddings be integrated with transcriptomics to generate a morpho-molecular classification of malignant pleural mesothelioma (MPM)?**

Students will use **TCGA-MESO** samples — for which both **RNA sequencing** data and **digital pathology WSIs** are available — and will compare multiple strategies for **multimodal integration**, including intermediate and late data fusion approaches.  
The project builds on the **MESOMICS** framework and the integrated molecular classification presented in:

- **Mangiante et al., *Nature Genetics* 2023**  
  *Multiomic analysis of malignant pleural mesothelioma identifies molecular axes and specialised tumour profiles driving intertumor heterogeneity”*  
  https://www.nature.com/articles/s41588-023-01321-1  

The goal is to determine whether **computational pathology foundation models** can capture axes of variation identified in the MESOMICS project, and whether these representations can support a new, data-driven, morpho-molecular taxonomy.

To do this, the WSI embeddings for two types of pathology foundation models are provided using Trident:
- **Titan** embeddings *Ding, Tong, et al. "A multimodal whole-slide foundation model for pathology." Nature Medicine (2025): 1-13.)* https://www.nature.com/articles/s41591-025-03982-3.
- **Tangle** embeddings *Jaume, Guillaume, et al. "Transcriptomics-guided slide representation learning in computational pathology." Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition. 2024.* https://openaccess.thecvf.com/content/CVPR2024/html/Jaume_Transcriptomics-guided_Slide_Representation_Learning_in_Computational_Pathology_CVPR_2024_paper.html

Both models are multimodal; Titan is trained on text and images, while Tangle is trained on transcriptomic data and images.

## 2. Background and rationale

Malignant pleural mesothelioma (MPM) is a **rare**, **asbestos-associated** cancer with **poor prognosis**, marked **intra-tumour heterogeneity**, and a **complex tumour–microenvironment interplay**. Traditional histopathological classification distinguishes:

- **Epithelioid**,  
- **Sarcomatoid**, and  
- **Biphasic** subtypes,

but these categories incompletely reflect biological diversity and have limited prognostic value.

The **MESOMICS** project (Nature Genetics 2023) generated deep molecular profiling (genomics–epigenomics–transcriptomics) for MPM and identified:

- **Continuous molecular axes** rather than discrete subtypes,  
- Strong variation along **genomic,**, **proliferation**, **immune**, and **epigenetic** spectra,  
- Gene-expression-derived archetypes capturing major biological gradients,  
- A richer and more prognostic landscape than the classic histological labels.

These results strongly suggest that integrative, multi-modal representations reveal more clinically relevant structure than morphology alone.

While MESOMICS relied heavily on transcriptomics for defining archetypes, **computational pathology foundation models (FMs)** now provide high-quality, general-purpose representations of WSIs.  
This raises key research questions:

- Do WSI embeddings align with transcriptomic axes?  
- Can early or late fusion of WSIs + RNAseq recover known MESOMICS archetypes?  
- Which biological programs (EMT, MKI67, immune infiltration, etc.) are encoded in WSI-derived representations?  
- Can fused morpho-molecular factors improve survival prediction?

This project invites students to explore these questions in an open-ended, research-style manner.

## 3. Objectives

Students will evaluate at least two conceptual strategies for fusing WSI and RNAseq data:

### **A. No fusion (embedding and dimensionality reduction of each modality is done separately)**
1. Compute (or use the provided) **WSI embeddings** from FMs.  
2. Perform **PCA independently** on:
   - RNAseq matrix,  
   - WSI embedding matrix.

### **B. Late fusion (embedding and dimensionality reduction of each modality alone first, alignment last)**  
1. Use the PCs obtained for RNAseq and WSI in A.
3. Align the two PCA spaces via **canonical correlation analysis (CCA)**.  

Canonical Correlation Analysis (CCA) is a classical multivariate method that finds two linear projections (one per modality) maximising the correlation between paired data points, providing a principled way to align two high-dimensional modalities in a shared latent space.

### **C. Intermediate fusion with Multi-Omics Factor Analysis (MOFA) (embedding of each modality alone, alignment, selection of latent factors of interest last)**  
Multi-Omics Factor Analysis (MOFA) is an unsupervised framework designed to integrate high-dimensional multi-omics datasets by learning a set of latent factors that capture the principal sources of coordinated variation across modalities. Originally introduced in 2018 (Argelaguet *et al.*, Mol. Syst. Biol. 2018) and later extended in the MOFA+ framework (Argelaguet *et al.*, Genome Biol. 2020), the method is now implemented and documented in the MOFA2 software suite (https://biofam.github.io/MOFA2/).

Use **MOFA+** to jointly model WSI embeddings and RNAseq:

- View 1 = **RNAseq expression matrix**  
- View 2 = **WSI FM embeddings** (Titan, Tangle, or any other of your choice)

### Compare the structure of the embedding space from different foundation models:

Analyse whether axes reflect:
   - MESOMICS gene-expression archetypes,  
   - histological subtype,  
   - EMT score, MKI67 expression, immune infiltration,  
   - patient survival.

## 4. Open questions

You should be able to answer some of these questions, at least partially, at the end of the project:

- Are some FMs more aligned with RNA variation than others?  
- Do CCA and MOFA reveal strong cross-modal correlation?  
- Are certain foundation models more sensitive to some biological programs?
- Do WSI embeddings dominate or complement the RNA view?  
- Does a fused representation reveal new axes beyond those discovered in MESOMICS?  
- Could such integrative representations support a **new, interpretable morpho-molecular classification** of MPM?
