# **Project 2:  Call allele-specific copy number variants from single-cell data**

## **Background**
Copy number alterations, where a whole segment of chromosome is duplicated are deleted, form one of the main types of genomic instability responsible for carcinogenesis. Although CNV detection was traditionally performed on whole-genome sequencing data, CNV calling methods for single-cell and spatial transcriptomic data provide a cell-level resolution of CNVs, allowing to identify tumor subclones and their genealogy and reconstruct spatial patterns of DNA damage. Among these methods, novel methods allow to perform allele-specific calls, providing information about maternal and paternal chromosome copies and precise copy number states.

In this project, you will apply a newly developed method (Xclone, https://github.com/single-cell-genetics/XClone) on malignant pleural mesothelioma single-cell data obtain in the context of the MESOMICS project (https://rarecancersgenomics.com/mesomics/). Mesothelioma is a rare and deadly disease often triggered by copy number alterations affecting key genes (see [Mangiante et al. Nat Genet 2023](https://www.nature.com/articles/s41588-023-01321-1) and its short [research briefing](https://www.nature.com/articles/s41588-023-01322-0)).

![image](https://github.com/single-cell-genetics/XClone/blob/master/docs/image/XClone_overview_150dpi.png)

**Fig. 1 | The XClone pipeline.** From https://xclone-cnv.readthedocs.io/en/latest/about.html 

## **Data**
- single cell alignment data (bam file) and annotated 

## **Requirements**
- bash and python scripting

## **Steps**
1. Download the software and all dependencies
2. Run software on test dataset
3. Check relevant parameters
4. Run on mesothelioma sample
5. Interpret the results

## **Expected difficulties**
- handling genomic data

## Resources
- see software documentation https://xclone-cnv.readthedocs.io/en/latest/# 