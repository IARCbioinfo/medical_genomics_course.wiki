# Project 4: Comparing molecular and image-derived tumour archetypes

In this project, you will use RNA sequencing, DNA methylation and precomputed TITAN embeddings from whole-slide images to study tumour heterogeneity in **glioma, colon adenocarcinoma and pancreatic ductal adenocarcinoma**. You will look for archetypes in the molecular and image data, interpret what they represent, and test how much of the molecular variation can be recovered from the images. Use the papers below to design and justify your analyses.

## 1. Background and rationale

Tumours with the same diagnosis can differ in their gene expression, methylation and tissue architecture. This project asks whether a small number of extreme molecular profiles can describe some of that variation, and whether the same patterns are visible in histology.

### Archetypes in tumour RNA

An archetype is an extreme profile in the space used for analysis. Each tumour is represented by a mixture of archetype profiles, so it can lie near one vertex or between several. Hausser et al. show how to test whether such a geometry is supported and how to use gene sets to interpret its vertices. In panels a and b, look at how the authors go from a fitted geometry to hypotheses about tumour biology. [Hausser et al., *Nature Communications* (2019)](https://doi.org/10.1038/s41467-019-13195-1)

![Pooled RNA archetypes and their pathway profiles in Hausser et al.](https://raw.githubusercontent.com/wiki/IARCbioinfo/medical_genomics_course/project-4-figures/hausser-2019-figure-2.png)

*Hausser et al., Fig. 2, reproduced unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*

### From multiple assays to interpretable axes

MOFA learns latent factors from several assays measured on the same or overlapping patients. A factor can capture variation shared across assays or largely confined to one. The original MOFA paper shows how to assess variance explained by assay and use feature loadings to interpret a factor. In MESOMICS, we used this approach to study pleural mesothelioma and then related tumour positions in the fitted geometry to molecular pathways and pathology. Compare the factor-space plot in panel a with the patient and feature displays in panels b and c. [Argelaguet et al., *Molecular Systems Biology* (2018)](https://doi.org/10.15252/msb.20178124) · [Mangiante et al., *Nature Genetics* (2023)](https://doi.org/10.1038/s41588-023-01321-1)

![Factor-space fit, patient positions and biological profiles in the MESOMICS study](https://raw.githubusercontent.com/wiki/IARCbioinfo/medical_genomics_course/project-4-figures/mangiante-2023-figure-2.png)

*Mangiante et al., Fig. 2, reproduced unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*

### Linking molecular structure to histology

In lungNENomics, we combined molecular profiling with whole-slide image analysis to study lung neuroendocrine tumours. Panel a shows a projection of a fitted tetrahedron onto two MOFA factors. Notice how the choice of projection affects what you can see. Panel g asks a different question about how much expression variation is captured by a classification. In this project, you will use precomputed [TITAN embeddings](https://doi.org/10.1038/s41591-025-03982-3), numerical representations of whole-slide images, to make your own comparisons with the molecular data. [Sexton-Oates et al., *Molecular Cancer* (2026)](https://doi.org/10.1186/s12943-026-02721-7)

![LungNENomics molecular archetypes and comparisons with clinical and molecular features](https://raw.githubusercontent.com/wiki/IARCbioinfo/medical_genomics_course/project-4-figures/sexton-oates-2026-figure-1.png)

*Sexton-Oates et al., Fig. 1, reproduced unchanged for non-commercial teaching under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).*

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

Before fitting, agree as a group on the main comparison and how you will judge it. Use the papers to justify your choices of preprocessing, axes, geometry and validation. In your presentation, include a cohort summary, plots that show individual patients and the fitted geometry where supported, and a quantitative comparison on clearly defined patients. Explain how you distinguished exploratory findings from results you could evaluate independently. Share your annotated code so another group could reproduce the analysis.
