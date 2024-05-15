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

A metagonomic assembly consist of assembling the DNA reads into contigs which theoretically each of them should represent the different species genomes found in the samples. The Assembler used in the Project is Megahit, an assembler specifically designed to deal with large and complex metagenomic data using a succinct de Bruijn graphs (compressed version of the de Bruijn graph). 
A detailed explanation of the Megahit Assembler is seen in the result ([see Result](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#metagenome-assembly)).

To assess the best way to make the assembly, two different methods have been realised:

* A co-Assembly, which pool all the samples DNA reads (Site D1 and D3) in the same Assembly which increase the number of reads used.

* Two single Assembly, which allows to keep specificity by samples especially environment (oxic/hypoxic) specific strains but have lower number of reads to work with.

Both methods were used using the same parameters.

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

After the Assembly, an evaluation is then realised to check the quality and compare between the best methodology by getting some statistics with the number of contigs, length of Assembly, N50, etc.

The software used for the evaluation is MetaQuast from Quast wich specialised in handling metagenomic data. For this analyse only the contigs are needed.

The parameters used were:

* Assembled contigs: final.contigs.fa
* -t number of threads (core): 2
* -o output path

Below is an example of the code used:
```
# Run the assembly evalution 

metaquast.py ${Output}/Assembly/Combined_Assembly/final.contigs.fa \
-o ${Output}/Assembly_Evaluation/Combined_Evaluation -threads 2
```

The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/1be80ca82de53f0392785a0a2f2bd559fad3a4fb/scripts/03_MetagenomeAssembly_combined_script.sh))

# Binning

After Assembling the contigs in the metagenomic assembly and comparing the two different methodology the co-Assembled Assembly has been selected ([see results](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#metagenome-assembly)). 

A binning has to be made to separate the different contigs in bins which can theoretically represent species found in the samples.

## DNA Mapping (BWA)

Before realising the Binning, some complement information has to be assessed to increase the accuracy of the binning like coverage (Depth) of the reads. 

To do so, a DNA Mapping (reads against the Assembled contigs) has been made.

The parameters used were:

* -i Assembled contigs: final.contigs.fa
* -i DNA reads: Raw Data
* -t number of threads (core): 2
* -o output path: sam file then converted to bam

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

After getting the complement information needed, the actual Binning has been realised.

The parameters used were:

For the depth_Combined.txt file creation:

* -i Bam file: Mapped DNA reads
* -o output file: depth_Combined.txt

For the binning:

* -i Assembled contigs: final.contigs.fa
* -a Depth information: depth_Combined.txt
* -t number of threads (core): 2
* -o output path : Bins

Below is an example of the code used:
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
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/bfb8e57982b0f656df5111db54b4c04fd6cfdccb/scripts/04_Binning_Evaluation_script.sh))

## Binning Evaluation (CheckM)

The bins produced have been evaluated using CheckM to get some valuable information (contamination, completeness and preliminary organism estimation). This evaluation allows to select the best possible bins.

The parameters used were:

* -i Bins path
* -x type of file: fa
* --reduced_tree
* -t number of threads (core): 4
* -o output path

Below is an example of the code used:
```
# Check Quality

checkm lineage_wf -t 4 -x fa --reduced_tree $tmpdir/Bins/ \
$tmpdir/Results
```
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/bfb8e57982b0f656df5111db54b4c04fd6cfdccb/scripts/04_Binning_Evaluation_script.sh))

# Functional Annotation (Prokka) 

After realising the bins, they can be annotated.

The annotating software used in the project is Prokka, Here we don't have to run any particular parameter apart from the mandatory ones.

Below is an example of the code used:
```
# Run Prokka for Annotation

prokka --outdir $Output/Bins_5 --prefix Bins_5 $Bins/Bins_5.fa

```
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/a950d19eaa23e32518de37cca7efbbe31e4de13a/scripts/05_Functional_Annotation_script.sh))

# Analysis of Expression level in different Bins/Taxa

The next step is made to be able to differentiate the expression level of the gene in each bin between the oxic and hypoxic environment.

To do so, the RNA reads are mapped against the Annotated Bin and counted.

## RNA Mapping (BWA) 

The previously trimmed RNA reads have been mapped using BWA against the Bin.
The SAM files are finally converted to BAM files using Samtools.

The parameters used were:

* -i Bins: Bin*.fa
* -i RNA reads: Raw Data
* -t number of threads (core): 2
* -o output path: sam file then converted to bam

Below is an example of the code used:
```
# Run the RNA alignement

bwa index $x 

bwa mem -t 2 $x -p \
${Trimmed_RNA}/Site_D1_RNA_1.paired.trimmed.fastq.gz \
${Trimmed_RNA}/Site_D1_RNA_2.paired.trimmed.fastq.gz > ${x}_D1.sam

# Run Samtools to create BAM file

samtools sort ${x}_D1.sam \
-o ${x}_D1.bam 
```
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/a950d19eaa23e32518de37cca7efbbe31e4de13a/scripts/06_RNA_Mapping_script.sh))

## Read Counting (HTSeq)

The Mapped RNA is then used to Count the number of reads mapped on the feature (In this case genes) represented in the bins.

Parameters:

* -f bam
* -r pos
* -t CDS
* -i ID

Below is an example of the code used:
```
# Run the Read counting Htseq

htseq-count -f bam -r pos -t CDS -i ID --stranded=no $Mapped_RNA/${x}.fa_D1.bam <( sed '/##FASTA/,$d' $Bins_Annotation/${x}/${x}.gff) > $Output/Read_Count/${x}_D1_count.txt
```
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/a950d19eaa23e32518de37cca7efbbe31e4de13a/scripts/06_Analysis_of_Expression_script.sh))

# Phylogenetic Placement (Phylophlan)

The last step of the basic analysis in the project is the phylogonetic placement which is realised using Phylophlan.

It will assign a SGB (closest species-level genome bins) found in a specific database to each bin.

Parameters:

* -I Bins: Bins used 
* -d Database: in this case SGB.Jan21

Below is an example of the code used:
```
# Run phylophlan_assign_sgbs 

phylophlan_assign_sgbs \
-i $Output/Bins \
--nproc 2 \
-n 1 \
-d $Database/SGB.Jan21 \
--database_folder $Database

```
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/f71da97dcbf8ff9b23721d3d35b5140720efc243/scripts/07_Phylogeny_script.sh))

## Extra Analysis for Taxonomic placement

As explained in the results, the [phylogenetic placement analysis](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results/_edit#phylogenetic-placement) using phylophlan was not conclusive. For that reason, some extra Analysis has been realised. 

By looking further the annotation realised in the bins ([see Annotation](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#functional-annotation)), Some interesting features have been found that have been useful to find a possible taxonomy for our Bins. 

Bins 5 and 29 have shown partial 16S rRNA sequence in their annotation: 16S rRNA are mostly used in taxonomic identification in Bacteria due to their highly conserved sequences and the presence of hyper variable regions (9 regions) which some of them allows to find a taxa to the genus level !

The partial 16S rRNA of the bins has then been blast against a 16S rRNA database (NCBI database). first, using the whole 16S sequence and secondly using only the hyper variable region V3 and V4. 

# Extra Analysis 

Added to the project a couple of extra Analysis could be realised. They have been made using some additional software like OrthoVenn and EggNOGmapper which the methodology is gonna be described.

## Abundance of different organisms/bins

The relative Abundance Analysis was one of the most straight forward Extra Analysis using The DNA reads and the Bins.

By mapping the reads against the bins using BWA, a relative abundance can be assessed using the coverage statistics created with samtools.

Parameters:
* -i Bins: Bin*.fa
* -i DNA reads: Raw Data
* -t number of threads (core): 2
* -o output path: sam file then converted to bam and finally coverage statistics

Below is an example of the code used for the D1 environment:
```
# Run the DNA alignement

bwa mem -t 2 $tmpdir/Data/Bins_${x}.fa -P \
${DNA}/Site_D1_DNA_1.paired.trimmed.fastq.gz \
${DNA}/Site_D1_DNA_2.paired.trimmed.fastq.gz > $tmpdir/Bins_${x}_D1.sam

# Make the coverage statistics using samtools

samtools coverage $tmpdir/Bins_${x}_D1.bam > $tmpdir/Bins_${x}_D1_stats.txt
```
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/f71da97dcbf8ff9b23721d3d35b5140720efc243/scripts/08_ExtraAnalysis_DNA_Mapping_Abundance_script.sh))

After running the alignment, the relative abundance can be assessed using the nbr. of DNA reads mapped per environment and then normalised with the total contigs length per Bin using R ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/e40191697ad8dfc5e02b98ed3728a54e7f913714/scripts/Abundance.R)).

## EggNOGmApper Extra Annotation

One very important step done to be able to go further is to run EggNOGmapper, a fast functional annotation of novel sequences software based on using precomputed orthologous group (OG) and phylogeny to infer functional annotation.

Parameters:
* -i Bins: Bin*.fa
* -m search option: Diamond
* -cpu number of threads (core): 2
* --data_dir: database directory
* --report_orthologs: gives a file with the list of orthologs found for each query
* --itype Type of Data: genome
* --genepred prodigal : type of annotator predictor
* --excel: output an extra annotation file in excel file
* --output_dir: output path

Below is an example of the code used:
```
# Run eggNOG for Annotation

emapper.py --cpu 2 -m diamond --data_dir $EGGNOG_DATA_ROOT/ --report_orthologs \
-i $tmpdir/Data/Bins_${x}.fa --itype genome --genepred prodigal --decorate_gff <(sed '/##FASTA/,$d' $Prokka/Bins_${x}/Bins_${x}.gff) \
-o Bins_${x} --output_dir $tmpdir/Results \
--excel
```
The actual script can be seen here ([see script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/f71da97dcbf8ff9b23721d3d35b5140720efc243/scripts/08_ExtraAnalysis_eggNOG_script.sh))

This gave us most of the information needed for the following extra analysis due to numerous databases information (COG,Kegg,OG,etc...) added to the annotation file. ([see example](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/11398a4f917337bdc5fc7d0935c8af9da1437979/08_Extra_Analysis/Extra_Annotation/Bins_12.emapper.annotations))

## Metabolic pathway reconstructions for chosen bins

The reconstruction of chosen pathway was realised in Bin 12 by using the ko identifiers (from Kegg Database) given in the eggNOG annotation file for the query having gene names.

The text file ([see here](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/0c93abc5ff1235d8f1da92d25e792fe4c1735eb1/08_Extra_Analysis/Metabolic_Reconstruction/Ko_identifiers_Bin_12.txt)) produced has been inputed in the [KEGG mapper web tool](https://www.genome.jp/kegg/mapper/) to reconstruct the metabolic pathway present.

See the code to produce the Ko_identifier file: [R script](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/0c93abc5ff1235d8f1da92d25e792fe4c1735eb1/scripts/Metabolic%20reconstruction.R)

## Ortholog gene clustering of Bins

To analyze the clusters produced by EggNOG, The COG number was used to categorised the orthologs by "Category" which are actually cluster of orthologs using R.

This method might be the most easy way due to the use of an already clustered orthologs Database ([COG database](https://www.ncbi.nlm.nih.gov/research/cog/#) is literally named Clusters of Orthologous Genes).

The R script used can be seen [here](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/0c93abc5ff1235d8f1da92d25e792fe4c1735eb1/scripts/Orthologue%20cluster.R):

## Comparative genomics of bins 

A comparative genomics analysis has been realised using [OrthoVenn](https://orthovenn3.bioinfotoolkits.net) which gave an insight in the shared orthologs between bins.

OrthoVenn can use two different orthologous gene clusters identification algorithms, OrthoMCL and OrthoFinder. 

In this Project OrthoFinder has been preferred due to is phylogeny based algorithm which in our case might be more interesting.

The input file is the Protein fasta file of each Bins produced by Prokkar.

The Final Result can be seen [here](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#comparative-genomics-of-bins)

