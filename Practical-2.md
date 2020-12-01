# Practical 2: Performing a multi-omic analysis of cancer data with R
- performing uni-omic and multi-omic molecular classifications
- interpreting the results and finding clinical implications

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
- RNA-seq preprocessing
- DNA Methylation preprocessing
- MOFA object creation
- MOFA run settings

### Training the model
- MOFA run

### Quality control
- MOFA variation explained
- MOFA LF outliers
- MOFA factors QC

### Analysis and interpretation
- MOFA plot LF1-LF2
- MOFA LFs weights
- LFs and clinical data
- Clustering
- GSEA


## Resources
- [MOFA article](https://www.embopress.org/doi/full/10.15252/msb.20178124) and [MOFA+ article](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02015-1)
- [MOFA+ R vignette](https://bioconductor.org/packages/devel/bioc/vignettes/MOFA/inst/doc/MOFA.html)
- [MOFA slack channel](https://join.slack.com/t/mofahelp/shared_invite/enQtMjcxNzM3OTE3NjcxLWNhZmM1MDRlMTZjZWRmYWJjMGFmMDkzNDBmMDhjYmJmMzdlYzU4Y2EzYTI1OGExNzM2MmUwMzJkZmVjNDkxNGI), with very responsive developers and a very active community