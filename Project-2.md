# **Project 2: Build a "sarcoma index" and assess its clinical relevance using RNA-seq data**

## **Background**

The [Sarcomics](http://rarecancersgenomics.com/sarcomics/) project aims to characterize soft tissue sarcoma, a rare and mysterious cancer type that can happen in all parts of the body, and affects all ages--from children to elderly. Although seemingly radically different from other cancer types, a [recent study](https://www.cell.com/cancer-cell/fulltext/S1535-6108(19)30296-X) on small-cell lung cancer showed that a certain number of tumors from other cancer types presented a signature of small-cell lung cancer and might thus benefit from treatments usually reserved to small-cell lung cancer. Recent pan cancer studies similarly suggest that some non-sarcomas are also actually molecularly closer to sarcomas than to their own tumor type. 

![](https://www.cell.com/cms/attachment/59387cc8-c6ff-43e1-b32b-77e3c8a7bf97/fx1.jpg) ![](https://ars.els-cdn.com/content/image/1-s2.0-S153561081930296X-fx1.jpg)

In this project, students will use RNA-seq expression data of sarcomas and related cancers (carcinosarcomas and mesothelioma) to compute a sarcoma score, and then apply it to cancer from the most common tumor types to identify cryptic sarcomas.

## **Data**
- matrices of RNA expression for TCGA cohorts
- clinical data

## **Requirements**
- knowledge of multivariate analysis (PCA)
- statistics (survival analyses)

## **Steps**
1. Download the expression matrices for several TCGA cohorts (see with supervisor) 
* The `VST50` R data contains the expression of the most variable genes across multiple patients from different cancer types
* The `Attributes_samples_v5.csv` will tell you the tumor types for all these samples

2. Perform a PCA of the data, identify a principal component associated with sarcomagenesis, and retrieve the weights of this component.
If necessary, install the `ade4` r package.
* MME, MMB and MMS correspond to malignant pleural mesothelioma with the Epithelioid, Biphasic, and Sarcomatoid types that we expect to be gradually more similar to Sarcomas
* UCS corresponds to Uterine Carcinosarcomas, and we expect them to be intermediate between uterine carcinomas (UCEC) and Sarcomas.
* All other types are different types of Sarcomas
You should obtain something similar to Figure 1A from the [small cell convergence paper](https://www.cell.com/cancer-cell/fulltext/S1535-6108(19)30296-X) (potentially rotated)

3. Use the weights to compute a score across all tumor types
* Use the same matrix as in [Project 3 step 1](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-3) 
* Identify outliers, i.e. patients with a unusually high score, look at the SCN paper above to see how this can be defined
You should obtain something similar to Figure 4A from the [small cell convergence paper](https://www.cell.com/cancer-cell/fulltext/S1535-6108(19)30296-X)

4. Applications and interpretation
* Do you observe a correlation between your score and the percentage of carcinomatous component in UCS? (you can find the percentages in this paper: https://www.cell.com/cancer-cell/fulltext/S1535-6108(17)30053-3)
* Histopathologists have identified sarcomatoid components in some kidney cancer patients based on microscopic tissue examination (see https://www.nature.com/articles/s41467-021-21068-9). Do these patients also have an unusually high molecular sarcoma score as you defined it?
* Test for an association between the sarcoma score and survival. You can easily do survival analyses for TCGA patients using the [TCGABiolinks](https://bioconductor.org/packages/release/bioc/html/TCGAbiolinks.html) package (see functions `GDCquery_clinic` and `TCGAanalyze_survival` [here](https://bioconductor.org/packages/release/bioc/vignettes/TCGAbiolinks/inst/doc/analysis.html#TCGAanalyze_survival:_Survival_Analysis) for example)
* Find the biological processes associated with the sarcoma score using a similar approach to the [small cell convergence paper](https://www.cell.com/cancer-cell/fulltext/S1535-6108(19)30296-X) (Figure 1C-D-E). A quick way to do it is to use the [STRING database](http://string-db.org).

## **Expected difficulties**
- handling large datasets (thousand of tumor transcriptomes)

## Resources
- [A paper using a similar approach to compute a small-cell score](https://www.sciencedirect.com/science/article/pii/S153561081930296X)
- [The soft tissue sarcoma TCGA study](https://www.cell.com/cell/fulltext/S0092-8674(17)31203-5?_returnURL=https%3A%2F%2Flinkinghub.elsevier.com%2Fretrieve%2Fpii%2FS0092867417312035%3Fshowall%3Dtrue)