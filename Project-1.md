# **Project 1: Building a transcriptomic map of small intestine neuroendocrine tumors**

## **Background**
The [panNENomics](http://rarecancersgenomics.com/pannenomics/) project aims to unveil the molecular pathways underlying the development of the understudied neuroendocrine neoplasms (NENs) from all body sites. Although we have recently integrated all transcriptomic studies of lung NENs ([Gabriel, Mathian *et al*. *Gigascience*, 2020](https://academic.oup.com/gigascience/article/9/11/giaa112/5943495)), a comprehensive molecular map spanning NENs from all body sites, including gastro-intestinal NENs ([Alvarez *et al*. Nat Genet 2018](https://www.nature.com/articles/s41588-018-0138-4)) has yet to be generated. 

## **Data**
- RNA-seq for 81 small intestine neuroendocrine tumors (GEO identifier GSE98894, available at https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP107025&o=acc_s%3Aa)
- RNA-seq for 28 normal enteroendocrine cells (GEO identifier GSE146799, available at https://www.ncbi.nlm.nih.gov/sra?term=SRP252411)

## **Requirements**
Light understanding of the two practicals:
- Q1 of practical 1 (launching a nextflow pipeline)
- analysing data with PCA and UMAP

## **Steps**
1. download and convert to fastq (see fasterq-dump from the SRAtoolkit; https://github.com/ncbi/sra-tools/wiki/HowTo:-fasterq-dump)
2. process the data with pipelines from the github IARCbioinfo platform to ensure smooth integration with the other data
- download the genome reference GRCh38_gencode_v33_CTAT_lib_Apr062020.plug-n-play (https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/)
- run [IARCbioinfo/RNAseq-nf](https://github.com/IARCbioinfo/RNAseq-nf), adapting the parameters in file [Documents_Project1/params-1-RNAseq-nf.yml](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Documents_Project1/params-1-RNAseq-nf.yml) and the input file [Documents_Project1/input_RNAseq-nf-batch1.tsv](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Documents_Project1/input_RNAseq-nf-batch1.tsv), and using the bed file at [Documents_Project1/hg38_Gencode_V33.bed](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Documents_Project1/hg38_Gencode_V33.bed)
- run [IARCbioinfo/BQSR-nf](https://github.com/IARCbioinfo/BQSR-nf) on the resulting BAM files, adapting the parameters in file [Documents_Project1/params-2-abra-nf.yml](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Documents_Project1/params-2-abra-nf.yml) and using the bed file at [Documents_Project1/hg38_Gencode_V33_merged.bed](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Documents_Project1/hg38_Gencode_V33_merged.bed)
- run [IARCbioinfo/abra-nf](https://github.com/IARCbioinfo/abra-nf) on the bam files from BQSR-nf to obtain the final alignments
- run [IARCbioinfo/RNAseq-transcript-nf](https://github.com/IARCbioinfo/RNAseq-transcript-nf) to obtain gene and transcript quantifications
3. perform unsupervised analyses with R (dimensionality reduction with PCA and UMAP, clustering)

## **Expected difficulties**
Storage (100+ RNA-seq ~1Tb) and computation (STAR requires 40-50Gb RAM, HPC Required).
- downloading and processing by small batches necessary, prioritizing primary tumors
- adapt memory and cpu specifications to the cluster
- might be better to explore the processed given as supplement of the dataset during the run