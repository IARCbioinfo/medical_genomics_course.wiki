# **Project 5: Characterizing malignant pleural mesothelioma at the single-cell resolution**

## **Background**
Malignant pleural mesothelioma (MPM) is a deadly disease, with a median survival lesser than a year, and with limited therapeutic options. We recently showed ([Mangiante, Alcala, Sexton-Oates, Di Genova *et al*. Nature Genetics In press](https://www.biorxiv.org/content/10.1101/2021.09.27.461908v1)) that MPM tumors specialize into different ecological strategies by which the tumors interact with their microenvironment, as a response to inflammation, immune predation or hypoxic pressures. Nevertheless, the exact mechanisms by which these interactions occur remain elusive. We thus recently expanded the project to include single-cell RNA-seq data, which will allow to characterize tumor phenotypes and their microenvironment at maximal resolution.

<p align="center">
<img src="https://www.biorxiv.org/content/biorxiv/early/2021/09/29/2021.09.27.461908/F1.large.jpg?width=800&height=600&carousel=1" width="500">
</p>

Single cell sequencing is a fairly recent technology that allows the transcriptome of thousands of individual cells to be sequenced in one experiment. The advantage of this approach over bulk RNA-seq is the ability to detect the different cell types present in a sample (organs, healthy versus diseased tissues, immune cells, etc.) and to assess the differences in gene expression between them. For more info, look here (https://bioinfo-fr.net/single-cell-sequencing?hilite=single) & the video here (https://curie.fr/actualite/innovation/single-cell-la-biologie-change-dechelle)

In this project, you will try to identify the different populations of MPM tumor cells in a patient and highlight the various genes that play a role in tumor differentiation.

## **Data**
- Cell expression matrix from a MPM patient

## **Requirements**
- R programming

## **Steps**
The major steps of single-cell analysis are the following :
1. Download the cell expression matrix (provided by us)
2. Perform QC
3. Summarize data by dimension reduction
4. Cluster cells
5. Assign labels (in particular to immune cells)
6. Find signature genes for each cluster

## **Expected difficulties**
Performing a "good" QC to remove bad cells

Explore literature to find labels for each cluster

**Tips**:
- Look at the seurat tutorial (https://satijalab.org/seurat/articles/pbmc3k_tutorial.html)
- Try different QC to assess the changes in the clustering
- Separate clusters between you to save time when identifying them

## Resources
- [seurat documentation](https://satijalab.org/seurat/)
- [bioconductor orchestrating single-cell analyses](https://bioconductor.org/books/release/OSCA/)