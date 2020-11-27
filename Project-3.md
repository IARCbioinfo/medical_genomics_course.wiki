# **Project 3: Creating a bioinformatic workflow to detect recurrent copy number variants**

## **Background**

Many cancers are at least partly initiated by somatic copy number variants (CNVs), where parts of the genome are duplicated (for example going from diploid with 2 copies of each gene to 3 or more copies) or lost (for example going from diploid to haploid). In particular, the very aggressive malignant pleural mesothelioma is known to be strongly influenced by CNVs ([Bueno et al. Nature Genetics 2016](https://www.nature.com/articles/ng.3520)). An important aspect of CNV anaysis is determining which events are driving the tumor and which are just passengers that have no influence on tumor growth. A major technique to do so is to identify recurrent events in a cohort, that is, events that are reported in multiple individuals. 

## **Data**
- copy number variation files for ~80 samples (TCGA MESO cohort), available at https://portal.gdc.cancer.gov/

## **Requirements**
- basic bash scripting (running a software in command line)
- nextflow programming (good understanding of practical 1)
- possibly more advanced bash, R, python, or perl scripting for manipulating input files (e.g., selecting columns)

## **Steps**
1. download the CNV segmentation files
2. download and test software [GISTIC2](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2011-12-4-r41) (see [documentation](https://portals.broadinstitute.org/cgi-bin/cancer/publications/view/216)), familiarizing with CNV segmentation files and GISTIC's input format
3. write a nextflow pipeline, following the IARCbioinfo template ([IARCbioinfo/template-nf](https://github.com/IARCbioinfo)). The script would require (1) a process to gather CNV segmentation files and create and return a GISTIC input file; (2) a process that runs GISTIC; (3) optionally, a process that produces summary plots (e.g., using [ACNViewer](https://github.com/FJD-CEPH/aCNViewer)). 
4. running the script on the mesothelioma cohort
5. analyzing the results: which regions/genes are recurrently altered? does it match your expectations (Bueno et al. Nature Genetics 2016)? 

## **Expected difficulties**
- coding in Nextflow

**Tips**:
- look at examples of nextflow pipelines (e.g., [IARCbioinfo/fastqc-nf](https://github.com/IARCbioinfo/fastqc-nf)), possibly using them as a starting point instead of doing it from scratch

## Resources
- [Nextflow documentation](https://www.nextflow.io/docs/latest/index.html)
- [Practical 1](https://github.com/nalcala/medical_genomics_course/wiki/Practical-1)
- [Nextflow tutorial](https://seqera.io/training/)