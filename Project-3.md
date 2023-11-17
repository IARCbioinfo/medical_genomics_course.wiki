# **Project 3: Compute a small-cell neuroendocrine score to predict cancer aggressiveness across lung cancers**

## **Background**
Small cell lung cancer is a very aggressive type of lung cancer with stem cell characteristics. Transdifferentiation--the process of transformation from one cancer type to another--toward a small cell phenotype is known to be a major route to acquiring resistance to therapy. A study ([Balanis et al. Cancer Cell 2019](https://www.sciencedirect.com/science/article/pii/S153561081930296X); see graphical abstract below) has shown that tumors from other cancer types could undergo such transdifferentiation, and that the degree of small-cellness predicts important clinical characteristics such as survival. 

<img src="https://ars.els-cdn.com/content/image/1-s2.0-S153561081930296X-fx1.jpg" width=400pt>

The project aims to check whether some rare lung cancers also acquire such a small cell phenotype, by computing a transcriptomic small cell score to test whether tumors with high scores also exist in these tumor types, and test if it also correlates with survival and known molecular groups.

## **Data**
- weights of genes to compute stemness score (Varimax PCA Loadings from Table S1 of Balanis et al. 2019, https://ars.els-cdn.com/content/image/1-s2.0-S153561081930296X-mmc2.xlsx )
- transcriptomic data for neuroendocrine neoplasms (https://github.com/IARCbioinfo/DRMetrics/tree/NextJournalH/data)

## **Requirements**
Scripting in R

## **Steps**
- create a function to compute the stemness score of a tumor transcriptome
- apply the function to all neuroendocrine neoplasms
- compare the stemness (visualisations and statistical tests) across clinical () and molecular characteristics (molecular groups)

## **Expected difficulties**
- data interpretation

## Resources
- SCLC score paper https://www.sciencedirect.com/science/article/pii/S153561081930296X