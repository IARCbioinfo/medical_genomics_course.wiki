**Project 1: Building a transcriptomic map of small intestine neuroendocrine tumors**

- **Background**: the [panNENomics](http://rarecancersgenomics.com/pannenomics/) project aims to unveil the molecular pathways underlying the development of the understudied neuroendocrine neoplasms from all body sites.

- **Data**: (GEO GSE146799 and GSE98894, https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP107025&o=acc_s%3Aa)
- **Requirements**: light understanding of the two practicals (launching nextflow pipeline, analysing data with PCA and UMAP)
- **Steps**: processing the data with pipelines from the github IARCbioinfo platform; performing unsupervised analyses (projection, visualization, clustering); If enough time, analyzing results (link with Clinical data)
- **Expected difficulties**: storage (81 SI-NETs ~270Gb) and computation (STAR requires 40-50Gb RAM, HPC Required); might be better to explore the counts given as supplement in parallel