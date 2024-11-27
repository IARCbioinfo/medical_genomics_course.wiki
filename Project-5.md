# **Project 5: Predict cell types in bulk RNA-seq from single-cell RNAseq reference**

## **Background**
Single-cell data provides an in depth estimate of the cell composition of tumor tissues. Nevertheless, the complexity and price of such data prevents the large scale analysis of such data. On the other hand, bulk RNA-seq is relatively cheap and data for thousands of tumors, including rare tumors, are available. 

Deconvolution methods allow to leverage the few single-cell datasets available to infer the composition of bulk RNA-seq data. The project consists in setting up a pipeline to systematically perform deconvolution on bulk sequencing data using the omnideconv R package that allows to easily run multiple deconvolution methods. You will run the pipeline on malignant pleural mesothelioma samples from the MESOMICs project (see [Mangiante et al. Nat Genet 2023](https://www.nature.com/articles/s41588-023-01321-1) and its short [research briefing](https://www.nature.com/articles/s41588-023-01322-0)), a rare and deadly disease arising in the linings of the lungs. The MESOMICS project revealed that mesothelioma can be decomposed into three archetypes that seem to experience vastly different microenvironments. Nevertheless, these analyses relied on first-generation deconvolution methods based on sorted cells unspecific to mesothelioma; using next-generation deconvolution methods such as omnideconv will allow a much more precise assessment of the internal composition of mesothelioma.

![image](https://github.com/user-attachments/assets/99dd9464-26cf-420d-8d84-e98a2a5da109)

**Fig. 1 | Multi-omic analyses reveal three molecular archetypes of malignant pleural mesothelioma with different tumor microenvironments**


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