This page summarise the methodology used during the project with a focus on __the parameters__ used in the different software but also a short __biological explanation__ and reasoning of using said parameters.

The Content is organised following __the Project plan__ ([see Introductions](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/0_Project-Introduction)).

# Preprocessing

The first step in the project is the preprocessing Which means checking the quality of our data and also , if necessary, increase the quality of our data by trimming it.
 
## Reads Quality Control Before Trimming (FastQC + MultiQC)

Before doing any analysis, the reads have been quality checked using FastQC and MultiQC.

FastQC will evaluate the quality of the starting data to have an idea of what the reads look like. By doing so, future trimming plan and parameters can be assessed to have the best reads quality.

In detail, FastQC takes as input fastqc files and outputs a report with graphic representations of the reads. 

The parameters used were:

* -f fastqc: Raw Data
* -t number of threads (core): 2
* -o output path

Below is an example of the code used:
```
# DNA trimmed quality control
fastqc -o ~/1MB462_GenomeAnalysis/02_Preprocessing/Quality_Control/DNA_Trimmed \
-t 2 ~/1MB462_GenomeAnalysis/01_Raw_Data/DNA_trimmed/*.trimmed.fastq.gz

multiqc ~/1MB462_GenomeAnalysis/02_Preprocessing/Quality_Control/DNA_Trimmed -p
```

The actual script can be found here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/main/scripts/02_Quality_Control_Before_RNA_Trimming_script.sh)).

The Quality Control as been realised in the already trimmed DNA and the Non-trimmed RNA Which gave us the following result: 

__DNA trimmed:__



## Trimming (Trimmomatic)


# Metagenome Assembly

## Assembly (Megahit)

## Assembly Evaluation (Quast)

# Binning

## DNA Mapping (BWA)

## Binning (Metabat)

## Binning Evaluation (CheckM)

# Functional Annotation (Prokkar) 

# Analysis of Expression level in different Bins/Taxa

## RNA Mapping (BWA) 

## Read Counting (HTSeq)

# Phylogenetic Placement (Phylophlan)

# Extra Analysis 

## Abundance of different organisms/bins

## Analysis of expression data of chosen gene groups 

