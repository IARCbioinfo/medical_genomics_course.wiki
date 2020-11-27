# **Project 4: Testing deconvolution methods**

## **Background**

Bulk RNA-seq data is a mixture of cells of multiple types (normal tissue, tumor clones, stroma), and accurate analyses require quantifying and characterizing this heterogeneity. We have shown that this heterogeneity has particularly important clinical impacts in rare thoracic cancers of the lung ([Alcala, Leblay, Gabriel et al. Nature Communications 2019](https://www.nature.com/articles/s41467-019-11276-9)) and the pleura ([Alcala, Mangiante et al. Ebiomedicine 2019](https://www.thelancet.com/journals/ebiom/article/PIIS2352-3964(19)30601-2/fulltext)), but numerous aspects of this heterogeneity remain to be explored.

## **Data**
- raw read counts of gene transcriptomes (RNA-seq) for 86 malignant pleural mesothelioma and 240 LNENs (pulmonary carcinoids, large cell neuroendocrine carcinoma, small cell lung cancer)
- beta-values of methylomes (450K or EPIC 850K methylation arrays) for ~80 LNENs (pulmonary carcinoids and large cell neuroendocrine carcinoma)

## **Requirements**
- understanding of tissue heterogeneity and RNA-seq (course 4)
- understanding of basics of epigenetics and methylation (course 4)
- R coding

## **Steps**
1. download gene expression matrices and methylation beta-values matrices (link to be given by supervisor)
2. create the multi-omic dataset, separating methylation probes in gene body, promoter regions, and enhancers, into different views (see the array annotation packages [IlluminaHumanMethylationEPICmanifest](http://bioconductor.org/packages/release/data/annotation/html/IlluminaHumanMethylationEPICmanifest.html) and [IlluminaHumanMethylation450kmanifest](http://bioconductor.org/packages/release/data/annotation/html/IlluminaHumanMethylation450kmanifest.html))
3. pre-process the data (variance normalization of RNA-seq read counts, M-values computation, variance filtering of features) 
4. run MOFA2 
5. analyse the results (UMAP, clustering)
6. compare with clinical data

## **Expected difficulties**
Understanding multiple statistical techniques

**Tips**:
- read carefully about the different techniques to understand their details

## Resources
- [Practical 2](https://github.com/nalcala/medical_genomics_course/wiki/Practical-2)
- [StringTie](http://ccb.jhu.edu/software/stringtie/index.shtml), which was used to compute the read counts
