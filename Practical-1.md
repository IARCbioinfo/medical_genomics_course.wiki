# Practical 1: Developing and deploying an open-source medical genomic bioinformatic workflow

- use the Nextflow DSL to run parallel, scalable analyses on High Performance Computing and cloud computing facilities
- efficient use of github for open-source development and Continuous Integration automated tests
- reliance on conda and docker/singularity containers for reproducibility

## Prerequisites
**Case 1: You are on an INSA machine**
<ol>
<li> Create a conda environment eg. `conda create -n nf_tp1`
<li> Install Nextflow through the following command: `conda install -c bioconda nextflow`
<li> Install Singularity such as: `conda install -c conda-forge singularity`
</ol>

*What is [singularity]https://sylabs.io/guides/3.6/user-guide/?* 

**Case 2: You are working locally on your own Linux machine**
<ol>
<li> Check your version of java: `java version`
    + If you don't have java or if you have a version lower than 8 please run the following command: `sudo apt-get install openjdk-8-jre`
<li> If you have anaconda or (miniconda) continue the setup process following the instructions given for the first case.
    Otherwise install miniconda:
    <ol>
    <li>Download miniconda: `wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh`
    <li> Install miniconda eg. `bash /home/username/miniconda.sh`
    <li> Export the path eg. `export PATH=$PATH:/miniconda3/bin` (or edit the .bashrc file)
    <li> Init conda: `conda init`
    <li> Restart a new terminal and continue the setup process with the instructions given for the first case
    </ol>
</ol>
- [Nextflow installed](https://www.nextflow.io/docs/latest/getstarted.html)

