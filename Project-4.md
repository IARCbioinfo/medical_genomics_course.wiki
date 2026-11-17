# Project 4: Comparing molecular and image-derived tumour archetypes

In this project, you will use RNA sequencing, DNA methylation and precomputed TITAN embeddings from whole-slide images to study tumour heterogeneity in **glioma, colon adenocarcinoma and pancreatic ductal adenocarcinoma**. You will look for archetypes in the molecular and image data, interpret what they represent, and test how much of the molecular variation can be recovered from the images. Use the papers below to design and justify your analyses.

## 1. Background and rationale

Tumours can vary along several biological axes even within the same diagnostic category. Archetype analysis describes this variation using extreme profiles and places each tumour relative to those profiles. MOFA provides a way to identify the major sources of variation across multiple molecular assays. You will compare what these approaches reveal with what can be learned from a representation of the tumour's histology.

- [Hausser et al., *Nature Communications* (2019)](https://doi.org/10.1038/s41467-019-13195-1) developed a framework for fitting and interpreting archetypes in tumour gene expression.
- [Argelaguet et al., *Molecular Systems Biology* (2018)](https://doi.org/10.15252/msb.20178124) introduced MOFA for learning and interpreting latent factors across assays.
- [Mangiante et al., *Nature Genetics* (2023), MESOMICS](https://doi.org/10.1038/s41588-023-01321-1) studied molecular axes and specialised tumour profiles in pleural mesothelioma.
- [Sexton-Oates et al., *Molecular Cancer* (2026), lungNENomics](https://doi.org/10.1186/s12943-026-02721-7) used molecular and slide data to study lung neuroendocrine tumours.

## 2. Data

Use the course files on **Osiris** under `/data/Training-MG/files/data/Project4_AA_on_WSI/data/`.

| Input | File or directory |
| --- | --- |
| RNA expression | `EBPlusPlusAdjustPANCAN_IlluminaHiSeq_RNASeqV2.geneExp.tsv` |
| 450K DNA methylation | `jhu-usc.edu_PANCAN_HumanMethylation450.betaValue_whitelisted.tsv` |
| Clinical and sample annotations | `clinical_PANCAN_patient_with_followup.tsv` and `merged_sample_quality_annotations.tsv` |
| Precomputed TITAN embeddings | `titan_embeddings/` |

Work with pooled **TCGA-LGG and TCGA-GBM** for glioma, **TCGA-COAD** for colon adenocarcinoma and **TCGA-PAAD** for pancreatic ductal adenocarcinoma. Match the assays and slides by patient and explain which patients are included in each comparison. For glioma, the instructor will provide historical diagnoses, reconstructed WHO CNS5 labels and selected mutation annotations for interpreting the fitted maps. Decide how you will analyse the data before opening those annotations.

## 3. Objectives

1. **Build molecular reference maps.** Compare RNA alone with an RNA and methylation analysis using MOFA. Use the papers to decide which axes to examine, how to test candidate geometries and how to interpret the patterns you find.
2. **Compare molecular and image data.** Use the TITAN embeddings to explore the structure of the same patients and assess how well the images recover molecular variation. Choose comparisons and an evaluation design suited to each cohort's sample size.
3. **Interpret the results.** Relate the molecular profiles to biological pathways and available annotations. In glioma, ask how the patterns relate to the historical and modern classifications.

## 4. Open questions

- When does adding DNA methylation change the molecular picture?
- Which patterns are shared between molecular and image data? Which depend on the data source?
- How well do the patterns you discover account for the glioma classifications?
- Which conclusions hold up when you change the patients or analytical choices?

Bring annotated code and a short presentation that explains your choices, shows the evidence for your conclusions and discusses the main limitations.
