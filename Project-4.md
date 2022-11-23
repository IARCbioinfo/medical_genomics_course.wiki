# **Project 4: Implement a bioinformatic workflow to detect viral infections in tumors**

## **Background**

Viruses can promote cancer through the integration to the human genome or through their indirect effect on tumor-promoting inflammation. Although some cancer types are almost exclusively associated with a certain agent, such as cervical cancer that is caused at more than 95% by Human Papillomavirus (HPV) infection, for many cancers, viral infection is only responsible for a subset of cases. For most rare cancers, due to the limited data available, association with viral infection is unknown.

<p align="center">
<img src="https://oup.silverchair-cdn.com/oup/backfile/Content_public/Journal/nargab/4/2/10.1093_nargab_lqac032/1/lqac032fig1.jpeg?Expires=1672235404&Signature=GQTKjnfqvOE5dsO58hgOKVg6C15R3ibFkB1b-H2pN~UZLnTcrnFsh7i0FcPc2nR1JME4j3vt4XyAphkzVqhj7u5SgrrEh3rbUXAcbdj8L5UzXQxzY4tW~sNXskZzXzjIv8-kJC0xCDhZwrCw92~ItdlcjDm9ZWlWiSwHMCI0-CVI2OqyKD0RvNDfmQeCaV-DJ8KfUIiWGW-FFZhTU0twc~3w3Z42PRBnCl63tzR-8vWCnFW6AyR8BB~MYVjyCbeBDUBn3eqW6rHxKJ1Tp1e1IzJggI6dI-Y0VuoIP1PCl-SDav-0HjEpLBnKg4ScvZnjuoig7BMwP7vqMmSELtGZ7Q__&Key-Pair-Id=APKAIE5G5CRDK6RD3PGA" width="800">  
</p>

This project consists in implementing a viral detection workflow from next-generation sequencing data (RNA-seq or whole-genome sequencing) that could be used routinely in projects from the rare cancers genomics initiative. In particular, we will apply the pipeline to check for the importance of such infections in the carcinogenesis of the subtypes of the rare lung neuroendocrine tumors we recently identified ([Alcala, Leblay, Gabriel et al. 2019](https://www.nature.com/articles/s41467-019-11276-9)). 

<p align="center">
<img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fs41467-019-11276-9/MediaObjects/41467_2019_11276_Fig1_HTML.png" width="500"> 
</p>

## **Data**
- simple fastq file, available at https://github.com/IARCbioinfo/data_test

## **Requirements**
- basic bash scripting (running a software in command line)
- nextflow programming (good understanding of practical 1)

## **Steps**
1. download the https://github.com/IARCbioinfo/data_test
2. download and test software [FastViFi](https://academic.oup.com/nargab/article/4/2/lqac032/6574445?login=false) (see [documentation](https://github.com/sara-javadzadeh/FastViFi))
3. write a nextflow pipeline, following the model seen in Practical 1
4. Optional, if time left: running the script on an actual cancer case

## **Expected difficulties**
- setting up all dependencies and references for running the software
- coding in Nextflow

**Tips**:
- look at examples of nextflow pipelines (e.g., [IARCbioinfo/fastqc-nf](https://github.com/IARCbioinfo/fastqc-nf))

## Resources
- [Nextflow documentation](https://www.nextflow.io/docs/latest/index.html)
- [Practical 1](https://github.com/nalcala/medical_genomics_course/wiki/Practical-1)
- [Nextflow tutorial](https://seqera.io/training/)