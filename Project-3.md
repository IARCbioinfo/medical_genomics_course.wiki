# **Project 3: Compare the transcriptomic profiles of adult and pediatric sarcomas using RNA-seq data**

## **Background**

The [Sarkidomics](http://rarecancersgenomics.com/sarcomics/) project aims to characterize pediatric sarcomas, a very heterogeneous group of tumors that account for 10% of childhood cancers. Although sarcomas also occur in adults, they are much rarer (<3% of cancers) and present a different cell morphology than childhood cancers.

<p align="center">
<img src="https://nci-media.cancer.gov/pdq/media/images/776690.jpg" width="700"> 
</p>


In this project, students will use RNA-seq expression data of adult and pediatric sarcomas to compare their profiles.

## **Data**
- matrices of RNA expression from the treehouse childhood cancer genomics project from UC Santa Clara 
- clinical data for the same samples

## **Requirements**
- knowledge of multivariate analysis (PCA, UMAP)
- statistics (linear and non-linear regression)

## **Steps**
1. Download the matrices and link with clinical data [here](https://xenabrowser.net/datapages/?dataset=TumorCompendium_v11_PolyA_hugo_log2tpm_58581genes_2020-04-09.tsv&host=https%3A%2F%2Fxena.treehouse.gi.ucsc.edu%3A443) and [here](https://xenabrowser.net/datapages/?dataset=TreehousePEDv9_Ribodeplete_clinical_metadata.2019-03-25.tsv&host=https%3A%2F%2Fxena.treehouse.gi.ucsc.edu%3A443)

2. Perform a PCA and UMAP of the data (if necessary, install the umap and ade4 r packages)

3. Assess (quantify and test) the separation between adult and pediatric tumors, and between tumor types in adult and pediatric tumors


## **Expected difficulties**
The project is simple but has the typical difficulties of data exploration, among which
- avoiding overfitting or "double-dipping" when using the same data to generate hypotheses (e.g., find clusters) and test these hypotheses (e.g., find differentially expressed genes between clusters) => be stringent in the analyses
- interpretation and hypothesis generation requires some familiarity with the underlying biology (e.g., what are sarcoma tumor types in adults and children, do we expect a priori some of them to be closer molecularly) => do not hesitate to read about sarcomas and childhood cancers

## Resources
- The treehouse genomics project data [Tumor Compendium v11 Public PolyA (April 2020)](https://treehousegenomics.soe.ucsc.edu/public-data/#tumor_v11_polyA)
- [Information on pediatric sarcomas](https://www.cancer.gov/types/soft-tissue-sarcoma/patient/child-soft-tissue-treatment-pdq)
- [TCGA study on adult sarcoma genomics](https://www.cell.com/cell/fulltext/S0092-8674(17)31203-5) 