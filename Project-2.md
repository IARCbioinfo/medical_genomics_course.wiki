# **Project 2: Build a "sarcoma index" and assess its clinical relevance using RNA-seq data**

## **Background**

The [Sarcomics](http://rarecancersgenomics.com/sarcomics/) project aims to characterize soft tissue sarcoma, a rare and mysterious cancer type that can happen in all parts of the body, and affects all ages--from children to elderly. Although seemingly radically different from other cancer types, a recent study on small-cell lung cancer showed that a certain number of tumors from other cancer types presented a signature of small-cell lung cancer and might thus benefit from treatments usually reserved to small-cell lung cancer. Recent pan cancer studies similarly suggest that some non-sarcomas are also actually molecularly closer to sarcomas than to their own tumor type. 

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

2. Perform a PCA of the data, identify a principal component associated with sarcomagenesis, and retrieve the weights of this component.

3. Use the weights to compute a score across all tumor types

4. Test for an association between the sarcoma score and survival


## **Expected difficulties**
- handling large datasets (thousand of tumor transcriptomes)

## Resources
- [A paper using a similar approach to compute a small-cell score](https://www.sciencedirect.com/science/article/pii/S153561081930296X)
- [The soft tissue sarcoma TCGA study](https://www.cell.com/cell/fulltext/S0092-8674(17)31203-5?_returnURL=https%3A%2F%2Flinkinghub.elsevier.com%2Fretrieve%2Fpii%2FS0092867417312035%3Fshowall%3Dtrue)