# Project 3: 


## Background 

Something about cell-cell interaction networks and their structure.  
Study: https://www.nature.com/articles/s41586-024-08087-4#Abs1

## Data 
put on Training-MG (all samples corresponding to Mo study)
## Goals
1.	Compare topological metrics of cell-cell interaction networks for different types of cancer. Do the communication networks have distinct structures for different cancer types?
2.	Obtain distribution of interaction scores for pro-tumoral vs. anti-tumoral interactions.
## Steps
1.	Select two cancer types from Mo, CK., Liu, J., Chen, S. et al. study (https://www.nature.com/articles/s41586-024-08087-4).
2.	Load Visium data and corresponding scRNAseq samples (.rds Seurat objects).
3.	Perform cell type deconvolution of the Visium slides using corresponding scRNAseq as a reference (Example: 1[Seurat spatial tutorial](https://satijalab.org/seurat/articles/spatial_vignette.html)). Perform assignment of cell types to spots in a reasonable way.  
4.	Apply a CCI inference method on spatial Visium datasets. Obtain cell-cell interaction networks for each tumour sample. For the inference method you can choose one of the two:
    * CellChat (R package) ([github](https://github.com/jinworks/CellChat), [tutorial](https://htmlpreview.github.io/?https://github.com/jinworks/CellChat/blob/master/tutorial/CellChat_analysis_of_spatial_transcriptomics_data.html), [paper](https://www.nature.com/articles/s41596-024-01045-4))
    * COMMOT (python package) (link to tutorial and paper) 
5.	Compute network centrality metrics (from CellChat or not) of the obtained networks. Compare within cancer type and between cancer types. 
6.	(Optional) Divide the interactions on pro-tumoral and anti-tumoral interactions based on the immune archetype study (link to the study and page. Add the image ?)

## Resources




