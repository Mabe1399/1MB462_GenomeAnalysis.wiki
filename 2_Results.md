# Preprocessing
## Reads Quality Control Before Trimming
 
The Quality Control as been realised in the already trimmed DNA and the Non-trimmed RNA Which gave us the following result: 

__DNA trimmed:__

![mqc_fastqc_per_sequence_quality_scores_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/c34957ed-3c65-43cf-9f0b-f27d48d43394)
_Plot 1: Per sequence quality score_

![mqc_fastqc_per_base_sequence_quality_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/06cdcbc3-2da1-415b-8175-7cf611bc0b27)
_Plot 2: Per base sequence quality_

Both Plot represent Quality over base or sequence and both seem to indicate good reads quality.

However, The Quality status ([see MultiQC report](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/main/02_Preprocessing/Quality_Control/DNA_Trimmed/multiqc_report.html)) indicate mostly normal Data except the GC content per sequence (slightly abnormal) and the sequence length distribution (very unusual). To understand why such abnormal result, they were investigate further:

![mqc_fastqc_per_sequence_gc_content_plot_Counts](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/b3e68da3-4275-45e1-a25c-1c6a286d1f61)
_Plot 3: Per sequence GC content counts_

The GC content plot (plot 3) represent the GC base proportion per sequence, FastQC assume that a normal GC Content plot follows a normal distribution ([see literature](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/5%20Per%20Sequence%20GC%20Content.html)). 

In this case, the plot seems to represent a bivariate normal distribution which explains the "slightly abnormal" message gotten in the Quality status. However, by taking in account the data context (two different sample taken in two different environnement), the bivariate normal distribution can be explained. Which put into perspective the importance of the GC content results in sequence.

![mqc_fastqc_sequence_length_distribution_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/437852b4-2326-437f-9f68-0f4c91ab688d)
_Plot 4: Sequence length distribution_


Knowing that the DNA has been already trimmed we can assume that there is nothing more to do but also that his result can be used as example to compare with the non-trimmed RNA.

## Trimming
# Metagenome Assembly
## Assembly
## Assembly Evaluation
# Binning
## DNA Mapping
## Binning
## Binning Evaluation
# Functional Annotation
# Analysis of Expression level in different Bins/Taxa
# Phylogenetic Placement 
# Extra Analysis