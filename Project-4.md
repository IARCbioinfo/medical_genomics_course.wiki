# **Project 4: Testing deconvolution methods**

## **Background**

Bulk RNA-seq data is a mixture of cells of multiple types (normal tissue, tumor clones, stroma), and accurate analyses require quantifying and characterizing this heterogeneity. We have shown that this heterogeneity has particularly important clinical impacts in rare thoracic cancers of the lung ([Alcala, Leblay, Gabriel et al. Nature Communications 2019](https://www.nature.com/articles/s41467-019-11276-9)) and the pleura ([Alcala, Mangiante et al. Ebiomedicine 2019](https://www.thelancet.com/journals/ebiom/article/PIIS2352-3964(19)30601-2/fulltext)), but numerous aspects of this heterogeneity remain to be explored.

The goal of this project is to explore multiple deconvolution techniques on both RNA-seq and methylation data. Among them:
### supervised techniques
#### For RNA-seq
- DeconvSeq 
- DeconRNASeq
- MuSic
- CellMix
#### For methylation arrays
- EpiDISH
#### For both
- the DIABLO suite

### unsupervised techniques
#### For RNA-seq
- independent component analysis (ICA; deconica)
#### For methylation arrays
- NMF (RefFreeEWAS, medepir, MeDeCom, Decoder)

#### For both
- intNMF

## **Data**
- raw read counts of gene transcriptomes (RNA-seq) for 86 malignant pleural mesothelioma and 240 LNENs (pulmonary carcinoids, large cell neuroendocrine carcinoma, small cell lung cancer)
- beta-values of methylomes (450K or EPIC 850K methylation arrays) for ~80 LNENs (pulmonary carcinoids and large cell neuroendocrine carcinoma)

## **Requirements**
- understanding of tissue heterogeneity and RNA-seq (course 4)
- understanding of basics of epigenetics and methylation (course 4)
- R coding

## **Steps**
1. download gene expression matrices and methylation beta-values matrices (link to be given by supervisor)
2. install the different packages
3. analyse the results 
4. compare the results from the different techniques
5. compare with clinical data (e.g., survival, environmental exposure to tobacco)

## **Expected difficulties**
Understanding multiple statistical techniques

**Tips**:
- read carefully about the different techniques to understand their details (scientific manuscript, package documentation, AND vignette)
- split the different methods among the group members

## Resources
- [Practical 2](https://github.com/nalcala/medical_genomics_course/wiki/Practical-2)
- [StringTie](http://ccb.jhu.edu/software/stringtie/index.shtml), which was used to compute the read counts
- [the methylation pre-processing R script](https://github.com/IARCbioinfo/Methylation_analysis_scripts) that was used to process the array data
