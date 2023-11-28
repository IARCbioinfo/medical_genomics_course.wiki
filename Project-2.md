# **Project 2:  Assessing the ability of the WHO classification of tumors to account for inter-patient molecular variation**

## **Background**
The IARC--WHO classification of tumors---also known as the WHO blue books---is the definitive reference for physicians all around the world (https://tumourclassification.iarc.who.int/welcome/); it includes the official criteria for cancer diagnosis, and subdivision of tumors into types and subtypes, which are used for prognosis and treatment. Historically, the classification has been based on morphological criteria (e.g., tumor cell shape), and more recently, high-throughput molecular studies (genomics, transcriptomic, proteomic) have influenced the WHO classification, with the inclusion of biomarkers and some tumor subtypes defined partially or completely from such molecular markers. 

Nevertheless, for many tumor types, the current classification poorly predicts patient survival and treatment response, probably because of its inability to accurately account for inter-patient differences. For example, in a recent study, we showed that in malignant pleural mesothelioma---a deadly cancer affecting the the linings of the lung, with no efficient treatment and a long history of clinical trial failures--, the current WHO classification only accounts for less than 10% of inter-patient molecular differences ([Mangiante et al. Nat Genet 2023](https://www.nature.com/articles/s41588-023-01321-1); see Figure below).

<img src="https://github.com/IARCbioinfo/medical_genomics_course/blob/dae4db95665aa4fe4c7af78798f9dbcec1b89aa8/.wiki/R2_meso.png" width="600">

In this project, you will extend our work on mesothelioma, to assess how the current WHO classification of tumors accounts for inter-patient molecular variation in several organs, with a special focus on gliomas (brain tumors including glioblastoma and low grade glioma; https://www.sciencedirect.com/science/article/pii/S009286741501692X?via%3Dihub). The results will inform future efforts at integrating molecular and morphological classifications systems and provide guidance as to which organs to prioritize for future classification revisions.


## **Data**
- matrices of RNA expression for selected TCGA cohorts (GBM and LGG, available in this github folder, subfolder Project2)
- clinical data including official WHO tumor types and molecular classifications (available in this github folder, subfolder Project2, metadata file)

## **Requirements**
- knowledge of multivariate analysis
- statistics

## **Steps**
1. Download the expression matrices of glioma, and the metadata. Focus on columns paper_Histology, with the old classification morphological classification, and paper_IDH.codel.subtype with the novel molecular classification.
2. Analyses
* Fit linear models of the type feature_i ~ paper_Histology, for each feature_i (e.g., gene, CpG site) of each omic layer (transcriptome, methylome, etc)
* Compute the R2 (variance explained) for each feature of each omic layer, and the average R2 per omic layer
* Redo the same thing with the molecular classification, using models of the type feature_i ~ paper_IDH.codel.subtype. Compare it with the R2 of the morphological classification.

4. Applications and interpretation
* Find an appropriate representation of the results (heatmap, barplots, violin plots, etc)
* Compare the results across organs and omic layers. Do the result match the mesothelioma results? Do they correspond to your initial intuition?

## **Expected difficulties**
- handling large datasets (thousands of tumor transcriptomes)

## Resources
- see example of mesothelioma: [Compute variance explained and order factors based on total R2](https://github.com/IARCbioinfo/MESOMICS_data/blob/main/phenotypic_map/MESOMICS/PhenotypicMap_MESOMICS.md#compute-variance-explained-and-order-factors-based-on-total-r2)
- the molecular profiling of glioma that redefined the classification https://www.sciencedirect.com/science/article/pii/S009286741501692X?via%3Dihub