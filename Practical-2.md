# Practical 2: Performing a multi-omic analysis of cancer data with R
- performing uni-omic and multi-omic molecular classifications
- interpreting the results and finding clinical implications

# Intro
The slides, along with the relevant slides from lecture 2 are available [here](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_TP2_MOFA2_alcalan_2Dec2020.pdf).

## Prerequisites
- R (v>=4.0) and python (v>3.0) installed
- [MOFA+ installed](https://biofam.github.io/MOFA2/installation.html)
- [DESeq2 installed](http://bioconductor.org/packages/release/bioc/html/DESeq2.html)
- the annotation package [illuminahumanmethylationepicanno.ilm10b4.hg19 installed](http://bioconductor.org/packages/release/data/annotation/html/IlluminaHumanMethylationEPICanno.ilm10b4.hg19.html)

### conda install
If you want, to avoid conflicts with your existing R version and packages, you can use conda. 

1. First, check that the environment was not already created:

`conda env list`

if there is already an environment mofa2_tp2, you can directly activate it and you can start the practical
 `conda activate nf_tp1`

2. Otherwise, create an environment

`conda create -n mofa2_tp2`

3. Activate it
 `conda activate mofa2_tp2`

4. Install the R packages
```
conda install -c bioconda -c conda-forge bioconductor-mofa2 bioconductor-deseq2 bioconductor-illuminahumanmethylationepicanno.ilm10b4.hg19
```

5. Install the python packages

```
pip install mofapy2
```

### Use rstudio cloud
On https://rstudio.cloud/, login and create a session

```
install.packages("reticulate")
library(reticulate)
py_discover_config()
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("MOFA2")
system("pip install mofapy2")
```
To retrieve the data for the practical, you can type inside your rstudio session:
```
system("git clone https://github.com/IARCbioinfo/medical_genomics_course")
```

### Check MOFA2 install
Tu make sure that MOFA2 is well installed with all dependencies, you can run the simple code from the help from the `run_mofa` function:
```
library(MOFA2)
file <- system.file("extdata", "test_data.RData", package = "MOFA2")
load(file)
# Create the MOFA object
MOFAmodel <- create_mofa(dt)
# Prepare the MOFA object with default options
MOFAmodel <- prepare_mofa(MOFAmodel)
# Run the MOFA model
MOFAmodel <- run_mofa(MOFAmodel)
```


## Steps
### Getting everything ready
Get the clinical data and the methylation data: https://drive.google.com/drive/folders/1-b39__wIc8yQVBUaN8NNQCDIRQmW8BHd?usp=sharing

**1** Load the csv files using **read.table** function with `sep = ","` as argument. Load the txt files using the same function but setting `sep = "\t"`.

e.g. 
```
Data.Clin=read.table("Data.Clin.txt", header = TRUE, sep = "\t")
Manifest.hg38 = read.delim("Manifest_hg38.txt") 3
Manifest.hg38$UCSC_RefGene_Name = as.character(Manifest.hg38$UCSC_RefGene_Name)```
D_met=read.table("NormalisedFilteredMTable_noInf.csv", header = TRUE, sep = ",")
rownames(D_met)=D_met$X
D_met=D_met[,-1]
colnames(D_met)=sapply(colnames(D_met), function(x) as.character(Data.Clin$Sample_ID[which(as.character(Data.Clin$Meth_ID) == x)]))

D_beta=read.table("NormalisedFilteredBetaTable.csv",header = TRUE, sep = ",")
rownames(D_beta)=D_beta$X
D_beta=D_beta[,-1]
colnames(D_beta)=sapply(colnames(D_beta), function(x) as.character(Data.Clin$Sample_ID[which(as.character(Data.Clin$Meth_ID) == x)]))

Gene_exp = read.csv("gene_FPKM_matrix.csv",row.names = 1)
colnames(Gene_exp) = sapply(strsplit(colnames(Gene_exp),"FPKM."),"[[",2)
expr_all = read.csv("gene_count_matrix_1pass.csv",row.names = 1)
```

**2** Check the objects you just created by using **head** and **dim** functions.

Get the expression data: https://github.com/IARCbioinfo/medical_genomics_course/tree/main/Data_TP2 

<span style='color:#0000b3'>**Question 1: RNA-seq pre-processing**</span> 

**a)** Using the FPKM matrix, select in the raw read count matrix only the genes for which there is at least 1 FPKM difference across the samples. What is the interest of such early filtering? 

e.g.
- `FPKM.diff = apply(Gene_exp,1,max,na.rm=TRUE) - apply(Gene_exp,1,min,na.rm=TRUE)`
- `names(FPKM.diff) = rownames(Gene_exp)`
- `FPKM.diff = FPKM.diff[which(FPKM.diff >= 1)]`
- `expr_all = expr_all[which(rownames(expr_all) %in% names(FPKM.diff)),]`

**b)** Using the **DESeq2** package, generate an expression matrix with normalised read counts using the variance stabilisation transformation. Use: **DESeqDataSetFromMatrix**, **varianceStabilizingTransformation** functions with design argument "~1". Use **assay** function to convert the varianceStabilizingTransformation object into a data.frame.

WARNING: remove sex chromosomes genes before doing the normalisation by using the annotations from:
- `library(IlluminaHumanMethylationEPICanno.ilm10b4.hg19)`
- `sexcpgs = rownames(Locations)[Locations$chr %in% c("chrX","chrY","chrM")]`
- `expr_annot = read.table("SRR7646229_pass1_gene_abund.tab",header = T,sep = "\t")[,1:6]`
- `expr_annot$Reference` gives for each gene the related chromosome

e.g.
- `deseqexpr = DESeqDataSetFromMatrix(expr_all, colData = data.frame(colnames(expr_all)), design = ~1, tidy = F)`
- `annot_ordered = expr_annot[sapply( rownames(deseqexpr), function(x) which(expr_annot$Gene.ID==x)[1] ),]`
- `deseqexpr_nosex = deseqexpr[!annot_ordered$Reference %in% c("chrM","chrX","chrY"),]`
- `vstexpr_nosex = varianceStabilizingTransformation(deseqexpr_nosex,blind = T)`
- `vstexpr_nosex = assay(vstexpr_nosex)`

**c)** From the resulting matrix, select the 5,000 most variable genes.
```
vv = apply(vstexpr_nosex,1,var)
cv = cumsum(sort(vv,decreasing = T))/sum(vv)
vstexpr_nosex = vstexpr_nosex[order(match(rownames(vstexpr_nosex),names(cv))),]
D_expr_redB = vstexpr_nosex[1:5000,]
```
<span style='color:#0000b3'>**Question 2: 450K methylation arrays pre-processing**</span> 

**a)** Using the beta-value matrix, create an M-values matrix by selecting in the M-value matrix only the probes for which there is at least a 0.1 beta-value range across the samples. What is the difference between beta-values and M-values? 

e.g.
- `Beta.diff = apply(D_beta,1,max,na.rm=TRUE) - apply(D_beta,1,min,na.rm=TRUE)`
- `names(Beta.diff) = rownames(D_beta)`
- `Beta.diff = Beta.diff[which(Beta.diff >= 0.1)]`
- `D_met_red = D_met[which(rownames(D_met) %in% names(Beta.diff)),]`

**b)** Subdivide the resulting M-value matrix into three matrices according to the regulatory association of each probes using the Manifest annotation file. 

e.g.
- `D_met.pro = D_met_red[which(rownames(D_met_red) %in% as.character(Manifest.hg38$IlmnID[which(Manifest.hg38$class == "Promoter")])),]`
- `D_met.bod = D_met_red[which(rownames(D_met_red) %in% as.character(Manifest.hg38$IlmnID[which(Manifest.hg38$class == "Body")])),]`
- `D_met.enh = D_met_red[which(rownames(D_met_red) %in% as.character(Manifest.hg38$IlmnID[which(Manifest.hg38$class == "Enhancer")])),]`

**c)** From the resulting M-value matrices, get the 5,000 most variable probes.

e.g. For promoter methylation:
- `vv = apply(D_met.pro,1,var)`
- `cv = cumsum(sort(vv,decreasing = T))/sum(vv)`
- `D_met.pro = D_met.pro[order(match(rownames(D_met.pro),names(cv))),]`
- `D_met.proB = D_met.pro[1:ifelse(nrow(D_met.pro) > 5000, 5000, nrow(D_met.pro)),]`

<span style='color:#0000b3'>**Question 3: Create a MOFA object**</span> 

**a)** For all the omic data sets, create matrices, with samples as columns and features as rows, containing the same samples and make sure they are added in the same order. Of note, if one omic data is not available for one sample, add this sample in the corresponding matrix with NA. 

One way can be to create empty matrices full of NA and then, add the values of samples which do have values in the methylation matrices...

```
RNA.Meth.samples = sort(unique(c(colnames(D_expr_redB),colnames(D_met.proB)))) #make a vector with all the cohort samples
D_expr_redB = D_expr_redB[,order(match(colnames(D_expr_redB),RNA.Meth.samples))]
D_exprB_MOFA = as.matrix(D_expr_redB)
dim(D_exprB_MOFA)

D_met.proB_MOFA = matrix(NA,nrow(D_met.proB),length(which(!RNA.Meth.samples%in%colnames(D_met.proB))),dimnames = list(rownames(D_met.proB),RNA.Meth.samples[which(!RNA.Meth.samples%in%colnames(D_met.proB))]))
D_met.proB_MOFA = as.data.frame(D_met.proB_MOFA)
D_met.proB_MOFA = cbind(D_met.proB,D_met.proB_MOFA)
D_met.proB_MOFA = D_met.proB_MOFA[,order(match(colnames(D_met.proB_MOFA),RNA.Meth.samples))]
D_met.proB_MOFA = as.matrix(D_met.proB_MOFA)

D_met.bodB_MOFA = matrix(NA,nrow(D_met.bodB),length(which(!RNA.Meth.samples%in%colnames(D_met.bodB))),dimnames = list(rownames(D_met.bodB),RNA.Meth.samples[which(!RNA.Meth.samples%in%colnames(D_met.bodB))]))
D_met.bodB_MOFA = as.data.frame(D_met.bodB_MOFA)
D_met.bodB_MOFA = cbind(D_met.bodB,D_met.bodB_MOFA)
D_met.bodB_MOFA = D_met.bodB_MOFA[,order(match(colnames(D_met.bodB_MOFA),RNA.Meth.samples))]
D_met.bodB_MOFA = as.matrix(D_met.bodB_MOFA)

D_met.enhB_MOFA = matrix(NA,nrow(D_met.enhB),length(which(!RNA.Meth.samples%in%colnames(D_met.enhB))),dimnames = list(rownames(D_met.enhB),RNA.Meth.samples[which(!RNA.Meth.samples%in%colnames(D_met.enhB))]))
D_met.enhB_MOFA = as.data.frame(D_met.enhB_MOFA)
D_met.enhB_MOFA = cbind(D_met.enhB,D_met.enhB_MOFA)
D_met.enhB_MOFA = D_met.enhB_MOFA[,order(match(colnames(D_met.enhB_MOFA),RNA.Meth.samples))]
D_met.enhB_MOFA = as.matrix(D_met.enhB_MOFA)

```
**b)** Check that each data set distribution approximately follows a Gaussian distribution. Why is this assumption important?
```
par(mfrow=c(2,2),mar = rep(2, 4))
plot(density(as.matrix(D_expr_redB)), xlab="Gene expression (nrc)", ylab="Frequency", main=paste0("Density on RNA-seq data (n=", ncol(D_expr_redB)-1, " ; N=", nrow(D_expr_redB), ")"))
plot(density(as.matrix(D_met.proB), na.rm=T, from=min(D_met.proB, na.rm=T)), xlab="CpGs methylation (M-values)", ylab="Frequency", main=paste0("Density on MetPro data (n=", ncol(D_met.proB), " ; N=", nrow(D_met.proB), ")"))
plot(density(as.matrix(D_met.bodB), na.rm=T, from=min(D_met.bodB, na.rm=T)), xlab="CpGs methylation (M-values)", ylab="Frequency", main=paste0("Density on MetBod data (n=", ncol(D_met.bodB), " ; N=", nrow(D_met.bodB), ")"))
plot(density(as.matrix(D_met.enhB), na.rm=T, from=min(D_met.enhB, na.rm=T)), xlab="CpGs methylation (M-values)", ylab="Frequency", main=paste0("Density on MetEnh data (n=", ncol(D_met.enhB), " ; N=", nrow(D_met.enhB), ")"))
dev.off()
```

**c)** Using the **create_mofa** function, create a MOFA object containing the resulting data sets.

### Training the model

<span style='color:#0000b3'>**Question 4: MOFA run settings and training the MOFA model**</span> 

**a)** By using **get_default_xxx_options** functions, set the data, model, and training options to the default values except for the number of factors, choose 5 factors and the convergence mode, choose “slow” mode. 

**b)** Using the **prepare_mofa** function, prepare the created MOFA object for proper training.

**c)** Run MOFA using the **run_mofa** function and save the resulting MOFA model locally.

### Quality control
<span style='color:#0000b3'>**Question 5: MOFA run quality controls**</span> 

**a)** Using the **plot_variance_explained** function, get the contribution of each data set in the MOFA axes definition. Write a short description about the resulting plot. 

**b)** Check for outliers on all the MOFA axes, in your opinion, which axes should be removed from the downstream analyses? What can be the cause of such outliers?

**c)** Using the **plot_factors_cor** function, assess the uniqueness of each MOFA axis. What would you do if some factors were highly correlated?

<span style='color:#0000b3'>**Bonus question: Comparison with uni-omic unsupervised analyses**</span> 

**a)** Using the **ade4** package, perform PCA using, first, RNA-seq data (PCA-exp) and second, DNA methylation data (PCA-meth). 

**b)** Compare the resulting PCA-exp and PCA-meth with MOFA. Complete your quality control on MOFA.

### Analysis and interpretation
<span style='color:#0000b3'>**Question 6: Downstream analyses - part 1**</span> 

**a)** Which parameter drives the MOFA latent factors (LFs) order? Plot the LF1-LF2 space and describe the distribution of the samples. 

**b)** Using the **umap** package, compare your first observation of the LF1-LF2 space with umap using the 10 first LFs defined by MOFA.

**c)** Using **plot_weights** function, identify the 10 genes for which the expression data contribute the most to LF1 and LF2, respectively. What are the top 10 enhancer CpGs contributing the most to LF1? Give the related genes using the Manifest file.

**d)** Using the GOrilla web page and the RNA-seq data set, perform a GSEA giving the most contributing pathways to the LF1 and LF2 definition, respectively. What are the common pathways?

<span style='color:#0000b3'>**Question 7: Downstream analyses - part 2**</span> 

**a)** In a table, provide the statistical association test results between clinical annotations given in the Clinical table and the 10 LFs defined by MOFA. Don’t forget the multiple-testing correction. Which clinical associations can you underline? 

**b)** Using k-means clustering, identify the clusters of samples in the LF1-LF2 space. What kind of supervised analyses can be used to characterise these groups of samples?

<span style='color:#0000b3'>**Bonus question: Downstream analyses - bonus**</span> 

**a)** Identify COSMIC genes, highly involved in the definition of LF1 and LF2 by their expression data using **plot_weights** function. 

**b)** Using the **DESeq2** package, perform a differential expression analyses on two of the clusters you identify in Question 7. What are the COSMIC genes in common between the list of differentially expressed genes and the one identified in point **a)**?

## Resources
- [MOFA article](https://www.embopress.org/doi/full/10.15252/msb.20178124) and [MOFA+ article](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02015-1)
- [MOFA+ R vignette](https://bioconductor.org/packages/devel/bioc/vignettes/MOFA/inst/doc/MOFA.html)
- [MOFA slack channel](https://join.slack.com/t/mofahelp/shared_invite/enQtMjcxNzM3OTE3NjcxLWNhZmM1MDRlMTZjZWRmYWJjMGFmMDkzNDBmMDhjYmJmMzdlYzU4Y2EzYTI1OGExNzM2MmUwMzJkZmVjNDkxNGI), with very responsive developers and a very active community