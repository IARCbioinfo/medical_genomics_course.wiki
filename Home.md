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
[**Introduction**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_Lecture0_introduction_4Nov2020.pdf): course objectives and organization
## Lectures
1. [**Genomics**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_Lecture1_intro_genomics.pdf): germline and somatic variation (SNVs, indels, structural variants, mutational signatures, cf DNA), resources (genome references, annotation, databases), sequencing strategies (whole-genome sequencing, whole-exome sequencing, arrays)
2. [**Transcriptomics, multi-omics and beyond**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_Lecture2_RNAseq_alcalan_4Nov2020.pdf): heterogeneity and microenvironment, resources (tissue expression reference databases), sequencing strategies (bulk, single-cell), deconvolution, multi-omic integration, deep learning and integration with image analysis
3. [**Metabolomics** Part 1](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_Lecture3_Metabolomics_part1.pdf) and [Part 2](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_Lecture3_Metabolomics_part2-compressed.pdf): Overview of metabolome and biomarkers, mass-spectrometry, metabolomics data processing and analysis, metabolite identification and metabolic pathway analysis, resources (databases, workflow repositories)
4. [**Epigenomics**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_Lecture4_Epigenomics.pdf): chromatin and histone modification, resources (annotations and databases for tissue-specific profiles), ATAC-seq, bisulfite sequencing, methylation arrays, methylation quantification, peak calling, differentially methylated positions and regions, deconvolution and identification of cell types, inference of environmental risk factors

**Bonus**: [course on cancer evolution](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Bonus_alcala_omics30_evolution_v2.pdf)

## Practicals
- [TP1: Developing and deploying an open-source medical genomic bioinformatic workflow](https://github.com/nalcala/medical_genomics_course/wiki/Practical-1)
- [TP2: Performing a multi-omic analysis of cancer data with R](https://github.com/nalcala/medical_genomics_course/wiki/Practical-2)

## Projects
Several projects will be proposed to process (bioinformatic workflow development) and analyze cancer data, related to the interests of researchers of the International Agency for Research on Cancer - WHO. Students will work in small groups (~4-5 people). Weekly meetings (in person or remotely) will take place with the supervisor. 

The **code** used to perform the analyses will be annotated and given to the supervisor (e.g., R code for projects 1, 2, and 4, nextflow code for project 3). A **final project restitution** and debriefing will be held at the end of the module (Friday December the 18th at 10 am), consisting of **10 min presentations** by each group. **Grades** will be given to each group averaging:
- a **project grade** given by the supervisor, accounting for 50% of the final grade. It is based on the supervisor's assessment of how students addressed the project and related issues (focusing on the process rather than the end results).
- a **presentation grade** given by all supervisors, accounting for 50% of the final grade. It is based on the results from the project and the students' ability to clearly communicate them

Projects are the following:
- [Project 1: Building a transcriptomic map of small intestine neuroendocrine neoplasms](https://github.com/nalcala/medical_genomics_course/wiki/Project-1) 
- [Project 2: Building a methylation map and multi-omic map for lung cancers](https://github.com/nalcala/medical_genomics_course/wiki/Project-2)
- [Project 3: Creating a workflow to identify recurrent somatic copy number alterations](https://github.com/nalcala/medical_genomics_course/wiki/Project-3)
- [Project 4: Testing deconvolution methods for transcriptomic data](https://github.com/nalcala/medical_genomics_course/wiki/Project-4)
- [Project 5: Metabolomics](https://github.com/adam-amara/Metabolomics-tutorial)

# Resources

## Don't forget to join the Slack channel: https://join.slack.com/t/medicalgenomi-wkc1941/shared_invite/zt-imf2vepv-GK7MLJ~qhgjKIuVkjnu9mg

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