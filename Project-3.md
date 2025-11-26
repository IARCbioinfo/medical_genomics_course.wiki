# Project 3: Cell-cell interaction networks inference and structural analysis across cancer types.

## Overview 
This research project introduces the analysis of **cell–cell communication (CCI)** in cancer using single-cell and spatial transcriptomics data. By integrating **scRNA-seq and Visium ST datasets**, the project focuses on inferring ligand–receptor–mediated interactions, constructing CCI networks, and **comparing their structural properties across multiple tumor types**. It provides hands-on experience with state-of-the-art computational tools for deconvolution, communication inference, and network analysis, providing insights on how different cancers organise and regulate their cellular ecosystems.

## Background 
**Cell–cell communication (CCC)** coordinates cellular activities within tissues and is fundamental to both physiological and pathological processes. CCC occurs through multiple ways, including direct cell contact and the exchange of secreted signalling molecules such as proteins, hormones, and neurotransmitters, and can be modulated by external agents including drugs, chemicals, and pathogens. A primary layer of CCC can be examined through ligand–receptor (LR) interactions, whereby ligand binding activates receptor-mediated signalling cascades that modify cellular states.

Advances in single-cell RNA sequencing (scRNA-seq) and Spatial Transcriptomics (ST) have substantially improved the resolution at which cellular heterogeneity and organization can be characterized. These technologies enable systematic, data-driven analysis of CCC by providing detailed measurements of gene expression and spatial context at single-cell resolution.  

**Cell–cell interaction (CCI) networks** derived from these data provide a useful proxy for the functional organization of the cancer ecosystem. By examining which cell types interact, the strength of these interactions, and the dominant signalling pathways involved, we can infer how tumors coordinate growth, remodel their microenvironment, and evade immune responses. Structural properties of CCI networks therefore highlight critical communication routes and potential therapeutic vulnerabilities that may not be detectable through cell-intrinsic analyses alone.

In this project, you will perform systematic CCI inference and network analysis across an extensive cohort of tumor sections covering six cancer types from the study published in Nature (2024): [Mo, CK., et al.](https://www.nature.com/articles/s41586-024-08087-4)

<img width="1600" height="500" alt="image" src="https://github.com/user-attachments/assets/bb3e52a7-4ad2-4bbf-93f2-d3c41ec76908" />

**Fig. 1 | Overview of snRNAseq and their cell types composition matching Visium ST data (n=48)** From [Mo, CK., et al.](https://www.nature.com/articles/s41586-024-08087-4).


## Data 
Single-cell and spatial transcriptomics datasets from the study are available at osiris (/data/Training-MG/files/data/Project3_CCI_analysis)

## Objectives
1.  Obtain cell-cell interaction networks for spatial datasets across different tumours and multiple cancer types (at least 2). 
2.  Perform comparative analysis of basic topological metrics of cell-cell interaction networks for different types of cancer. 
Do the communication networks have distinct structures for different cancer types?
3.  Compute and visualize the distribution of interaction scores for pro-tumoral vs. anti-tumoral interactions.

## Steps
1.	Select two cancer types from [Mo, CK., et al.](https://www.nature.com/articles/s41586-024-08087-4).
2.	Load Visium data and corresponding scRNAseq samples (.rds Seurat objects).
3.	Perform cell type deconvolution of the Visium slides using corresponding scRNAseq as a reference (Example in R: [Seurat spatial tutorial](https://satijalab.org/seurat/articles/spatial_vignette.html)). Perform assignment of cell types to spots in a reasonable way.  
4.	Apply a CCI inference method on spatial Visium datasets. Obtain cell-cell interaction networks for each tumour sample. For the inference you can choose one of the two methods:
    * CellChat (R package) ([github](https://github.com/jinworks/CellChat), [tutorial](https://htmlpreview.github.io/?https://github.com/jinworks/CellChat/blob/master/tutorial/CellChat_analysis_of_spatial_transcriptomics_data.html), [paper](https://www.nature.com/articles/s41596-024-01045-4))
    * COMMOT (python package) ([tutorial](https://commot.readthedocs.io/en/latest/index.html), [paper](https://www.nature.com/articles/s41592-022-01728-4))
5.	Compute network centrality metrics (from CellChat or not) of the obtained networks. Compare within cancer type and between cancer types. 
6.	(Optional) Divide the interactions on pro-tumoral and anti-tumoral interactions based on the immune archetype study ([Combes, A.J., Samad, B. & Krummel, M.F.](https://www.nature.com/articles/s41568-023-00578-2)). Compute and visualize the distributions of interaction scores, by taking anti-tumoral interaction scores with negative sign and pro-tumoral interaction scores with positive sign.

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/3be33282-0c59-489a-9dce-d22a91aef359" />  

**Fig. 2 | The dominant tumour-promoting immune archetype serves as a scaffold to identify the reactive tumour-eliminating cellular network.** (From [Combes, A.J., Samad, B. & Krummel, M.F.](https://www.nature.com/articles/s41568-023-00578-2), Fig.5.)

## Resources
https://www.annualreviews.org/docserver/fulltext/ecolsys/51/1/[es51_guimaraes_supmat.pdf](https://www.annualreviews.org/docserver/fulltext/ecolsys/51/1/es51_guimaraes_supmat.pdf?expires=1764157896&id=id&accname=guest&checksum=6F4BEC50621E0B011CD726ADC59E27DB)?expires=1764157896&id=id&accname=guest&checksum=6F4BEC50621E0B011CD726ADC59E27DB




