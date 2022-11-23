# Medical genomics course
In this course, you will learn the basics of medical genomics, with a special focus on cancer genomics, through **lectures**, **practicals**, and **projects**

<img src="https://github.com/nalcala/medical_genomics_course/blob/main/.wiki/Slide_genomics_v3.png" width="800">

**Fig 1. Schematic of computational analyses used in the Rare Cancers Genomics Initiative**

# What you'll learn
- medical genomic concepts 
- knowledge of resources (references, databases, workflow repositories)
- sequencing techniques

# Prerequisites
- basics of molecular biology
- basics of next-generation sequencing and chip sequencing
- R scripting
- basics of programming

# Course organization
[**Introduction**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_Lecture0_introduction_9Nov2022.pdf): course objectives and organization
## Lectures
1. [**Genomics**](https://github.com/IARCbioinfo/medical_genomics_course/blob/4b2c42987501ad5e6117462526eaf376c8d643b1/medical_genomics_lecture_1.pdf): germline and somatic variation (SNVs, indels, structural variants, mutational signatures, cf DNA), resources (genome references, annotation, databases), sequencing strategies (whole-genome sequencing, whole-exome sequencing, arrays)
2. [**Transcriptomics, multi-omics and beyond**](https://github.com/IARCbioinfo/medical_genomics_course/blob/3d1aeeb836911b9efd343af7071b44256afbb28c/Medical_Genomics_Lecture2_RNAseq_alcalan_16Nov2022.pdf): heterogeneity and microenvironment, resources (tissue expression reference databases), sequencing strategies (bulk, single-cell), deconvolution, multi-omic integration, deep learning and integration with image analysis
3. [**Epigenomics**](https://github.com/IARCbioinfo/medical_genomics_course/blob/12bcd67dfd8ffb8a9459774192c2bb743b9de4ef/Medical_Genomics_Lecture3_Epigenetics_23Nov2022.pdf): chromatin and histone modification, resources (annotations and databases for tissue-specific profiles), ATAC-seq, bisulfite sequencing, methylation arrays, methylation quantification, peak calling, differentially methylated positions and regions, deconvolution and identification of cell types, inference of environmental risk factors
4. **Metabolomics**: Overview of metabolome and biomarkers, mass-spectrometry, metabolomics data processing and analysis, metabolite identification and metabolic pathway analysis, resources (databases, workflow repositories)

**Bonus**: [Cancer ecology and evolution lecture for the "Precision medicine in oncology" Master 2 from Lyon 1 University](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Alcala_omics30_2022_Cancer_EcoEvo.pdf)

## Practicals
- [TP1: Developing and deploying an open-source medical genomic bioinformatic workflow](https://github.com/nalcala/medical_genomics_course/wiki/Practical-1)
- [TP2: Performing a multi-omic analysis of cancer data with R](https://github.com/nalcala/medical_genomics_course/wiki/Practical-2)

## Projects
Several projects will be proposed to process (bioinformatic workflow development) and analyze cancer data, related to the interests of researchers of the International Agency for Research on Cancer - WHO. Students will work in small groups (~3-4 people). Weekly meetings (in person or remotely) will take place with the supervisor. 

The **code** used to perform the analyses will be annotated and given to the supervisor (e.g., R code for projects 1, 2, and 4, nextflow code for project 3). A **final project restitution** and debriefing will be held at the end of the module (January the 18th at 10 am), consisting of **10 min presentations** by each group. **Grades** will be given to each group averaging:
- a **project grade** given by the supervisor, accounting for 50% of the final grade. It is based on the supervisor's assessment of how students addressed the project and related issues (focusing on the process rather than the end results).
- a **presentation grade** given by all supervisors, accounting for 50% of the final grade. It is based on the results from the project and the students' ability to clearly communicate them

Projects are the following:
- [Project 1: Identifying tumor evolutionary trajectories from genomic data](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-1)
- [Project 2: Build a "sarcoma index" and assess its clinical relevance using RNA-seq data](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-2)
- [Project 3: Compare the transcriptomic profiles of adult and pediatric sarcomas using RNA-seq data](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-3)
- [Project 4: Implement a bioinformatic workflow to detect viral infections in tumors](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-4)
- [Project 5: Characterizing malignant pleural mesothelioma at the single-cell resolution](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-5)
- [Project 6: Machine learning for metabolomics](https://github.com/adam-amara/Metabolomics-tutorial)

# Resources

## Domain-Specific programming Languages for bioinformatic workflows
- [nextflow](https://www.nextflow.io/)
- [snakemake](https://snakemake.readthedocs.io/en/v4.5.0/#)
- [wdl](https://openwdl.org/)
## Tools and Workflows
- [GATK Best practices](https://gatk.broadinstitute.org/hc/en-us/articles/360035894751)
- nextflow: [nf-core](https://nf-co.re/), [IARCbioinfo](https://github.com/IARCbioinfo/IARC-nf)
- snakemake: [snakemake-workflows](https://github.com/snakemake-workflows/docs)
- wdl: [GATK](https://github.com/gatk-workflows)
- jupyter notebook: [jupyter](https://jupyter.org)
- binder [binder](https://mybinder.org)
## Cancer genomics
- [TCGA](https://www.cancer.gov/about-nci/organization/ccg/research/structural-genomics/tcga)
- [Rare cancers genomics initiative](http://rarecancersgenomics.com/)