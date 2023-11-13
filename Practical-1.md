# Practical 1: Developing and deploying an open-source medical genomic bioinformatics workflow

- use the Nextflow DSL to run parallel, scalable analyses on High Performance Computing and cloud computing facilities
- reliance on conda and docker/singularity containers for reproducibility
- efficient use of github for open-source development and Continuous Integration automated tests

## Part I: Lecture

The slides are available [here](https://github.com/IARCbioinfo/medical_genomics_course/blob/773b89f62a81935db3588ed6b0d76d47d95f961d/Practical1/Medical_Genomics_TP1_Nextflow_alcalan_8Nov2023.pdf).

## Prerequisites
Nextflow and its dependencies should already be installed locally on your machine

### **Alternative: install software manually**
- Nextflow should already be installed in your machine. Otherwise, you can install it manually: type `wget -qO- https://get.nextflow.io | bash` or `wget https://github.com/nextflow-io/nextflow/releases/download/v23.10.0/nextflow-23.10.0-all -O nextflow`
- Intall fastqc, for example with the command line "conda install -c bioconda fastqc" (https://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc)
- Install salmon, for example with the command line "conda install -c bioconda salmon" (https://combine-lab.github.io/salmon/getting_started/)
- install multiqc, "conda install -c bioconda multiqc" (https://multiqc.info/)

### **Alternative 2: use a docker image with all dependencies**
- Launch a terminal
- Download the singularity container with all necessary software:
```
singularity pull docker://iarcbioinfo/medical_genomics_course:practical1
```

## Resources

For additional information, you can also have a look at the [official NextFlow tutorial](https://seqera.io/training/) (note that while they are related, questions are different from the that in this practical). And the official [Nextflow documentation](https://www.nextflow.io/docs/latest/index.html).


## Part II: using Nextflow
### Understanding Nextflow

**Question 1:** 

**a)** run the HelloWorld nextflow pipeline pipeline (note: requires a single command line)

**b)** What does each line of output mean?

**c)** Run the same command several times. What changes and why?

**d)** Run the same command with the "-resume" flag. What changes and what does it mean?

### How to use publicly available workflows?

**Question 2:**

**a)** Create a working directory, and clone inside it the github repository https://github.com/IARCbioinfo/data_test.git (command `git clone`). 

**b)** A data test set is particularly useful to develop bioinformatics tools. Can you explain why? 

**Question 3:**

**a)** Browse the repository https://github.com/IARCbioinfo/fastqc-nf for information on how to run the pipeline on some of the test data from https://github.com/IARCbioinfo/data_test

**b)** Run the pipeline.

**Expected outputs:**
```[4b/a37d19] process > fastqc_pretrim (NA06984_T_RG1) [100%] 3 of 3 ✔
[f9/f275c7] process > fastqc (NA06984_T_1.fastq)     [100%] 8 of 8 ✔
[9b/f34b11] process > multiqc (multiqc)              [100%] 1 of 1 ✔
```

**c)** Run the pipeline a second time with a different output folder. Why is it much faster?

## Part III: Create your first nextflow script

**Question 4:**</span> Create your first Nexflow script (with a simple text editor such as nano, vim, or emacs). 

Call it "HelloWorld.nf". This script should contain:

**a)** A parameter named *greeting* equal to "Hello world!" and a queue channel built from the previous parameter;

**b)** A "sayhello" process that includes:

    - An input declaration block taking a single variable parameter x
    - An output declaration block containing the standard output (stdout)
    - A shell block that should "echo" the value of variable x

**c)** A workflow that calls the sayhello process on the queue channel created in (a) and prints the result

**d)** Run this script

**Expected output:**

`[55/73b81a] process > SayHello (1) [100%] 1 of 1 ✔
Hello world!
`

## Part IV: Create a real pipeline
You will create a pipeline aiming at mapping RNAseq paired reads to a reference genome using the [Salmon](https://salmon.readthedocs.io/en/latest/) pseudo aligner.

<span style='color:#0000b3'>**Question 5:**</span>  Create a Nextflow script allowing indexing the reference genome with Salmon (see Salmon doc for usage).
Similarly to the script of Q4, the script should enable nextflow dsl2, and:

**a)** create a channel for the reference genome fasta file (see channel factory slides)

**b)** declare a process "buildIndex" that takes a reference channel as input and outputs the folder with transcript index created by salmon (see process slides for correct type declaration)

**c)** the process buildIndex should contain the directive `publishDir` to **copy** the output files in a folder named `index`

**d)** the process buildIndex should contain a shell directive that runs the salmon command (of the form `salmon index -t ref.fasta -i transcripts_index`, see Salmon doc)

**e)** test the script using the reference fasta file "17_7572000-7591000.fasta" from the "REF" folder of the "data_test" downloaded Q2.

**Expected outputs:**
```
N E X T F L O W  ~  version 21.04.0
Launching `Salmon.nf` [distracted_hawking] - revision: 4bef0a1a68
executor >  local (1)
[bd/bdca51] process > buildIndex [100%] 1 of 1 ✔
```
Additionally, the following folders should have been created:
```
index
└── transcripts_index
    ├── complete_ref_lens.bin
    ├── ctable.bin
    ├── ctg_offsets.bin
    ├── duplicate_clusters.tsv
    ├── info.json
    ├── mphf.bin
    ├── pos.bin
    ├── pre_indexing.log
    ├── rank.bin
    ├── refAccumLengths.bin
    ├── ref_indexing.log
    ├── reflengths.bin
    ├── refseq.bin
    ├── seq.bin
    └── versionInfo.json
```


<span style='color:#0000b3'>**Question 6:**</span>  Create a Nextflow script to quantify the sets of paired reads using Salmon:
Starting from the script of Q5,

**a)** Add a channel reading fastq file pairs (see channel factory slides) of the form "tumorA_1.fastq.gz" and "tumorA_2.fastq.gz"

**b)** Write a new process "quant"

**c)** Create an input section including the index, and the channel with reads pairs (be mindful of the input type)

**d)** The output files should be published in a directory named `expression`

**e)** Create a shell directive that runs the salmon command and outputs a directory named after the sample (of the form `salmon quant -i transcripts_index -l A -1 tumorA_1.fastq.gz -2 tumorA_2.fastq.gz -o tumorA`, see Salmon doc)

**f)** Update the workflow to run the quant process after the buildIndex process

**g)** Run the script on the fastq files in the "FASTQ" folder of "data_test"

**Expected outputs:**

```
N E X T F L O W  ~  version 21.04.0
Launching `Q6_Salmon.nf` [marvelous_hopper] - revision: 97de621fe6
executor >  local (3)
[47/5a6370] process > buildIndex [100%] 1 of 1, cached: 1 ✔
[8f/8ea465] process > quant (3)  [100%] 3 of 3 ✔
```

Additionally, the following folders should have been created:
```
expression/
├── NA06984_T
│   ├── aux_info
│   ├── libParams
│   └── logs
├── NA06984_T_RG1
│   ├── aux_info
│   ├── libParams
│   └── logs
├── NA06984_T_RG2
│   ├── aux_info
│   ├── libParams
│   └── logs
└── transcripts_quant
    ├── aux_info
    ├── libParams
    └── logs

```


<span style='color:red'>**Question 7:**</span> How many reads have been mapped for the sample NA06984_T_RG1?


<span style='color:#0000b3'>**Question 8:**</span>  Pimp your script:
Adapt your previous script (refer to the nextflow documentation):
**a)** to use either a user-supplied index or, if no parameter is supplied, to compute an index as previously (use "if{}else{}" statements)

**b)** Add cpus and memory directive in each process, that take a user supplied value

**c)** Add an output folder parameter

**d)** Add a process that aggregates the individual sample outputs into a single matrix file (look at the channel operators in the nextflow documentation for the appropriate one)

**e)** Save processes into individual scripts and use modules (see DSL2 nextflow documentation) to load them. What is the advantage of this strategy?