This page summarise the methodology used during the project with a focus on __the parameters__ used in the different software.

The Content is organised following __the Project plan__ ([see Project Plan](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/0_Project-Introduction#project-planning)).

# Preprocessing

The first step in the project is the preprocessing Which means checking the quality of our data and also, if necessary, increase the quality of our data by trimming it.
 
## Reads Quality Control Before Trimming (FastQC + MultiQC)

Before doing any analysis, the reads have been quality checked using FastQC and MultiQC.

FastQC will evaluate the quality of the starting data to have an idea of what the reads look like. By doing so, future trimming plan and parameters can be assessed to have the best reads quality.

In detail, FastQC takes as input fastq files and outputs a report with graphic representations of the reads. 

The parameters used were:

* -f fastq: Raw Data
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

## Trimming (Trimmomatic)

The following part of the preprocessing is the trimming. The trimming consist of cutting out different part of the sequences to increase their quality (adapters and low quality reads). The project provides trimmed DNA reads but also untrimmed RNA reads, which will be trimmed using the Trimmomatic software.

The parameter used were: 
* Paired-end mode (PE)
* ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10
* LEADING:20
* TRAILING:20
* SLIDINGWINDOW:4:15
* MINLEN:50

Below is an example of the code used:
```
# Run the trimming software for site_D1_RNA

java -jar $TRIMMOMATIC_ROOT/trimmomatic.jar PE -threads 2 \
-trimlog ~/1MB462_GenomeAnalysis/02_Preprocessing/Trimming/Site_D1_RNA.trimlog \
-basein ~/1MB462_GenomeAnalysis/01_Raw_Data/RNA_untrimmed/Site_D1_RNA_1.fastq.gz \
~/1MB462_GenomeAnalysis/02_Preprocessing/Trimming/Site_D1_RNA_1.paired.trimmed.fastq.gz \
~/1MB462_GenomeAnalysis/02_Preprocessing/Trimming/Site_D1_RNA_1.unpaired.trimmed.fastq.gz \
~/1MB462_GenomeAnalysis/02_Preprocessing/Trimming/Site_D1_RNA_2.paired.trimmed.fastq.gz \
~/1MB462_GenomeAnalysis/02_Preprocessing/Trimming/Site_D1_RNA_2.unpaired.trimmed.fastq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 LEADING:20 TRAILING:20 SLIDINGWINDOW:4:15 MINLEN:50
```
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/320481f2422cb4cf212f341f760166b49f1fa752/scripts/02_Trimming_RNA_and_Quality%20Control_script.sh))

# Metagenome Assembly

The next step of the project plan consist of realising a metagenomic Assembly of the DNA reads using megahit as Assembler and Evaluate the Quality of the contigs produced.

## Assembly (Megahit)

The Assembly strategy chosen in this project was a single-sample metagenomic assembly, Which differ from the paper protocol. The choice of single-sample assembly was based on preserving specificity in sample contigs due to the high environmental divergence in the sample (oxic/hypoxic).

The parameter used were:
* --kmin-1pass
* --k-min 65
* --k-max 105
* --k-step 10

Below is an example of the code used:
```
# Run Metagenomic Assembly 
megahit --kmin-1pass --k-min 65 --k-max 105 --k-step 10 \
-1 ${DNA_Trimmed}/Site_D1_DNA_1.paired.trimmed.fastq.gz,\
${DNA_Trimmed}/Site_D3_DNA_1.paired.trimmed.fastq.gz \
-2 ${DNA_Trimmed}/Site_D1_DNA_2.paired.trimmed.fastq.gz,\
${DNA_Trimmed}/Site_D3_DNA_2.paired.trimmed.fastq.gz \
-o ${Output}/Assembly/Combined_Assembly/
```

The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/320481f2422cb4cf212f341f760166b49f1fa752/scripts/03_MetagenomeAssembly_script.sh))

## Assembly Evaluation (Quast)

An evaluation is then realised to check the quality by getting some statistics with the number of contigs, length of Assembly, N50, etc.

The software used for the evaluation is MetaQuast from Quast wich specialised in handling metagenomic data. For this analyse only the contigs are needed.

Below is an example of the code used:
```
# Run the assembly evalution 

metaquast.py ${Output}/Assembly/Combined_Assembly/final.contigs.fa \
-o ${Output}/Assembly_Evaluation/Combined_Evaluation -threads 2
```

The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/1be80ca82de53f0392785a0a2f2bd559fad3a4fb/scripts/03_MetagenomeAssembly_combined_script.sh))

# Binning


## DNA Mapping (BWA)


Below is an example of the code used:
```
# Run the DNA alignement

bwa mem -t 2 $tmpdir/Data/final.contigs.fa -p \
${Raw_DNA}/Site_D3_DNA_1.paired.trimmed.fastq.gz \
${Raw_DNA}/Site_D3_DNA_2.paired.trimmed.fastq.gz > $tmpdir/Combined_DNA_Raw_mapping_D3.sam

# Run Samtools to create BAM file

samtools sort $tmpdir/Combined_DNA_Raw_mapping_D3.sam \
-o $tmpdir/Combined_DNA_Sorted_mapping_D3.bam
```

The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/1be80ca82de53f0392785a0a2f2bd559fad3a4fb/scripts/04_DNA_Mapping_Combined_script.sh))

## Binning (Metabat)

```
# Run the binning software
# Create the depth files 

jgi_summarize_bam_contig_depths --outputDepth depth_Combined.txt \
${Mapped_DNA}/Combined_DNA_Sorted_mapping_D1.bam \
${Mapped_DNA}/Combined_DNA_Sorted_mapping_D3.bam

# Run MetaBat  

metabat2 -t 2 -i ${DNA_assembly}/Combined_Assembly/final.contigs.fa \
-a ${Output}/Bins/depth_Combined.txt -o ${Output}/Bins

```

## Binning Evaluation (CheckM)

```
# Check Quality

checkm lineage_wf -t 4 -x fa --reduced_tree $tmpdir/Bins/ \
$tmpdir/Results

```
# Functional Annotation (Prokkar) 

# Analysis of Expression level in different Bins/Taxa

## RNA Mapping (BWA) 

## Read Counting (HTSeq)

# Phylogenetic Placement (Phylophlan)

# Extra Analysis 

## Abundance of different organisms/bins

## Analysis of expression data of chosen gene groups 

