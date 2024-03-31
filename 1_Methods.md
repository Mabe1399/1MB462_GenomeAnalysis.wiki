This page summarise the methodology used during the project with a focus on the parameters used in the different software but also a short biological explanation and reasoning of using said parameters.

The Content is organised following the Project plan (see Introductions).

# Preprocessing
 
## Reads Quality Control Before Trimming (FastQC + MultiQC)


```
# DNA trimmed quality control
fastqc -o ~/1MB462_GenomeAnalysis/02_Preprocessing/Quality_Control/DNA_Trimmed \
-t 2 ~/1MB462_GenomeAnalysis/01_Raw_Data/DNA_trimmed/*.trimmed.fastq.gz

multiqc ~/1MB462_GenomeAnalysis/02_Preprocessing/Quality_Control/DNA_Trimmed -p
```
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

