# Project 2a: Exploring NicheFormer on Pleural Mesothelioma scRNA-seq & Spatial Data

## What is NicheFormer?

NicheFormer is a deep learning foundation model designed to extract how the local microenvironment (“niche”) shapes cellular gene expression.
It integrates single-cell and spatial transcriptomics to model: neighborhood composition, spatial structure, cell–cell interactions, context-driven gene programs. See the corresponding article: https://www.nature.com/articles/s41592-025-02814-z

Unlike classical communication tools, it learns continuous niche embeddings, enabling predictions, comparisons, and simulations.

This project asks you to explore what NicheFormer can reveal about PM samples.

## Your Task: Explore and Demonstrate What NicheFormer Can Do

You will be given matched PM scRNA-seq and Visium spatial data.
Your objective is to demonstrate the capabilities of NicheFormer using this data.

You are encouraged to explore any of the following (choose freely):

### Spatial niche inference

Identify niche embeddings for tumor, immune, and stromal regions.

Compare niche structure across histological regions of the tumor.

### Cell–cell communication

Use NicheFormer’s embeddings to highlight interaction patterns.
(You can compare to CellChat, Squidpy, etc., but this is optional.)

## What You Will Deliver

You will deliver a short presentation and reproducible code showing:

- what NicheFormer was able to learn from the PM sample,

- example visualizations of niche embeddings and spatial patterns,

- one or more biological insights relevant to PM microenvironments,

- optional comparisons with alternative methods.

The goal is to show the power and limitations of the method when applied to real tumor data.

## Data Provided

You will receive:

Single-cell RNA-seq (scRNA-seq): fully processed and annotated AnnData object, contains tumor, stromal, and immune cells

Spatial transcriptomics (Visium): processed Visium AnnData

