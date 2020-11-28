# **Project 4: Testing deconvolution methods**

## **Background**

Bulk RNA-seq data is a mixture of cells of multiple types (normal tissue, tumor clones, stroma), and accurate analyses require quantifying and characterizing this heterogeneity. We have shown that this heterogeneity has particularly important clinical impacts in rare thoracic cancers of the lung ([Alcala, Leblay, Gabriel et al. Nature Communications 2019](https://www.nature.com/articles/s41467-019-11276-9)) and the pleura ([Alcala, Mangiante et al. Ebiomedicine 2019](https://www.thelancet.com/journals/ebiom/article/PIIS2352-3964(19)30601-2/fulltext)), but numerous aspects of this heterogeneity remain to be explored.

The goal of this project is to explore multiple deconvolution techniques on both RNA-seq and methylation data. You will choose several methods among:
### supervised techniques
#### For RNA-seq
- DeconvSeq ([manuscript](https://academic.oup.com/bioinformatics/article-abstract/35/24/5095/5506629?redirectedFrom=fulltext), [package](https://github.com/rosedu1/deconvSeq))
- DeconRNASeq ([manuscript](https://academic.oup.com/bioinformatics/article/29/8/1083/229442), [package](https://www.bioconductor.org/packages/release/bioc/html/DeconRNASeq.html))
- CellMix ([manuscript](https://academic.oup.com/bioinformatics/article/29/17/2211/240782), [package](http://web.cbio.uct.ac.za/~renaud/CRAN/web/CellMix/))
- MuSic ([manuscript](https://www.nature.com/articles/s41467-018-08023-x), [package](https://github.com/xuranw/MuSiC))

#### For methylation arrays
- EpiDISH ([manuscript](https://www.nature.com/articles/s41592-018-0213-x), [package](https://www.bioconductor.org/packages/release/bioc/html/EpiDISH.html))

#### For both
- DIABLO ([manuscript](https://academic.oup.com/bioinformatics/article-abstract/35/17/3055/5292387?redirectedFrom=fulltext), [package](http://mixomics.org/mixdiablo/))

### unsupervised techniques
#### For RNA-seq
- independent component analysis (ICA) with deconica ([package](https://urszulaczerwinska.github.io/DeconICA/)) and fastICA ([package](https://cran.r-project.org/web/packages/fastICA/index.html))

#### For methylation arrays
- RefFreeEWAS ([manuscript](https://academic.oup.com/bioinformatics/article/30/10/1431/266465), [package](https://cran.r-project.org/web/packages/RefFreeEWAS/index.html))
- medepir ([package](https://bcm-uga.github.io/medepir/index.html))
- DecompPipeline ([package](https://github.com/CompEpigen/DecompPipeline)), MeDeCom ([manuscript](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-017-1182-6), [package](https://github.com/lutsik/MeDeCom)), and FactorViz ([package](https://github.com/CompEpigen/FactorViz)), described in a protocol paper ([manuscript](https://www.nature.com/articles/s41596-020-0369-6))

#### For any
- Decoder ([manuscript](https://www.nature.com/articles/s41467-019-12517-7), [package](https://github.com/laurapeng/decoder))

#### For both
- intNMF ([manuscript](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0176278), [package](https://cran.r-project.org/web/packages/IntNMF/index.html))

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
- Papers describing deconvolution methods guidelines/benchmarks: [1](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-019-3307-2)
- [Practical 2](https://github.com/nalcala/medical_genomics_course/wiki/Practical-2)
- [StringTie](http://ccb.jhu.edu/software/stringtie/index.shtml), which was used to compute the read counts
- [the methylation pre-processing R script](https://github.com/IARCbioinfo/Methylation_analysis_scripts) that was used to process the array data
