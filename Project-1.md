# **Project 1: Assessing the repeatability of tumor evolutionary histories**

## **Background**
Normal cells transform into cancerous cells by acquiring biological capabilities summarized into 10 hallmarks of cancer (Hanahan and Weinberg 2000). Hallmarks of cancer are usually acquired through somatic genomic alterations in cancer genes, whereby a DNA alteration (SNV, indel, structural variant) appears in the tumor due to intrinsic errors in DNA copy during mitosis or due to extrinsic factors such as environmental exposures (smoking, UV light, etc). Although the influence of cancer genes on each hallmark of cancer is well documented, and although recent large-scale genomic studies have revealed the temporal acquisition of somatic alterations in suche cancer genes, whether there is a necessary sequence of acquisition of cancer hallmarks is unknown.

## **Data**
- Timed mutational data for cancers from 37 cancer types from the PCAWG consortium
- Hallmarks of cancer from the cosmic database
- corresponding clinical data at https://dcc.icgc.org/releases/PCAWG/clinical_and_histology

## **Requirements**
Scripting in R, understanding of hypothesis testing and data exploration

## **Steps**
1. download the data
2. annotate mutations for their respective hallmarks
3. Enumerate the hallmark trajectories
4. Test for general enrichment of trajectories
5. Test for association between trajectories and cancer type and survival

## **Expected difficulties**


## Resources
- [Hallmarks of cancer paper](https://www.cell.com/fulltext/S0092-8674(11)00127-9)
- [The Catalog of somatic mutations in cancer (COSMIC)](https://cancer.sanger.ac.uk/cosmic/census-page/MET) 