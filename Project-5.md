# **Project 5: Predict cell types in bulk RNA-seq from single-cell RNAseq reference**

## **Background**
Single-cell data provides an in depth estimate of the cell composition of tumor tissues. Nevertheless, the complexity and price of such data prevents the large scale analysis of such data. On the other hand, bulk RNA-seq is relatively cheap and data for thousands of tumors, including rare tumors, are available. 

Deconvolution methods allow to leverage the few single-cell datasets to infer the composition of bulk RNA-seq data. The project consists in setting up a pipeline to systematically perform deconvolution on bulk sequencing data using multiple deconvolution methods.

## **Data**
- Bulk sequencing data from 200+ tumors
- Annotated Single-cell reference data from 5 mesothelioma

## **Requirements**
- R programming 

## **Steps**
1. Install omnideconv and all dependencies
2. load all data
3. Perform deconvolution
4. Visualise and analyse results
5. Clean script to be reusable

## Resources
- omnideconv documentation https://omnideconv.org/ 