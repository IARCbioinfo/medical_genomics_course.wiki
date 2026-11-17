# Project 2: Cell-cell interaction inference and identification of pro- and anti-tumoral components

## Overview 
This research project introduces the analysis of **cell–cell communication (CCC)** in cancer using single-cell transcriptomics data. The project focuses on inferring ligand–receptor–mediated interactions, constructing **cell-cell interaction (CCI) networks**, and **identifying pro- and anti-tumoral functional components** in the inferred results. It provides hands-on experience in analysing single-cell data from a real study and applying state-of-the-art computational tools for cell-cell interaction inference. The project aims to provide insights into how the pro- and anti-tumoral components of the tumor microenvironment regulate the cellular ecosystem in cancer.

## Background 
**Cell–cell communication (CCC)** coordinates cellular activities within tissues and is fundamental to both physiological and pathological processes. CCC occurs through multiple mechanisms, including direct cell contact and the exchange of secreted signalling molecules such as proteins, hormones, and neurotransmitters, and can be modulated by external agents including drugs, chemicals, and pathogens. A primary layer of CCC can be examined through ligand–receptor (LR) interactions, whereby ligand binding activates receptor-mediated signalling cascades that modify cellular states.

Advances in single-cell RNA sequencing (scRNA-seq) and spatial transcriptomics (ST) technologies have substantially improved the resolution at which cellular heterogeneity and organization can be characterized. These technologies enable systematic, data-driven analysis of CCC by providing detailed measurements of gene expression and spatial context at single-cell resolution.  

**Cell–cell interaction (CCI) networks** derived from these data provide a useful proxy for the functional organization of the cancer ecosystem. By examining which cell types interact, the strength of these interactions, and the dominant signalling pathways involved, we can infer how tumors coordinate growth, remodel their microenvironment, and evade immune responses. Structural properties of CCI networks can reveal critical communication routes and potential therapeutic vulnerabilities that may not be detectable through cell-intrinsic analyses alone.

### The tumor microenvironment as an ecosystem
A tumor is embedded in a **tumor microenvironment (TME)** of immune, stromal, and endothelial cells, which can be seen as an **ecosystem of interacting cell populations**. Two opposing kinds of actors and interactions coexist in this ecosystem:

- **Pro-tumoral components** promote and protect the tumor: for example, cancer-associated fibroblasts and tumor-associated macrophages that support tumor growth and remodel the tissue, or immune checkpoint interactions (such as PD-L1–PD-1) that suppress the immune attack.
- **Anti-tumoral components** fight the tumor: for example, cytotoxic T cells and NK cells that kill malignant cells, or chemokine signals (such as CXCL9/10–CXCR3) that recruit these cells into the tumor.

Example of this concept in a study of  oesophageal adenocarcinoma: [Lonie J, Barbour A, Dolcetti R](https://www.cancertreatmentreviews.com/action/showPdf?pii=S0305-7372%2821%2900067-0)  

Tumor progression depends on the balance between these two components. Because some cell types and signals can play either role depending on the context, separating them in real data is not trivial, and it is the central question of this project.

## Data and reference study
In this project, you will perform systematic CCI inference and network analysis across an extensive cohort of colorectal tumor samples from the study: [Lee, HO., Hong, Y., Etlioglu, H.E. et al.](https://www.nature.com/articles/s41588-020-0636-z)  

Pre-processed single-cell datasets from the study are available on osiris (/data/Training-MG/files/data/Project2_2026_CCI_analysis/single_cell_data).  
Data source: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132465

## Objectives
1.  Infer cell-cell interactions from single-cell data of colorectal tumors from different patients. The inferred interactions provide a snapshot of the state of each patient’s tumor ecosystem.
2.  Identify pro- and anti-tumoral components from the inferred interactions.
3.  Visualize the cell-cell interaction networks of the pro-tumoral and anti-tumoral components.

## Steps
1.  Load the single-cell dataset and give an overview of the data: How many tumor samples, cells, and genes does it contain? What information is available in the metadata? Which processing steps have already been performed?
2.  First, select only cells from tumor tissue (Class==Tumor). Give a sense of the cell type annotations: Which major cell types and subtypes were identified? What hypotheses do Lee et al. make in the original study about the influence of these cell types on tumor progression?
3.  Apply a CCI inference method to each sample. We recommend using CellChat (R package) ([github](https://github.com/jinworks/CellChat), [tutorial](https://htmlpreview.github.io/?https://github.com/jinworks/CellChat/blob/master/tutorial/CellChat-vignette.html), [paper](https://www.nature.com/articles/s41596-024-01045-4)), but you may use another inference method of your choice. Note, however, that you may need a functional classification of the interactions (e.g., by signalling pathway), which is not available in every method. What information does the output provide? 
4.  We want to understand which cell types and interactions are pro-tumoral (helping the tumor grow and progress) and which are anti-tumoral (restraining or attacking the tumor). Propose a method for identifying pro- and anti-tumoral components from the inferred list of interactions. You may use the original study, the scientific literature on particular signalling pathways or individual interactions, and the interaction scores you've obtained with the CCI inference method.	
5.  Represent the two components as cell-cell interaction networks. What is the distribution of interaction scores for pro- and anti-tumoral interactions? What can we conclude from these scores?






