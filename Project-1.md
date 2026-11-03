# Project 1: Investigating tumor phenotypes

## Overview 
This research project aims to assess whether tumors are mostly composed of generalist or specialist cells. It bridges ecological concepts of habitat specialization with spatial and single cell transcriptomics.

## Background 
Tumors perform multiple tasks for which they adopt a certain phenotype. Trade-offs between these phenotypes have been shown.

In this project, you will perform archetype scoring across an extensive cohort of tumor sections covering six cancer types from the study published in Nature (2024): [Mo, CK., et al.](https://www.nature.com/articles/s41586-024-08087-4)

<img width="1600" height="500" alt="image" src="https://github.com/user-attachments/assets/bb3e52a7-4ad2-4bbf-93f2-d3c41ec76908" />

**Fig. 1 | Overview of snRNAseq and their cell types composition matching Visium ST data (n=48)** From [Mo, CK., et al.](https://www.nature.com/articles/s41586-024-08087-4).


## Data 
Single-cell and spatial transcriptomics datasets from the study are available at osiris (/data/Training-MG/files/data/Project2)  
Data source: https://humantumoratlas.org/publications/hta12_2024_nature_chia-kuei-mo?tab=scrna-seq

## Objectives
1.  Compute archetype scores for single-cell data
2.  Normalize and compare scores to assess the degree of specialization of tumors
3.  Quantify the spatial heterogeneity for each archetype

## Steps
1.	Select two (or more) cancer types from [Mo, CK., et al.](https://www.nature.com/articles/s41586-024-08087-4).
2.	Load Visium data and corresponding scRNAseq samples (.rds Seurat objects).
3.	Compute archetype scores based on the gene sets from Hausser and Alon Nat Commun.
4.	Normalize the scores between 0 and 1
5.      Compute spatial scores and spatial autocorrelation metrics

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/3be33282-0c59-489a-9dce-d22a91aef359" />  

**Fig. 2 | The dominant tumour-promoting immune archetype serves as a scaffold to identify the reactive tumour-eliminating cellular network.** (From [Combes, A.J., Samad, B. & Krummel, M.F.](https://www.nature.com/articles/s41568-023-00578-2), Fig.5.)

## Additional Resources
To learn about archetypes : https://www.nature.com/articles/s41568-020-0241-6