# Project 4 · Comparing molecular and image-derived tumour profiles and archetypes

Do patients who occupy similar positions on a molecular map also look similar under the microscope? In this project you will use RNA sequencing, DNA methylation and TITAN embeddings from H&E slides to study glioma, colon adenocarcinoma and pancreatic ductal adenocarcinoma. You will compare molecular and image maps, investigate whether patients form groups or vary along continuous axes, and ask which molecular differences are also visible in the slide embeddings of those same patients.

## 1. Background and rationale

### From multiple assays to interpretable axes

Tumours with the same diagnosis can differ in gene expression, methylation and tissue architecture. RNA PCA gives you a first view of this variation. MOFA lets you ask which axes are shared across assays and which mainly reflect one molecular layer. Use the factor loadings and RNA pathways to interpret what changes as a patient moves along an axis. [MOFA paper](https://doi.org/10.15252/msb.20178124)

![MESOMICS Fig. 2, fitted archetypes and patient profiles in mesothelioma](https://raw.githubusercontent.com/wiki/IARCbioinfo/medical_genomics_course/project-4-figures/mangiante-2023-figure-2.png)

*Mangiante et al., Fig. 2. Compare the fitted geometry in panel a with the patient and feature profiles in panels b and c. [MESOMICS paper](https://doi.org/10.1038/s41588-023-01321-1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*

### Archetypes in tumour RNA and histology

A cluster assigns a patient to a group. An archetype describes an extreme profile, and each patient can be represented by a mixture of extremes. Hausser et al. show how to ask whether a fitted geometry is supported and how to interpret its vertices biologically. For example, if tumours near one RNA vertex show higher expression of cell-division genes, proliferation is a candidate interpretation. Ask whether a pathway score changes gradually across the whole cohort or is concentrated near that vertex. Each point represents a bulk tumour, so consider whether differences in tissue composition could also explain the pattern. Apply the same question to an image map built from TITAN embeddings. Where both maps support archetypes, do the same patients lie near the extremes? [Hausser et al.](https://doi.org/10.1038/s41467-019-13195-1) · [Authors’ code](https://doi.org/10.17632/2r9h9xzwm3.1) · [TITAN paper](https://doi.org/10.1038/s41591-025-03982-3)

![Hausser and colleagues relate fitted RNA archetypes to pathway activity](https://raw.githubusercontent.com/wiki/IARCbioinfo/medical_genomics_course/project-4-figures/hausser-2019-figure-2.png)

*Hausser et al., Fig. 2. Follow panels a and b from the fitted geometry to its biological interpretation. Reproduced under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*

### How much molecular variation does a classification explain?

Imagine measuring one gene across several diagnostic groups. How much do the groups differ from one another, and how much variation remains among patients with the same diagnosis? A continuous score lets two patients with the same diagnosis occupy different positions. The question is how much of their measured molecular variation those positions describe.

![Single-gene schematic comparing variation within diagnostic groups and within groups enriched for different molecular profiles](https://raw.githubusercontent.com/wiki/IARCbioinfo/medical_genomics_course/project-4-figures/molecular-variance-schematic.png)

*Illustration from the PLBIO project. The percentages are hypothetical. The right panel groups patients for display; the underlying molecular scores can be used continuously.*

Use the two published examples below to **work out how the authors defined the proportion of interpatient molecular variance explained**. For each panel, identify the molecular measurement, what was used to explain it, which patients were compared and how the authors arrived at one percentage. Use the Methods and analysis code to justify the formulation you adopt for your own comparison.

![MESOMICS Fig. 1a, molecular variance explained by histological types and four MOFA factors](https://raw.githubusercontent.com/wiki/IARCbioinfo/medical_genomics_course/project-4-figures/mangiante-nature-genetics-2023-figure-1a.png)

*Mangiante et al., Fig. 1a. See also Extended Data Fig. 2 and Supplementary Methods §1.13.5. [MESOMICS paper](https://doi.org/10.1038/s41588-023-01321-1) · [Analysis repository](https://github.com/IARCbioinfo/MESOMICS_data)*

![Full lungNENomics Fig. 1, molecular archetypes and their relationships to tumour features](https://raw.githubusercontent.com/wiki/IARCbioinfo/medical_genomics_course/project-4-figures/sexton-oates-2026-figure-1.png)

*Sexton-Oates et al., Fig. 1, reproduced unchanged for non-commercial teaching under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Panel a shows a projection of the fitted tetrahedron. In panel g, identify which patients and classifications enter each comparison. [lungNENomics paper](https://doi.org/10.1186/s12943-026-02721-7) · [Figure 1 analysis notebook](https://github.com/IARCbioinfo/MS_lungNENomics/blob/504d8ad5c57251202508b14ed59f6773d7f2eed2/Figures/Figure_1/Figure_1.Rmd#L204-L240)*

## 2. Data

The course files are on **Osiris** under `/data/Training-MG/files/data/Project4_AA_on_WSI/data/`. Use **TCGA-LGG + TCGA-GBM** for diffuse glioma, **TCGA-COAD** for colon and **TCGA-PAAD** for pancreatic cancer. Use the recorded diagnoses to identify pancreatic ductal adenocarcinoma (PDAC) and document your inclusion criteria.

The RNA, 450K methylation, clinical follow-up and sample-quality files are listed under **Supplemental Data** on the [TCGA PanCanAtlas page at the NCI Genomic Data Commons](https://gdc.cancer.gov/about-data/publications/pancanatlas). Their filenames below link to the original downloads. Use the copies on Osiris for the project.

| Input | File or directory |
|---|---|
| RNA expression | [`EBPlusPlusAdjustPANCAN_IlluminaHiSeq_RNASeqV2.geneExp.tsv`](https://api.gdc.cancer.gov/data/3586c0da-64d0-4b74-a449-5ff4d9136611) |
| 450K DNA methylation | [`jhu-usc.edu_PANCAN_HumanMethylation450.betaValue_whitelisted.tsv`](https://api.gdc.cancer.gov/data/99b0c493-9e94-4d99-af9f-151e46bab989) |
| Clinical records and sample QC | [`clinical_PANCAN_patient_with_followup.tsv`](https://api.gdc.cancer.gov/data/0fc78496-818b-4896-bd83-52db1f533c5c), [`merged_sample_quality_annotations.tsv`](https://api.gdc.cancer.gov/data/1a7d7be8-675d-4e60-a105-19d4121bdebf) |
| H&E slide embeddings | `titan_embeddings/` |
| Glioma interpretation table | `glioma-classification-and-mutations.csv` |

### What each cohort lets you ask

**Diffuse glioma is the positive control.** Can an unsupervised molecular map recover features of an established classification? First choose your molecular axes, groups or candidate archetypes without using diagnostic labels. Then join the supplied table by its `patient` column and colour the same map by historical diagnosis and reconstructed WHO CNS5 type. Grade, IDH, 1p/19q, TP53 and ATRX annotations are available for interpretation. The file is on Osiris at:

`/data/Training-MG/files/data/Project4_AA_on_WSI/data/glioma-classification-and-mutations.csv`

**Colon adenocarcinoma connects discovery with routine histology.** Include both conventional and mucinous adenocarcinomas when building the COAD maps. Once you have chosen a molecular map, colour it by recorded histology. Do the diagnoses occupy different regions? How much variation is there among patients with the same diagnosis, and can you see any of it in the slide embeddings?

**Pancreatic cancer as a discovery cohort.** Within PDAC, what distinguishes one tumour from another? Build the molecular map without assigning subtype labels. Decide whether the variation is best described by a gradient, by groups, or by mixtures of extreme profiles. Use genes and pathways to interpret the pattern you find and ask whether it also appears in the TITAN map. Published PDAC subtypes can provide context for your discussion once you have interpreted your own results.

For a published example of how to annotate an extreme profile, Hausser et al.’s Supplementary Data 1 is also on Osiris at `/data/Training-MG/files/data/Project1/HausserEtAl2019_SI1_41467_2019_13195_MOESM4_ESM.xlsx`. The table lists gene sets enriched near individual vertices. Use it to compare interpretations after examining your own data. [Project 1 background and guide to the table](https://github.com/IARCbioinfo/medical_genomics_course/wiki/Project-1)

## 3. Objectives

1. **Build molecular reference maps.** Compare RNA alone with an RNA and methylation analysis using MOFA. Use the papers to decide which axes to examine, how to test candidate geometries and how to interpret the patterns you find. Ask how well continuous scores, discrete groups or mixtures of extreme profiles describe measured molecular variation.
2. **Compare molecular and image data.** Build the molecular and TITAN maps separately. On the same patients, plot an image-derived score against a molecular score and quantify their association. Ask how much measured RNA or methylation variation each representation explains. For a defined categorical distinction in glioma, ROC/AUC can also describe how well a score separates the groups in this cohort.
3. **Interpret the results.** Use pathway signals and available annotations to explain what separates patients. In glioma, compare your map with the historical and modern classifications. In PDAC, make the case for whichever description the data support, including a continuous profile if no clear group boundaries emerge.

## 4. A practical starting point

1. **Make a patient inventory for glioma.** Start with the clinical and sample-quality tables. Match primary tumour samples from LGG and GBM to the RNA, methylation and slide files by TCGA patient barcode. Count unique patients with each assay, with both molecular assays and with all three inputs. Document exclusions and how you handle multiple samples or slides from one patient.
2. **Draw a first map.** On patients with both molecular assays, inspect the distribution of the RNA measurements, choose and record your preprocessing, and run PCA. Plot PC1 against PC2 with one dot per patient and label each axis with its share of RNA variance. Save this uncoloured plot so you can return to the same patients and coordinates when you add annotations.
3. **Ask what methylation adds.** Fit MOFA to RNA and methylation from those patients. Plot the variance explained by each factor in each assay. Choose one factor to investigate, compare its patient scores with the RNA PCs, and use its RNA gene weights to examine which pathways distinguish the two ends.
4. **Test for archetypes.** Start with the RNA PCA map and repeat the analysis on the MOFA map. Before adding diagnostic labels, use Hausser et al. to choose the dimensions and candidate geometries to test, such as a triangle in two dimensions or a tetrahedron in three. Fit the candidates and compare the fit with the null distribution from shuffled data. Then resample patients and plot the fitted vertices over the patient scatterplot. Does any geometry have both statistical support and reproducible vertex positions? Record your conclusion for each map. [Hausser et al.](https://doi.org/10.1038/s41467-019-13195-1) · [MESOMICS resampling example](https://github.com/IARCbioinfo/MESOMICS_data/blob/f127e82ce0ff37a218890514c63b0af9713fa327/phenotypic_map/MESOMICS/PhenotypicMap_MESOMICS.R#L45-L73)
5. **Interpret the variation you found.** Where a geometry is supported, estimate each patient's archetype proportions and ask which RNA pathways vary with each proportion. Where support is weak or the vertices move substantially across resamples, report that finding and ask which pathways vary along a PC or MOFA factor. In either case, compare how much measured RNA and methylation variance the continuous scores and a discrete grouping explain in the same patients. Include archetype proportions in that comparison wherever the fit supports them.
6. **Compare with the slides.** On patients with both molecular and slide data, plot a molecular score against a TITAN-derived score and quantify their association. The molecular score can be a PC, a MOFA factor or a supported archetype proportion. If you also find reproducible archetypes in an independently fitted TITAN map, ask whether the same patients are near the molecular and image extremes.
7. **Return to the cohort questions.** Add the glioma annotations to the maps you saved. Apply the same workflow to COAD and PDAC, using the cohort questions above to decide which comparisons belong in each report. Pick one finding and check how it changes under another reasonable analysis choice.

### Where to look in our papers and code

- **Prepare RNA and select variable genes (step 2).** Our TCGA mesothelioma script starts with raw counts and uses DESeq2’s variance-stabilising transformation. The course supplies an adjusted PanCanAtlas expression matrix, so skip the raw-count normalisation step. Inspect the supplied scale before deciding whether to log-transform. The feature-selection block shows how to rank genes by their variance across patients. Apply that idea within each cohort and justify how many genes you retain. [Raw-count example](https://github.com/IARCbioinfo/MESOMICS_data/blob/f127e82ce0ff37a218890514c63b0af9713fa327/phenotypic_map/TCGA/Preprocessing_TCGA.R#L36-L50) · [Gene filtering and variance ranking](https://github.com/IARCbioinfo/MESOMICS_data/blob/f127e82ce0ff37a218890514c63b0af9713fa327/phenotypic_map/TCGA/Preprocessing_TCGA.R#L52-L69)
- **Run RNA PCA (step 2).** MESOMICS used expression PCs as a second molecular map. For your own PCA in R, give `prcomp` a matrix with patients in rows and selected genes in columns. Centre each gene and decide whether to scale it to unit variance: scaling gives each retained gene equal variance, while centring alone preserves differences in variability. Inspect the scree plot and gene loadings before choosing which PCs to interpret. [MESOMICS Methods, “Pareto task identification”](https://pmc.ncbi.nlm.nih.gov/articles/PMC10101853/) · [R PCA options and worked examples](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/prcomp.html)
- **Prepare methylation for MOFA (step 3).** Our script starts with processed methylation matrices. It filters probes by their range across patients on the beta scale, then ranks CpGs by M-value variance within genomic regions. The course provides 450K beta values. Check missingness and decide which scale to use for feature selection and modelling. If you convert beta values to M-values, document how you handle values of zero and one. [Methylation inputs and probe filtering](https://github.com/IARCbioinfo/MESOMICS_data/blob/f127e82ce0ff37a218890514c63b0af9713fa327/phenotypic_map/TCGA/Preprocessing_TCGA.R#L71-L92) · [Variable CpG selection](https://github.com/IARCbioinfo/MESOMICS_data/blob/f127e82ce0ff37a218890514c63b0af9713fa327/phenotypic_map/TCGA/Preprocessing_TCGA.R#L94-L113)
- **Building the MOFA map (step 3).** Start where the MESOMICS script passes the assay matrices to MOFA. Check which dimension holds patients, follow one patient's factor scores out of the fitted model, then find the variance explained by each factor in each assay. For the course, supply RNA and 450K methylation as two views with patients in the same column order. Use the training tutorial to choose how to scale the views and how many factors to fit. Check convergence, then examine the variance explained in each view when choosing factors to interpret. [MOFA2 training tutorial in R](https://biofam.github.io/MOFA2/tutorials.html#getting-started-using-r) · [MOFA setup and score extraction in R](https://github.com/IARCbioinfo/MESOMICS_data/blob/f127e82ce0ff37a218890514c63b0af9713fa327/phenotypic_map/MESOMICS/PhenotypicMap_MESOMICS.R#L14-L43) · [Worked example of variance explained by factor](https://github.com/IARCbioinfo/MESOMICS_data/blob/f127e82ce0ff37a218890514c63b0af9713fa327/phenotypic_map/MESOMICS/PhenotypicMap_MESOMICS.md#compute-variance-explained-and-order-factors-based-on-total-r2)
- **Fitting and interpreting archetypes (steps 4–5).** Read “Pareto task identification” alongside the R code to see how MESOMICS used resampling to assess uncertainty in vertex positions. Then read “Interpretation of tumor archetypes” and ask how we used each patient's continuous archetype proportions and RNA expression to identify enriched pathways. [MESOMICS Methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC10101853/) · [ParetoTI fits and resampling in R](https://github.com/IARCbioinfo/MESOMICS_data/blob/f127e82ce0ff37a218890514c63b0af9713fa327/phenotypic_map/MESOMICS/PhenotypicMap_MESOMICS.R#L45-L73)
- **Comparing molecular variance explained (step 5).** Read MESOMICS Supplementary Methods §1.13.5 alongside Fig. 1a. Then trace one comparison in the lungNENomics Fig. 1g notebook from the selected patients through the gene-level models to the plotted percentage. The calculation is in commented R code just above the plotting commands. Use these examples to justify how you will compare representations on the same patients. [MESOMICS Supplementary Information](https://pmc.ncbi.nlm.nih.gov/articles/instance/10101853/bin/41588_2023_1321_MOESM1_ESM.pdf) · [lungNENomics Fig. 1g calculation](https://github.com/IARCbioinfo/MS_lungNENomics/blob/504d8ad5c57251202508b14ed59f6773d7f2eed2/Figures/Figure_1/Figure_1.Rmd#L204-L240)

## 5. Open questions

- When does adding DNA methylation change the molecular picture?
- Where are discrete groups informative, and what variation is still visible within them?
- If a molecular gradient reflects proliferation or immune infiltration, does a slide-derived score rank the same patients similarly?
- How well do the patterns you discover account for the glioma classifications?
- Which conclusions hold up when you change the features, axes or representation?

Before fitting, agree as a group on the main comparison and how you will judge it. Use the papers to justify your choices of preprocessing, axes, geometry and comparisons. In your presentation, include a cohort summary, plots that show individual patients and the fitted geometry where supported, and a quantitative comparison on clearly defined patients. Explain which observations support your interpretation and where another interpretation is plausible. Share your annotated code so another group could reproduce the analysis.
