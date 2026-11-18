# **Project 3: Resolving spatial organization, from local neighborhoods to functional domains**

## 1. Overview
This project introduces two complementary approaches for resolving tissue organization at different scales using spatial proteomics and spatial transcriptomics: cell neighborhood analysis (a kNN-based approach) and spatial domain analysis (using CellCharter). You will apply both to two cancer datasets, evaluate the robustness of the resulting spatial clusters, and assess their biological relevance.


## 2. Background and rationale
Cell neighborhood analysis characterizes the local cellular environment around each cell. For each cell, the cell type composition of its nearest neighbors is computed, and cells with similar local compositions are grouped into neighborhoods. These neighborhoods are enriched or depleted for particular sets of cell types, so they resolve tissue organization at a small, local scale.
Spatial domain analysis identifies larger regions of tissue with a coherent molecular profile, such as functional or anatomical compartments. It uses the molecular profile of each cell (protein or gene expression) together with that of its spatial neighbors, without requiring cell type labels.
The two approaches differ in what drives them. Neighborhoods depend directly on cell type annotation, so their quality is limited by the quality of the labels. Domains do not use labels, but because lineage markers are usually the most variable features, domains can still be driven largely by cell type composition. Whether a domain reflects cell state or function rather than composition depends on the features used and on the spatial scale of aggregation. A key goal of this project is to explore when the two approaches converge and when they diverge.
You will perform both analyses on a spatial proteomics and a spatial transcriptomics dataset. You will learn how to choose parameters, test the stability of your results, and interpret them biologically. By the end, you will have hands-on experience with both methods and a critical understanding of their differences and limitations.

## 3. Data
Dataset 1: Breast cancer, imaging mass cytometry (IMC, spatial proteomics)
Source: Ali et al., Nature Cancer, 2020 (Bodenmiller lab, Zurich, with the METABRIC cohort)
Subtypes: 296 ER+, 40 HER2+, 67 TNBC
Technology: IMC, 37 protein markers

Dataset 2: High-grade serous ovarian cancer, CosMx SMI (spatial transcriptomics)
Source: Yeh et al., Nature Immunology, 2024 (Jerby lab, Stanford)
Cohort: 94 patients; the Discovery dataset has 960 genes and about 490,000 cells from 94 tumors (use the Discovery set)
Technology: CosMx SMI, subcellular resolution, available as Seurat object on [Zenodo](https://zenodo.org/records/12613839)

Biological context: immune-infiltrated vs. immune-excluded tumors

## 4. Objectives
By the end of the project, you will be able to:
Identify cell neighborhoods and spatial domains in both datasets.
Propose and apply approaches to quantify the robustness of these spatial clusters.
Assess their biological relevance.
Compare the two approaches (kNN neighborhoods vs. CellCharter domains) and explain their differences.

## 5. Steps
Part 1: Breast cancer IMC dataset (spatial proteomics)
Load the dataset.
- Apply the kNN neighborhood approach of [Schürch et al. Cell 2020](https://github.com/nolanlab/NeighborhoodCoordination).
- Propose and apply a strategy to select the number of nearest neighbors (k) and the number of clusters.
- Propose and apply a method to compute enrichment scores for each cell type in each neighborhood.
- Propose at least three additional analyses that would strengthen the biological interpretation of the neighborhoods.

Part 2: Ovarian cancer CosMx dataset (spatial transcriptomics)
- Load the dataset.
- Apply the kNN neighborhood approach of Schürch et al.
- Install CellCharter (https://github.com/CSOgroup/cellcharter).
- Run CellCharter (see tutorial [here](https://cellcharter.readthedocs.io/en/latest/notebooks/cosmx_human_nsclc.html)) and explain the role of the n_layers parameter.
- Compare the kNN neighborhoods with the CellCharter domains.
- Identify the genes that drive the differences between the two.
