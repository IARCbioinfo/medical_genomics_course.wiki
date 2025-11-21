# Project 2: Exploring NicheFormer and scGPT on Pleural Mesothelioma scRNA-seq & Spatial Data

## What is NicheFormer?

NicheFormer is a deep learning foundation model designed to extract how the local microenvironment (“niche”) shapes cellular gene expression.
It integrates single-cell and spatial transcriptomics to model: neighborhood composition, spatial structure, cell–cell interactions, context-driven gene programs. See the corresponding article: https://www.nature.com/articles/s41592-025-02814-z

Unlike classical communication tools, it learns continuous niche embeddings, enabling predictions, comparisons, and simulations.

This project asks you to explore what NicheFormer can reveal about PM samples.

You can explore any of the following possible analyses (choose freely):

### Spatial niche inference

Identify niche embeddings for tumor, immune, and stromal regions.

Compare niche structure across histological regions of the tumor.

### Cell–cell communication

Use NicheFormer’s embeddings to highlight interaction patterns.
(You can compare to CellChat, Squidpy, etc., but this is optional.)

## What is scGPT?

scGPT is a foundation model for single-cell biology—trained similarly to ChatGPT, but on billions of gene–cell observations.
It learns universal embeddings for genes and cells, enabling powerful generalization across datasets, tissues, and species. See the corresponding article: https://www.nature.com/articles/s41592-024-02201-0

You can explore any of the following possible analyses (choose freely):

### Embeddings & Cell State Representation

Generate scGPT-derived cell embeddings

Visualize clusters in UMAP

Compare scGPT embeddings to standard PCA/SCANPY embeddings

### Gene Expression Modeling

Use scGPT to predict missing genes in low-coverage or FFPE data

Perform denoising and compare before/after on spatial spots

### Perturbation & “What-If” Predictions

Simulate gene knockouts (e.g., VEGFA, TGFB1, CXCL8)

Predict transcriptomic consequences for tumor vs immune cells

### Annotation & Reference Mapping

Map cells to known references using scGPT embeddings

Evaluate annotation performance on tumor and immune populations

## Your Task: Explore and Demonstrate What NicheFormer and scGPT Can Do

You will be given matched PM scRNA-seq and Visium spatial data.
Your objective is to demonstrate the capabilities of either models using this data.

## What You Will Deliver

You will deliver a short presentation and reproducible code showing:

- what your chosen method was able to learn from the PM sample,

- example visualizations of chosen analyses,

- one or more biological insights relevant to PM microenvironments,

- optional comparisons with alternative methods.

The goal is to show the power and limitations of your chosen method when applied to real tumor data.

## Data Provided

You will receive:

Single-cell RNA-seq (scRNA-seq): fully processed and annotated AnnData object, contains tumor, stromal, and immune cells

Spatial transcriptomics (Visium): processed Visium AnnData

