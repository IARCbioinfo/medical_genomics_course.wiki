# Project 1: Investigating tumor phenotypes

## Overview
This project asks whether tumors are mostly made of generalist or specialist cancer cells. It links the ecological idea of habitat specialization with single-cell and spatial transcriptomics. You will work on **breast** and **liver** tumor samples.

## Background

### Tumors face trade-offs between tasks
To grow and survive, tumors carry out several tasks, such as cell division, producing energy and biomass, making lipids, dealing with the immune system, and invading surrounding tissue. A cell cannot be best at all of these at once. For example, the gene programs that make a cell divide fast are not the ones that make it good at invading. Hausser et al. (2019) showed that this trade-off shapes tumor gene expression. When tumors are plotted by their expression profiles, they fill a simple shape (a triangle, a tetrahedron, and so on). Each corner of the shape is an **archetype**: the expression profile of a tumor that is best at one task. Each archetype is labeled with its task by finding the gene sets that are most strongly expressed in tumors near that corner.

<img width="1000" height="900" alt="image" src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41568-020-0241-6/MediaObjects/41568_2020_241_Fig1_HTML.png" />

**Fig. 1 | Evolutionary trade-offs constrain optimal traits (gene expression, morphology) to the geometry of polyhedra.** From [Hausser and Alon Nat Rev Can 2020](https://www.nature.com/articles/s41568-020-0241-6).


### Generalist and specialist cells
Ecology uses the same idea. A specialist species is very well suited to one habitat. A generalist does reasonably well in several habitats.

- A **specialist** cancer cell is close to one archetype. It strongly expresses the genes for one task (for example cell division) and expresses the genes for the other tasks weakly.
- A **generalist** cancer cell sits near the center of the shape. It expresses several task programs at moderate levels and trades peak performance at any one task for doing several reasonably well.

The spatial scale of observations--the cell, a Visium spot, or a whole tumor--is critical for the interpretation and the identification of task specialization. A Visium spot (about 55 µm across) averages several cells. A spot made of neighboring cells that each specialize in a different task can therefore look generalist even if none of its cells are generalists. Comparing single-cell data with spatial data from the same tumors is how you tell these two situations apart.

### Archetype scores
An **archetype score** measures how strongly a cell or spot expresses the gene program of one archetype. Each archetype has a list of genes (the genes in the gene sets enriched near that archetype). Score each cell or spot for each list with a gene-set scoring method, for example the mean z-score of the genes in the list, or Seurat's `AddModuleScore`. Then scale each score to the range 0 to 1 so that archetypes can be compared. The result is one score per archetype for every cell or spot:
- a cell with one high score and low scores for the others is a specialist
- a cell with similar, intermediate scores is a generalist.

In this project you will compute archetype scores across a large cohort of tumor sections from Mo et al. (*Nature*, 2024): [Mo, CK., et al.](https://www.nature.com/articles/s41586-024-08087-4)

<img width="1600" height="500" alt="image" src="https://github.com/user-attachments/assets/bb3e52a7-4ad2-4bbf-93f2-d3c41ec76908" />

**Fig. 2 | Overview of the snRNA-seq data and their cell type composition, matched to the Visium spatial transcriptomics data (n=48).** From [Mo, CK., et al.](https://www.nature.com/articles/s41586-024-08087-4).

## Data
- **Single-cell and spatial transcriptomics** from Mo et al. are on osiris in `/data/Training-MG/files/data/HTAN`. The single-cell data (`single cell/`) are mostly single-nucleus RNA-seq (snRNA-seq). In this project, "cell" also refers to a nucleus. Visium data are in `spatial/breast/` and `spatial/liver/`. The metadata file is `spatial/metadata.tsv`. Data source: https://humantumoratlas.org/publications/hta12_2024_nature_chia-kuei-mo?tab=scrna-seq
- **Archetype gene sets** describing which gene sets are highly expressed in which archetype are on osiris in `/data/Training-MG/files/data/Project1/HausserEtAl2019_SI1_41467_2019_13195_MOESM4_ESM.xlsx`. This is Supplementary Data 1 from Hausser J, Szekely P, Bar N, et al. *Tumor diversity and the trade-off between universal cancer tasks.* Nat Commun 10, 5423 (2019). https://doi.org/10.1038/s41467-019-13195-1

## Objectives
1. Compute archetype scores for single-cell and spatial data.
2. Normalize and compare the scores to measure how specialized the tumor cells are.
3. Measure the spatial heterogeneity of each archetype.

## Steps
1. **Select samples.** Work on the breast and liver samples. Use `spatial/metadata.tsv` to check each sample's organ and diagnosis.
2. **Load the data.** Load the Visium sections and the matching single-cell samples (snRNA-seq, `.rds` Seurat objects). Find the cell type annotation and keep the tumor cells for the single-cell analysis.
3. **Build the archetype gene lists.** Open the Hausser et al. 2019 table and use the sheets for your cancer types: `BRCA breast (metabric)` (4 archetypes) and `LIHC liver` (5 archetypes). Each row is an MSigDB gene set enriched near one archetype (`archetype #`). The table also gives its p-value and the difference in expression between tumors near that archetype and the others (`Median Difference`).
   - All listed gene sets are already significant. Rank the gene sets of each archetype by `Median Difference` and keep the top ones (for example the top 10 to 20).
   - Look at the top gene sets and name the task of each archetype (for example cell division, or immune interaction). Compare your names with the paper.
   - Find the genes in each gene set. You can use the `msigdbr` R package or download the gene sets from https://www.gsea-msigdb.org. The table uses older MSigDB names written with spaces (for example `REACTOME UNWINDING OF DNA` is `REACTOME_UNWINDING_OF_DNA`). Some Gene Ontology sets have been renamed since, so report how many gene sets you could match.
   - Combine the genes of the selected gene sets into one list per archetype. Decide what to do with genes that belong to more than one archetype, and justify your choice.
4. **Score cells and spots.** Compute one score per archetype for each tumor cell and each Visium spot.
5. **Normalize.** Scale each score between 0 and 1. State whether you scale within each sample or across all samples.
6. **Measure specialization.** Choose a measure of specialization, for example the gap between the highest score and the next one, or the entropy of the normalized scores. Compare the distributions between cancer types and between single cells and spots.
7. **Map the scores.** Plot the archetype scores on the tissue sections. Measure spatial autocorrelation for each archetype (for example Moran's I).

## Questions to discuss
- Are tumor cells mostly generalists or specialists? Does the answer change between single cells and Visium spots, and why?
- The Hausser archetypes were defined from bulk tumor expression. What are the limits of applying them to single cells?
- Are archetypes spatially clustered or spread evenly across the tumor?

## Additional resources
- To learn about archetypes: Hausser J, Alon U. *Tumour heterogeneity and the evolutionary trade-offs of cancer.* Nat Rev Cancer 20, 247–257 (2020). https://www.nature.com/articles/s41568-020-0241-6
- Hausser et al. 2019 (above), for how the archetypes and their gene sets were defined.