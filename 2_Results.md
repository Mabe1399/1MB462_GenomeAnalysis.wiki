# Preprocessing
## Reads Quality Control Before Trimming
 
The Quality Control as been realised in the already trimmed DNA and the Non-trimmed RNA Which gave us the following result: 

### DNA trimmed

![mqc_fastqc_per_sequence_quality_scores_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/c34957ed-3c65-43cf-9f0b-f27d48d43394)
_Plot 1: The number of reads with average quality scores_

![mqc_fastqc_per_base_sequence_quality_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/06cdcbc3-2da1-415b-8175-7cf611bc0b27)
_Plot 2: The mean quality value across each base position in the read_

Both Plot represent Quality over base or sequence and both seem to indicate good reads quality.

However, The Quality status indicate mostly normal Data except the GC content per sequence (slightly abnormal) and the sequence length distribution (very unusual)(see MultiQC status check)

![fastqc-status-check-heatmap-2](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/d3696fb1-fc65-4d6e-8078-08a1591fcdf7)

To understand why such abnormal result, they were investigate further:

![mqc_fastqc_per_sequence_gc_content_plot_Counts](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/b3e68da3-4275-45e1-a25c-1c6a286d1f61)
_Plot 3: Per sequence GC content counts_

The GC content plot (plot 3) represent the GC base proportion per sequence, FastQC assume that a normal GC Content plot follows a normal distribution ([see literature](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/5%20Per%20Sequence%20GC%20Content.html)). 

In this case, the plot seems to represent a bivariate normal distribution which explains the "slightly abnormal" message gotten in the Quality status. However, by taking in account the data context (two different sample taken in two different environnement), the bivariate normal distribution can be explained. Which put into perspective the importance of the GC content results in sequence.

![mqc_fastqc_sequence_length_distribution_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/437852b4-2326-437f-9f68-0f4c91ab688d)
_Plot 4: Sequence length distribution_

Knowing that the DNA has been already trimmed we can assume that there is nothing more to do but also that this result can be used as example to compare with the non-trimmed RNA.

### RNA Untrimmed

![mqc_fastqc_per_sequence_quality_scores_plot_1-2](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/5d59a75b-d42d-47e2-8190-575dd8b2f401)
_Plot 5: The number of reads with average quality scores_

![mqc_fastqc_per_base_sequence_quality_plot_1-2](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/af177c6f-01d6-489f-8ea5-610d2c131773)
_Plot 6: The mean quality value across each base position in the read_

The sequence quality in each sample seem fine (Plot 5) but the mean base quality for Both site D3 reads and reverse Site D1 reads fastaQ file seem not enough.

Overall, the Status check seems to be slightly more unusual than expected (see MultiQC Status Check).

![fastqc-status-check-heatmap](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/46c37fe7-2dae-4f79-9c28-37d8c68e0ce7)

The main component which as to be improved are:

* Adapter Content
* Sequence duplication levels
* Per sequence GC content

#### Adapter Content
![mqc_fastqc_adapter_content_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/c5ead844-8fbd-49cc-b84b-63951e4bc3a5)
_Plot 7: Adapter content_

The Illumina universal adapter has been recognised and can be easily selected to be removed in future trimming using The ILLUMINACLIP parameter in trimmomatic.

#### The Other Component

They can all be improved using different parameter like SLIDINGWINDOW, LEADING and TRAILING. 

## Trimming

As shown in the RNA reads Quality Control, The overall quality has to be improved for further analysis. To do so, a trimming has been made and the following Quality check has  been observed ([see MultiQC report](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/bfb8e57982b0f656df5111db54b4c04fd6cfdccb/02_Preprocessing/Quality_Control/RNA_Trimmed/multiqc_report.html)).

### RNA Trimmed

![mqc_fastqc_per_sequence_quality_scores_plot_1-3](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/ccc5ad56-fe9c-4400-a6b4-567dc7d96b05)
_Plot 8: The number of reads with average quality scores_

![mqc_fastqc_per_base_sequence_quality_plot_1-3](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/a8be3f48-49ba-49cc-b9ba-61d34cd7b678)
_Plot 9: The mean quality value across each base position in the read_

Both Plot represent Quality over base or sequence and both seem to indicate a better quality than before the trimming.

The overall status check has been inspected to see any improvement compared to before the trimming:

![fastqc-status-check-heatmap-3](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/a898b150-858e-4f89-9a9e-55e0442ff813)

There is an overall improvement in the result and the most important component are all in satisfactory level which allows us to pursue further.

Note: FastQC warnings and fail should be taken into account as flags especially when dealing with RNA seqences.

# Metagenome Assembly


# Binning

# Functional Annotation
# Analysis of Expression level in different Bins/Taxa
# Phylogenetic Placement 
# Extra Analysis