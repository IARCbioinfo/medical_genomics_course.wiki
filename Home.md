# Medical genomics course
In this course, you will learn the basics of medical genomics, with a special focus on cancer genomics, through **lectures**, **practicals**, and **projects**

<img src="https://github.com/nalcala/medical_genomics_course/blob/main/.wiki/Slide_genomics_v3.png" width="800">

**Fig 1. Schematic of computational analyses used in the Computational Cancers Genomics Team**

# What you'll learn
- medical genomic concepts 
- knowledge of resources (references, databases, workflow repositories)
- sequencing techniques

# Prerequisites
- basics of molecular biology
- basics of next-generation sequencing and high-resolution sequencing (single-cell sequencing)
- R scripting
- python scripting
- basics of programming

# Course organization
[**Introduction**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/lectures/CoursePresentation_2025.pdf): course objectives and organization
## Lectures
1. [**Genomics**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/lectures/Lecture1_Genomics_2025.pdf): germline and somatic variation (SNVs, indels, structural variants, mutational signatures, cf DNA), resources (genome references, annotation, databases), sequencing strategies (whole-genome sequencing, whole-exome sequencing, arrays)
2. [**Transcriptomics**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/lectures/Lecture2_sc_spatial_mangel_26Nov2024.pdf): heterogeneity and microenvironment, resources (tissue expression reference databases), sequencing strategies (single-cell, spatial), deconvolution
3. [**Epigenomics and multi-modal integration**](https://github.com/IARCbioinfo/medical_genomics_course/blob/c9a027e23c2f262a1b60549701da76b4ffa79606/lectures/Medical_Genomics_Lecture3_epigenomics_multiomics_alcalan_25Nov2025.pdf): chromatin and histone modification, resources (annotations and databases for tissue-specific profiles), ATAC-seq, peak calling, differentially methylated positions and regions, deconvolution and identification of cell types, multi-modal integration
4. [**AI**](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/lectures/Lecture4_AI_2025.pdf): deep learning analysis of patholgical images and multi-modal learning 

## Practicals
- [TP1: High-resolution sequencing data analysis in python](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Practical-1)
- [TP2: Deep-learning analysis of patholgical images in python](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Practical-2)

## Projects
Several projects will be proposed to process (bioinformatic workflow development) and analyze cancer data, related to the interests of researchers of the International Agency for Research on Cancer - WHO. Students will work in small groups (~3 people, several groups can take the same project). 2 in-person project sessions will take place the week of the course, and additional discussions with the supervisor can take place on the teams channel dedicated to the course. 

The **code** used to perform the analyses will be annotated and given to the supervisor (e.g., R code, python code, or nextflow code depending on the project). A **final project restitution** and debriefing will be held at the end of the module, consisting of **10 min presentations** by each group. **Grades** will be given to each group averaging:
- a **project grade** given by the supervisor, accounting for 50% of the final grade. It is based on the supervisor's assessment of how students addressed the project and related issues (focusing on the process rather than the end results).
- a **presentation grade** given by all supervisors, accounting for 50% of the final grade. It is based on the results from the project and the students' ability to clearly communicate them

Projects are the following:
- [Project 1: Call somatic variants from single-cell data](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-1)
- [Project 2: Exploring NicheFormer and scGPT](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-2)
- [Project 3: Analyse the topology of cell-cell interaction networks](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-3)
- [Project 4: Exploring morpho-molecular classification of Lung Neuroendocrine Tumours](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-4)
- [Project 5: Multimodal analysis of molecular data and encoded medical image data](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-5)


# Resources

## Tools and Workflows
- [GATK Best practices](https://gatk.broadinstitute.org/hc/en-us/articles/360035894751)
- jupyter notebook: [jupyter](https://jupyter.org)

## Cancer genomics
- [TCGA](https://www.cancer.gov/about-nci/organization/ccg/research/structural-genomics/tcga)
- [Rare cancers genomics initiative](http://rarecancersgenomics.com/)