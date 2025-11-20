# Practical 1: Integrative Single-Cell and Spatial Transcriptomics of Pleural Mesothelioma

## Introduction: Pleural Mesothelioma

Pleural mesothelioma (PM) is a rare, aggressive tumor of the pleural lining, most often associated with asbestos exposure. PM is composed of complex and heterogeneous cell populations, including malignant mesothelial cells, diverse immune infiltrates, and stromal components. Its histological subtypes (epithelioid, sarcomatoid, biphasic) differ strongly in biology and prognosis, however they only explain a portion of inter-patient heterogeneity (Mangiante et al., _Nature Genetics_ 2023). It is therefore important to go beyond histology, and study the microenvironment as well as tumor cell ploidy to more accurately diagnose and potentially offer more effective therapies for patients.  

By integrating scRNA-seq and Visium data, we obtain a powerful framework to study both cellular heterogeneity and spatial context, which is crucial in PM given its marked heterogeneity and microenvironment-driven biology.

## Summary of analyses you will perform

### Single-Cell Transcriptomics Analysis

Load and inspect AnnData objects

Perform Clustering, Vizualisation, and Annotation

### Spatial Transcriptomics Analysis

Load Visium data and visualize expression on the tissue section

Perform domain identification, deconvolution, and cell-cell interaction inference

Link spatial domains to underlying cell-type compositions

Interpret tumor microenvironment structure in PM

## Data Provided

You can access:

- data in \data\Training-MG\files\data\Practical1
- scripts (Jupyter notebooks) in \data\Training-MG\files\scripts\Practical1\2025
- JupyterLab via Inuvika
