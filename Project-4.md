# **Project 4: Implement a bioinformatic workflow to call copy number variants reconstruct cell phylogenies from single-cell sequencing data**

## **Background**
Copy number variations (CNVs), ranging from focal gains or losses of chromosome segments to aneuploidy---the presence of an abnormal number of chromosomes in a cell---are a common feature of numerous cancers. In addition to contributing to tumor initiation, both losses of tumor suppressor genes and gains of oncogenes can also influence tumor evolution, that is tumor progression and resistance to therapy. To detect ongoing tumor evolution, it is necessary to detect tumor subclones---groups of cells sharing specific somatic alterations. Recently, several bioinformatic methods have been proposed to detect CNVs from single-cell RNA sequencing data.

This project consists in implementing a workflow to call CNVs from single-cell sequencing data (RNA-seq or ATAC-seq) using such a method, implemented in software numbat. The goal is to provide a tool that could be used routinely in projects from the rare cancers genomics initiative. 

<img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41587-022-01468-y/MediaObjects/41587_2022_1468_Fig3_HTML.png" width="1000">

## **Data**
- test files from the numbat doc (e.g., https://kharchenkolab.github.io/numbat/articles/spatial-rna.html)

## **Requirements**
- basic bash scripting (running a software in command line)
- nextflow programming (good understanding of practical 1)

## **Steps**
1. download the test data
2. download and test software https://kharchenkolab.github.io/numbat/articles/numbat.html
3. create the bash files to run each step
4. write a nextflow pipeline, following the model seen in Practical 1
5. Optional, if time left: running the script on an actual cancer case

## **Expected difficulties**
- setting up all dependencies and references for running the software
- coding in Nextflow

**Tips**:
- look at examples of nextflow pipelines (e.g., [IARCbioinfo/fastqc-nf](https://github.com/IARCbioinfo/fastqc-nf))

## Resources
- [Nextflow documentation](https://www.nextflow.io/docs/latest/index.html)
- [Practical 1](https://github.com/nalcala/medical_genomics_course/wiki/Practical-1)
- [Nextflow tutorial](https://seqera.io/training/)
- [numbat paper](https://www.nature.com/articles/s41587-022-01468-y)