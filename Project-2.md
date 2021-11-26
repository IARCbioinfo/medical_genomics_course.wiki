# **Project 2: Building a methylation map of rare lung cancers**

## **Background**

<img src="http://rarecancersgenomics.com/wp-content/uploads/2019/08/lungNENomics.png" width="800">

The [lungNENomics](http://rarecancersgenomics.com/lungnenomics/) project aims to characterize lung neuroendocrine neoplasms (LNENs), in particular by generating tumor maps that summarize the diverse molecular profiles within lung cancer types. Although we recently generated such a map for LNENs based on transcriptomic data ([Gabriel, Mathian *et al*. *Gigascience*, 2020](https://academic.oup.com/gigascience/article/9/11/giaa112/5943495)), other molecular data types that are also informative about molecular groups, in particular epigenomic data, need to be included.

In this project, students will process LNEN DNA methylation array data, perform consensus clustering, and create a tumour map that identifies groups of tumours with similar DNA methylation profile. This project will be entirely performed in R.

## **Data**
- IDAT files (raw DNA methylation data) from 76 LNEN tumours profiled with the Illumina HumanMethylationEPIC DNA methylation array
- Sample characteristics file for 76 tumours with technical and clinical data

## **Requirements**
- Understanding of basics of epigenetics and methylation (course 4)
- Understanding of practical 2 (MOFA and UMAP)

## **Steps**
1. Download the IDAT files and sample characteristics file

2. Perform processing and quality control of data to generate methylation matrices for analysis following the workflow [available here](https://github.com/IARCbioinfo/Methylation_analysis_scripts)

3. Create the dataset for consensus clustering and UMAP by a) separating methylation probes into gene body, promoter, and enhancer regions, b) selecting the 5,000 most variable sites in each (using the array annotation package: IlluminaHumanMethylationEPICmanifest), and c) combining into a single dataset
`# Load the beta and m-tables, and the annotation file as a dataframe`
`# Bind the beta table to the annotation file and separate it into three data frames: beta_pro, beta_enh, and beta_bod`
`# Promoter probes are defined as ann$Regulatory_Feature_Group == "Promoter_Associated"`
`# Enhancer probes are defined as ann$Phantom5_Enhancers != ""`
`# Gene body probes are defined as grepl("Body|Exon", ann$UCSC_RefGene_Group)`
`# Probes which fall into multiple categories must be labelled in this preference order: promoter then enhancer then gene body`
`# Remove probes from the three tables for which the absolute beta difference is < 0.1 across the samples to create three new data frames beta_pro.filt, beta_enh.filt, and beta_bod.filt`
`# Create three m-tables: m_pro.filt, m_enh.filt, and m_bod.filt which match the corresponding beta tables`


3. Perform consensus clustering using R package ConsensusClusterPlus

4. Create tumour maps with UMAP (R package umap) coloring tumour samples by different features of interest including consensus cluster groups

## **Expected difficulties**
Needs large memory for preprocessing (for methylation alone, ~1Gb RAM/100 samples, might crash on a simple desktop)


## Resources
- [Methylation pre-processing R script](https://github.com/IARCbioinfo/Methylation_analysis_scripts) 
- [ConsensusClusterPlus](https://bioconductor.org/packages/release/bioc/vignettes/ConsensusClusterPlus/inst/doc/ConsensusClusterPlus.pdf) tutorial 