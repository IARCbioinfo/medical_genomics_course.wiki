# Practical 1: Developing and deploying an open-source medical genomic bioinformatics workflow

- use the Nextflow DSL to run parallel, scalable analyses on High Performance Computing and cloud computing facilities
- reliance on conda and docker/singularity containers for reproducibility
- efficient use of github for open-source development and Continuous Integration automated tests

## Part I: Lecture

The slides are available [here](https://github.com/IARCbioinfo/medical_genomics_course/blob/main/Medical_Genomics_TP1_Nextflow_alcalan_23Nov2020.pdf).

## Prerequisites
- Launch a terminal
- Download the singularity container with all necessary software:
```
singularity pull docker://iarcbioinfo/medical_genomics_course:practical1
```
Start a shell within the container:
```
singularity shell medical_genomics_course_practical1.sif
```

**Note: if you want a particular folder to be visible within singularity (in particular shared drives not in your working computer), use the singularity option "-B path:/mnt"**, where path is the original path of the folder in your computer, and /mnt is the location you will see within the singularity container

### **Alternative: install software manually**
- Install nextflow: type `wget -qO- https://get.nextflow.io | bash`
- Intall fastqc (https://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc)
- Install salmon (https://combine-lab.github.io/salmon/getting_started/)

## Resources

You can have a look at the [NextFlow tutorial](https://seqera.io/training/). And the official [Nextflow documentation](https://www.nextflow.io/docs/latest/index.html), in particular that related to the [DSL2 syntax](https://www.nextflow.io/docs/latest/dsl2.html#).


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

**b)** Run the pipeline (note: you do not need to specify "-profile singularity" if you are running nextflow from the singularity container).

**Expected outputs:**
```[4b/a37d19] process > fastqc_pretrim (NA06984_T_RG1) [100%] 3 of 3 ✔
[f9/f275c7] process > fastqc (NA06984_T_1.fastq)     [100%] 8 of 8 ✔
[9b/f34b11] process > multiqc (multiqc)              [100%] 1 of 1 ✔
```


## Part III: Create your first nextflow script

**Question 4:**</span> Try to create your first Nexflow script. 

Call it "HelloWorld.nf". This script should contain, in addition to the `nextflow.enable.dsl=2` line specifying that we will use the newest version of the language:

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

## Part V: Process the lung tumor data from Lhadda et al. 2019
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
