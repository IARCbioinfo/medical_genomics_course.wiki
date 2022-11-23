# **Project 1: Assessing the repeatability of tumor evolutionary histories**

## **Background**
Normal cells transform into cancerous cells by acquiring biological capabilities summarized into 10 **hallmarks of cancer** ([Hanahan and Weinberg 2000](https://www.cell.com/fulltext/S0092-8674(00)81683-9?fbclid=IwAR0F_uCcj4O8k6YFd1jNj7K5HXbc3_8sB42NgSE-PcD8Ekg94mOcWpmJWcM)). Hallmarks of cancer are usually acquired through somatic genomic alterations in cancer genes, whereby a DNA alteration (SNV, indel, structural variant) appears in the tumor due to intrinsic errors in DNA copy during mitosis or due to extrinsic factors such as environmental exposures (smoking, UV light, etc). Although the influence of cancer genes on each hallmark of cancer is well documented, and although recent large-scale genomic studies have revealed the temporal acquisition of somatic alterations in such cancer genes, whether there is a necessary sequence of acquisition of cancer hallmarks is unknown.

<p align="center">
<img src="https://www.cell.com/cms/attachment/41dcc706-dfff-4e15-8b5c-f071f908d8ea/gr4.jpg" width="500"> <img src="https://cosmic-blog.sanger.ac.uk/media/images/PTEN.width-1000.png" width="500">
</p>

\
In this project, you will take advantage of a recent pan-cancer somatic mutation data obtained by the vast pan-cancer whole-genome sequencing consortium (PCAWG) and of detailed annotations of cancer genes as contributing to each of the 10 hallmarks of cancer to compute sequences of acquisition of hallmarks for each individual tumor, and look for over- or under-represented sequences. Important questions are: 

- are there some particular sequential acquisition of hallmarks that prevent or systematically lead to severe disease? 
- are hallmarks acquired tissue or cancer type dependent or shared by very different diseases?

## **Data**
- [Timed mutational data for cancers from 37 cancer types from the PCAWG consortium](https://dcc.icgc.org/releases/PCAWG/evolution-heterogeneity)
- [corresponding clinical data](https://dcc.icgc.org/releases/PCAWG/clinical_and_histology)
- Hallmarks of cancer annotation of cancer genes from the cosmic database

## **Requirements**
Scripting in R, understanding of hypothesis testing (permutation tests) and data exploration.

## **Steps**
1. download the data
2. annotate mutations for their respective hallmarks
3. Enumerate the hallmark trajectories
4. Test for general enrichment of certain trajectories
5. Test for association between trajectories and cancer type and survival

## **Expected difficulties**
- Conceptual understanding of the subject (reading the hallmarks papers is essential)
- Statistics (properly setting up the permutation tests)

## Resources
- [Hallmarks of cancer paper](https://www.cell.com/fulltext/S0092-8674(11)00127-9)
- [Cancer evolution paper from the PCAWG consortium](https://www.nature.com/articles/s41586-019-1907-7)
- [The Catalog of somatic mutations in cancer (COSMIC)](https://cancer.sanger.ac.uk/cosmic/census-page/MET) 