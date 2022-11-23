# **Project 5: Characterizing malignant pleural mesothelioma at the single-cell resolution**

## **Background**
Malignant pleural mesothelioma (MPM) is a deadly disease, with a median survival lesser than a year, and with limited therapeutic options. We recently showed ([Mangiante, Alcala, Sexton-Oates, Di Genova *et al*. Nature Genetics In press](https://www.biorxiv.org/content/10.1101/2021.09.27.461908v1)) that MPM tumors specialize into different ecological strategies by which the tumors interact with their microenvironment, as a response to inflammation, immune predation or hypoxic pressures. Nevertheless, the exact mechanisms by which these interactions occur remain elusive. We thus recently expanded the project to include singe-cell RNA-seq data, which will allow to characterize tumor phenotypes and their microenvironment at maximal resolution.

<p align="center">
<img src="https://www.biorxiv.org/content/biorxiv/early/2021/09/29/2021.09.27.461908/F1.large.jpg?width=800&height=600&carousel=1" width="500">
</p>


## **Data**
- Cell expression matrix from a MPM patient

## **Requirements**
- R or python programming

## **Steps**
1. download the data (provided by us)
2. perform QC
3. cluster cells
4. assign labels (in particular to immune cells)
5. find signature genes for each cluster

## **Expected difficulties**

**Tips**:
- look at the seurat tutorial

## Resources
- [seurat documentation](https://satijalab.org/seurat/)
- [bioconductor orchestrating single-cell analyses](https://bioconductor.org/books/release/OSCA/)