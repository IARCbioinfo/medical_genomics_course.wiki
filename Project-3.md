# **Project 3: Creating a workflow to detect CNV recurrence**

## **Background**

Many cancers are at least partly initiated by somatic copy number alterations. An important aspect of CNV anaysis is determining which events are driving the tumor and which are just passengers that have no influence on tumor growth. A major technique to do so is to identify recurrent events in a cohort, that is, events that are reported in multiple individuals. 

## **Data**
- copy number calls for 76 exomes (TCGA MESO cohort), available at 

## **Requirements**
- basic bash scripting (running a software in command line)
- nextflow programming (good understanding of practical 1)
- possibly more advanced bash, R, python, or perl scripting for manipulating input files (e.g., selecting columns)

## **Steps**
1. download the gene expression matrices and methylation beta-values matrices (link to be given by supervisor)
2. pre-process (normalization, variance filtering) the data 
3. perform unsupervised analyses (MOFA2, UMAP, clustering)
4. compare with clinical data

- testing the gistic software
- implementing in Nextflow
- running on small cohort
- analyzing the results

## **Expected difficulties**
- coding in Nextflow

**Tips**:
- look at examples (e.g., ), possibly using them as a starting point instead of doing it from scratch

## Resources
- [Nextflow documentation](https://www.nextflow.io/docs/latest/index.html)
- [Practical 1](https://github.com/nalcala/medical_genomics_course/wiki/Practical-1)
- [Nextflow tutorial](https://seqera.io/training/)