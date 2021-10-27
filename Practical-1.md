# Practical 1: Developing and deploying an open-source medical genomic bioinformatics workflow

- use the Nextflow DSL to run parallel, scalable analyses on High Performance Computing and cloud computing facilities
- reliance on conda and docker/singularity containers for reproducibility
- efficient use of github for open-source development and Continuous Integration automated tests

## Lecture

The slides are available [here](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_TP1_Nextflow_alcalan_23Nov2020.pdf).

## Prerequisites
- Launch a terminal
- Download the singularity container with all necessary software:
```
singularity pull docker://iarcbioinfo/medical_genomics_course:practical1
```

### **Alternative 1: install software manually**
- Install nextflow: type `wget -qO- https://get.nextflow.io | bash`



## Resources

You can have a look at the [NextFlow tutorial](https://seqera.io/training/). And the official [Nextflow documentation](https://www.nextflow.io/docs/latest/index.html), in particular that related to the [DSL2 syntax](https://www.nextflow.io/docs/latest/dsl2.html#).


## Understanding Nextflow

**Question 1:** 

**a)** run the HelloWorld nextflow pipeline pipeline (note: does not require any download)

**b)** What does each line of output mean?

**c)** Run the same command several times. What changes and why?

**d)** Run the same command with the "-resume" flag. What changes and what does it mean?

## How to use publicly available workflows?

**Question 2:**

**a)** Create a working directory, and clone inside it the github repository https://github.com/IARCbioinfo/data_test.git (command `git clone`). 

**b)** A data test set is particularly useful to develop bioinformatics tools. Can you explain why? 

**Question 3:**

**a)** Browse the repository https://github.com/IARCbioinfo/fastqc-nf for information on how to run the pipeline using singularity on some of the test data from https://github.com/IARCbioinfo/data_test

**b)** Run the pipeline.

**Expected outputs:**
```[4b/a37d19] process > fastqc_pretrim (NA06984_T_RG1) [100%] 3 of 3 ✔
[f9/f275c7] process > fastqc (NA06984_T_1.fastq)     [100%] 8 of 8 ✔
[9b/f34b11] process > multiqc (multiqc)              [100%] 1 of 1 ✔
Completed at: 24-nov.-2020 11:06:06
Duration    : 3m 15s
CPU hours   : (a few seconds)
Succeeded   : 9
```
*Note: singularity pull takes some time*

## Create your first nextflow script

**Question 3:**</span> Try to create your first Nexflow script. 

Call it "HelloWorld.nf". This script should contain:

**a)** A parameter named *greeting* equal to "Hello world!" and a queue channel built from the previous parameter;

**b)** A process that includes:
    - An input declaration block built from the queue channel
    - An output declaration block that creates a channel from the outputs of the "echo" command
    - A bash process that should "echo" the input channel's value
    - The output channel must be printed

**c)** Run this script with the command line: `nextflow run HelloWorld.nf`. 

**Expected output:**

`[55/73b81a] process > SayHello (1) [100%] 1 of 1 ✔
Hello world!
`

## Create your own pipeline
You will create a pipeline aiming at mapping RNAseq paired reads to a reference genome.

<span style='color:#0000b3'>**Question 4:**</span>  [Salmon](https://salmon.readthedocs.io/en/latest/) will be used as a pseudo aligner tool.
<ol>
<li> Create an `environment.yml` file specifying the Salmon dependency (see the anaconda cloud at https://anaconda.org/ to find available packages, versions, and their corresponding conda channels). 
<li> To use the command <code>-profile conda</code>, you should create a <code>nextflow.config</code> file.
</ol>



<span style='color:#0000b3'>**Question 5:**</span>  Create a Nextflow script allowing indexing the reference genome with Salmon (see Salmon doc for usage).

**a)** Use the directive `publishDir` to **copy** the output files in a folder named `INDEX`;

**b)** The input declarative block targets the reference genome file;

**c)** The output declarative block creates a channel receiving the outputs from Salmon.

<span style='color:#0000b3'>**Question 6:**</span>  Create a Nextflow script to quantify the sets of paired reads using Salmon:

**a)** Write a new process in the previous script;

**b)** Create an input section including the index and the reads;

**c)** Create a directive specifying the number of threads (CPUs) to use;

**d)** The output files should be in a directory named `Quantification`

**Expected outputs:**

```
N E X T F L O W  ~  version 20.10.0
Launching `Salmon.nf` [lethal_wright] - revision: 6507edfc84
executor >  local (3)
[26/346a47] process > index       [100%] 1 of 1 ✔
[fa/2c458b] process > quantif (1) [100%] 3 of 3 ✔
```
<span style='color:red'>**Question 7:**</span> How many reads have been mapped for the sample NA06984_T_RG1?

## Process the lung tumor data from Lhadda et al. 2019
You will adapt the previous pipeline to quantify RNAseq from dataset [SRP156394](https://www.ncbi.nlm.nih.gov/sra?term=SRP156394)

<span style='color:#0000b3'>**Question 8:**</span>  Create a Nextflow script to quantify the sets of paired reads from an SRA dataset using Salmon:

**a)** Download a pre-built partial decoy transcriptome reference (see salmon documentation) into an appropriate folder

**b)** Adapt your previous script to use this index instead of generating a new one

**c)** Ensure that the work directory is set to a folder appropriate for handling large data

**d)** Adapt the Channel to retrieve data directly from SRA (restrict to a few files; students can use different ones)

**e)** Run!

<span style='color:#0000b3'>**Question 9:**</span>  Check the work directory during runtime
- where are the files downloaded?
- how can we access the current output (stdout) of the salmon run? how many fragments have been processed so far?
- what is the current resource usage (memory and cpu) on your machine? 

