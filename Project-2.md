# **Project 2: Building a methylation map and multi-omic map for lung cancer**

## **Background**

<img src="http://rarecancersgenomics.com/wp-content/uploads/2019/08/lungNENomics.png" width="800">

The [lungNENomics](http://rarecancersgenomics.com/lungnenomics/) project aims to characterize lung neuroendocrine neoplasms (LNENs), in particular by generating tumor maps that summarize the diverse molecular profiles of lung cancers. Although we recently generated such a map for LNENs based on transcriptomic data ([Gabriel, Mathian *et al*. *Gigascience*, 2020](https://academic.oup.com/gigascience/article/9/11/giaa112/5943495)), the relationship between these rare cancers and more common lung cancers (adenocarcinoma, squamous cell carcinoma) is still mysterious, and other molecular data types that are also informative about molecular groups-in particular epigenomic data-need to be included.

## **Data**
- raw read counts of gene transcriptomes (RNA-seq) for 240 LNENs (pulmonary carcinoids, large cell neuroendocrine carcinoma, small cell lung cancer), ~500 adenocarcinoma, and ~500 squamous cell carcinoma
- beta-values of 450K and methylomes (EPIC 850K methylation arrays) for ~80 LNENs (pulmonary carcinoids and large cell neuroendocrine carcinoma), ~500 adenocarcinoma, and ~400 squamous cell carcinoma

## **Requirements**
Light understanding of the two practicals:
- understanding of basics of epigenetics and methylation (course 4)
- good understanding of practical 2 (MOFA and UMAP)

## **Steps**
1. download the gene expression matrices and methylation beta-values matrices (https://drive.google.com/drive/folders/1G30efXkRtpgZ44arCLxllYClGxZwATXw?usp=sharing)
2. create the multi-omic dataset, separating methylation probes in gene body, promoter regions, and enhancers, into different views (see the array annotation packages [IlluminaHumanMethylationEPICmanifest](http://bioconductor.org/packages/release/data/annotation/html/IlluminaHumanMethylationEPICmanifest.html) and [IlluminaHumanMethylation450kmanifest](http://bioconductor.org/packages/release/data/annotation/html/IlluminaHumanMethylation450kmanifest.html))
3. pre-process the data (variance normalization of RNA-seq read counts, M-values computation, variance filtering of features) 
4. run MOFA2 
5. analyse the results (UMAP, clustering)
6. compare with clinical data

## **Expected difficulties**
Needs large memory for preprocessing (for methylation alone, ~1Gb RAM/100 samples, might crash on a simple desktop)

**Tips**:
- if necessary, process data in smaller batches
- use a large-memory computer

## Resources
- [Practical 2](https://github.com/nalcala/medical_genomics_course/wiki/Practical-2)
- [Nextjournal entry](https://nextjournal.com/rarecancersgenomics/a-molecular-map-of-lung-neuroendocrine-neoplasms/) with the entire R code used in Gabriel, Mathian et al. Gigascience 2020
- [MOFA2 documentation and tutorials](https://biofam.github.io/MOFA2/)
- [StringTie](http://ccb.jhu.edu/software/stringtie/index.shtml), which was used to compute the read counts
- [the methylation pre-processing R script](https://github.com/IARCbioinfo/Methylation_analysis_scripts) that was used to process the array data