# Project 2: Cell-cell interaction networks inference and structural analysis across cancer types.

## Overview 
This research project introduces the analysis of **cell–cell communication (CCC)** in cancer using single-cell and spatial transcriptomics data. By integrating **scRNA-seq and Visium ST datasets**, the project focuses on inferring ligand–receptor–mediated interactions, constructing CCI networks, and **comparing their structural properties across multiple tumor types**. It provides hands-on experience with state-of-the-art computational tools for deconvolution, communication inference, and network analysis, providing insights on how different cancers organise and regulate their cellular ecosystems.

## Background 
**Cell–cell communication (CCC)** coordinates cellular activities within tissues and is fundamental to both physiological and pathological processes. CCC occurs through multiple ways, including direct cell contact and the exchange of secreted signalling molecules such as proteins, hormones, and neurotransmitters, and can be modulated by external agents including drugs, chemicals, and pathogens. A primary layer of CCC can be examined through ligand–receptor (LR) interactions, whereby ligand binding activates receptor-mediated signalling cascades that modify cellular states.

Advances in single-cell RNA sequencing (scRNA-seq) and Spatial Transcriptomics (ST) have substantially improved the resolution at which cellular heterogeneity and organization can be characterized. These technologies enable systematic, data-driven analysis of CCC by providing detailed measurements of gene expression and spatial context at single-cell resolution.  

**Cell–cell interaction (CCI) networks** derived from these data provide a useful proxy for the functional organization of the cancer ecosystem. By examining which cell types interact, the strength of these interactions, and the dominant signalling pathways involved, we can infer how tumors coordinate growth, remodel their microenvironment, and evade immune responses. Structural properties of CCI networks therefore highlight critical communication routes and potential therapeutic vulnerabilities that may not be detectable through cell-intrinsic analyses alone.

In this project, you will perform systematic CCI inference and network analysis across an extensive cohort of colorectal tumor samples from the study: [Lee, HO., Hong, Y., Etlioglu, H.E. et al.](https://www.nature.com/articles/s41588-020-0636-z#citeas)

## Data 
Single-cell datasets from the study are available at osiris (/data/Training-MG/files/data/Project2_2026_CCI_analysis/single_cell_data)  
Data source: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132465

## Objectives
1.  Compute cell-cell interactions from single cell datasets of colorectal cancer in different patients. The obtained interactions approximate a state of the tumor ecosystem. 
2.  Identify pro- and anti-tumoral components from the inferred interactions.
3.  Visualize the cell-cell interaction networks for pro-tumoral vs. anti-tumoral components.

## Steps
1.  Load the single-cell dataset. Give an overview of the data: hom many tumor samples, cells, genes it contains? which information we find in the the metadata? which processing steps were already performed?
2.  At first, select only cells from tumor tissue ("Class"==Tumor). Give a sense of the cell type annotations, which major cell types and subtypes were identified? Which hypotheses are made in the original study of Lee et al. regarding the influence of these cell types on the tumor functioning?
3.  Apply a CCI inference method for each sample. For the inference we recommend to use CellChat (R package) ([github](https://github.com/jinworks/CellChat), [tutorial](https://htmlpreview.github.io/?https://github.com/jinworks/CellChat/blob/master/tutorial/CellChat_analysis_of_spatial_transcriptomics_data.html), [paper](https://www.nature.com/articles/s41596-024-01045-4)), but you may use another inference method of your choice. However, you may need to use classification of cell-cell interactions, which is not available in every method. 
Which information do you get from the output? 
4.  We want to understand which cell types and interactions are pro-tumoral (helping tumor in its growth and progression) and which are anti-tumoral (restrain or attack tumor). Propose a method for identifying pro- and anti-tumoral components from the inferred list of interactions. 	
5.  Represent the two components as cell-cell interaction networks. What is the distribution of interaction scores for pro- and anti-tumoral interactions? What can we conclude from the scores?


## Additional Resources





