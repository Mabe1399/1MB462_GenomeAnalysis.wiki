This page present and summarise the main result found in the multiple analysis realised in the project but also short Biological implication of such results.

# Preprocessing
## Reads Quality Control Before Trimming
 
The Quality Control as been realised in the already trimmed DNA and the Non-trimmed RNA Which gave us the following result: 

### DNA trimmed

![mqc_fastqc_per_sequence_quality_scores_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/c34957ed-3c65-43cf-9f0b-f27d48d43394)
_Plot 1: The number of reads with average quality scores_

![mqc_fastqc_per_base_sequence_quality_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/06cdcbc3-2da1-415b-8175-7cf611bc0b27)
_Plot 2: The mean quality value across each base position in the read_

Both Plot represent Quality over base or sequence and both seem to indicate good reads quality.

However, The Quality status indicate mostly normal Data except the GC content per sequence (very unusual) and the sequence length distribution (slightly abnormal)(see MultiQC status check)

![fastqc-status-check-heatmap-2](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/d3696fb1-fc65-4d6e-8078-08a1591fcdf7)

To understand why such abnormal result, they were investigate further:

![mqc_fastqc_per_sequence_gc_content_plot_Counts](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/b3e68da3-4275-45e1-a25c-1c6a286d1f61)
_Plot 3: Per sequence GC content counts_

The GC content plot (Plot 3) represent the GC base proportion per sequence, FastQC assume that a normal GC Content plot follows a normal distribution ([see litterature](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/5%20Per%20Sequence%20GC%20Content.html)). 

In this case, the plot seems to represent a bivariate normal distribution which explains the "very unusual" message gotten in the Quality status. However, by taking in account the data context (two different sample taken in two different environnement), the bivariate normal distribution can be explained. Which put into perspective the importance of the GC content results in sequence.

![mqc_fastqc_sequence_length_distribution_plot_1](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/437852b4-2326-437f-9f68-0f4c91ab688d)
_Plot 4: Sequence length distribution_

The Sequence length distribution plot (Plot 4) represent the distribution of the different sequence length, FastaQC assume that there should not be any variation in read length ([[see litterature]](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/7%20Sequence%20Length%20Distribution.html)). 

In this case, even if there seems to be a peak in sequence length, the presence of different length triggered the warning message but it might be due to the sequencing platform used mostly.

Knowing that the DNA has been already trimmed we can assume that there is nothing more to do but also that this result can be used as example to compare with the non-trimmed RNA.

### RNA Untrimmed

![mqc_fastqc_per_sequence_quality_scores_plot_1-2](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/5d59a75b-d42d-47e2-8190-575dd8b2f401)
_Plot 5: The number of reads with average quality scores_

![mqc_fastqc_per_base_sequence_quality_plot_1-2](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/af177c6f-01d6-489f-8ea5-610d2c131773)
_Plot 6: The mean quality value across each base position in the read_

The sequence quality in each sample seem fine (Plot 5) but the mean base quality for Both site D3 reads and reverse Site D1 reads fastaQ file seem not enough. To aim a better mean base quality, the low quality base can be removed (lower than 20).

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

They can all be improved using different parameter like SLIDINGWINDOW, LEADING and TRAILING by setting different parameter (LEADING and TRAILING can be set to 20 as explained above to remove every base with lower quality than 20). 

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

After the preprocessing, a metagenomic assembly has been realised using the DNA reads and as explained in the methodology, two different procedure has been followed and an evaluation has been made for both ([see Methods](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/1_Methods#assembly-megahit)).

## Comparisons of Both Procedures

| Genome Statistics | Combined | Site D1 | Site D3 |
| :---: | :---: | :---: | :---: |
| # contigs | 190 394 | 89 614 | 88 129 |
| # contigs (>= 0 bp) | 346 472 | 161 952 | 166 148 |
| # contigs (>= 1000 bp) | 61 510 | 25 167 | 30 885 |
| # contigs (>= 5000 bp) | 3 941 | 1 190 | 2 595 |
| # contigs (>= 10000 bp) | 1 100 | 282 | 826 |
| # contigs (>= 25000 bp) | 204 | 35 | 156 |
| # contigs (>= 50000 bp) | 55 | 9 | 47 |
| Largest contig | 266 140 | 131 335 | 266 140 |
| Total length | 231 304 568 | 95 542 768 | 120 479 536 |
| Total length (>= 0 bp) | 291 644 549 | 123 859 441 | 150 487 838 |
| Total length (>= 1000 bp) | 143 823 242 | 51 904 151 | 81 750 948 |
| Total length (>= 5000 bp) | 41 599 652 | 11 009 046 | 29 811 065 |
| Total length (>= 10000 bp) | 22 518 783 | 4 897 402 | 17 866 508 |
| Total length (>= 25000 bp) | 9 767 207 | 1 486 506 | 8 108 978 |
| Total length (>= 50000 bp) | 4 757 023 | 650 797 | 4 319 914 |
| N50 | 1 358 | 1 095 | 1 702 |
| N75 | 764 | 703 | 833 |
| L50 | 37 128 | 21 215 | 13 987 |
| L75 | 95 711 | 49 092 | 40 344 |

_Table 1: MetaQuast result for Both methods._

The Best way to compare is to combine the separated assembly together and finally align to the Combined assembly.

For example:

the Total length for separated Assembly: $length_{D1} + length_{D3} = 95'542'768 + 120'479'536 = 216'022'304$ bp

The total number of contig for separated Assembly: $nbr.Contig_{D1} + nbr.Contig_{D3} = 89'614 + 88'129 = 177'743$

| Genome Statistics | Combined | D1 + D3 |
| :---: | :---: | :---: |
| # contigs | 190 394 | 177743 |
| # contigs (>= 0 bp) | 346 472 | 328100 |
| # contigs (>= 1000 bp) | 61 510 | 56052 |
| # contigs (>= 5000 bp) | 3 941 | 3785 |
| # contigs (>= 10000 bp) | 1 100 | 1108 |
| # contigs (>= 25000 bp) | 204 | 191 |
| # contigs (>= 50000 bp) | 55 | 56 |
| Largest contig | 266 140 | 266 140 |
| Total length | 231 304 568 | 216 022 304 |
| Total length (>= 0 bp) | 291 644 549 | 274 347 279 |
| Total length (>= 1000 bp) | 143 823 242 | 133 655 099 |
| Total length (>= 5000 bp) | 41 599 652 | 40 820 111 |
| Total length (>= 10000 bp) | 22 518 783 | 22 763 910 |
| Total length (>= 25000 bp) | 9 767 207 | 9 595 484 |
| Total length (>= 50000 bp) | 4 757 023 | 4 970 711 |

_Table 2: Comparison between the total for both method._

First, the N50 of the Combined assembly is higher than the one of D1 but still lower than D3. 

Secondly, even by concatenating both separate assembly the numbers of bins and the total length formed is generally lower than the combined assembly.

In conclusion, this can suggest that the combined assembly is a perfect compromise against doing separate assembly by increasing the coverage for the D1 environment. 

In the paper, the difference might have been more obvious due to the use of 6 different sample which with 2 in this project shows lower difference.

# Binning

A Binning has been realised and 46 Bins have been produced. However not all of them might be actual species, to differentiate and select the best Bins an Evaluation has been made and the following results were seen:

## Binning Evaluation

The evaluation has been realised using CheckM which uses a certain workflow:

First, CheckM use prodigal to identify genes in the bins. Then, it places the bins on a tree and uses the placement to determine genes that have to be in the bins.

Finally, it looks for those genes using hmmer to search the bins and estimate completeness and contamination.

The Result of the CheckM evaluation:

| Bins | Marker Lineage | Completeness | Contamination |
| :---: | :---: | :---: | :---: |
| Bins_5 | c__Gammaproteobacteria (UID4274) | 98.83 | 1.20 |
| Bins_16 | k__Bacteria (UID2565) | 97.63 | 0.00 |
| Bins_20 | k__Bacteria (UID203) | 93.97 | 62.76 |
| Bins_29 | k__Bacteria (UID1453) | 93.16 | 5.63 |
| Bins_12 | k__Bacteria (UID2495) | 91.21 | 0.00 |
| Bins_44 | k__Bacteria (UID1453) | 88.89 | 1.28 |
| Bins_37 | k__Bacteria (UID3187) | 85.80 | 2.56 |
| Bins_18 | k__Bacteria (UID203) | 83.23 | 46.35 |
| Bins_45 | k__Bacteria (UID203) | 80.54 | 16.61 |
| Bins_28 | k__Bacteria (UID2495) | 76.53 | 0.10 |
| Bins_31 | k__Archaea (UID2)| 73.99 | 1.94 |
| Bins_13 | p__Actinobacteria (UID1454) | 73.35 | 2.52 |
| Bins_40 | k__Bacteria (UID3187) | 73.21 | 2.14 |
| Bins_22 | s__algicola (UID2846) | 71.82 | 34.82 |
| Bins_4 | f_Rhodobacteraceae (UID3340) | 68.14 | 1.79 |
| Bins_21 | k__Bacteria (UID2565) | 67.70 | 1.83 |
| Bins_15 | k__Bacteria (UID2495) | 67.67 | 26.92 |
| Bins_34 | o__Actinomycetales (UID1663) | 64.76 | 0.27 |
| Bins_25 | k__Bacteria (UID1453) | 63.16 | 0.43 |
| Bins_27 | k__Bacteria (UID203) | 61.72 | 0.00 |
| Bins_1 | p__Proteobacteria (UID3882) | 61.49 | 4.37 |
| Bins_24 | c__Gammaproteobacteria (UID4267) | 58.40 | 0.62 |
| Bins_6 | k__Bacteria (UID1453) | 51.55 | 16.24 |
| Bins_46 | k__Bacteria (UID3187) | 50.74 | 2.14 |
| Bins_19 | k__Bacteria (UID203) | 50.34 | 8.62 | 
| Bins_11 | k__Bacteria (UID203) | 50.00 | 6.90 |
| Bins_14 | k__Archea (UID2) | 48.27 | 2.91 |
| Bins_32 | p__Euryarcheota (UID3) | 48.21 | 2.44 |
| Bins_3 | k__Archea (UID2) | 47.09 | 12.62 |
| Bins_33 | k__Archea (UID2) | 44.03 | 0.32 |
| Bins_43 | p__Euryarcheota (UID3) | 42.67 | 0.00 |
| Bins_8 | k__Archea (UID2) | 41.01 | 0.00 |
| Bins_2 | k__Bacteria (UID203) | 35.79 | 0.00 |
| Bins_41 | c__Gammaproteobacteria (UID4201) | 35.52 | 2.30 |
| Bins_26 | p__Cyanobacteria (UID2143) | 33.90 | 0.27 |
| Bins_30 | k__Bacteria (UID1453) | 32.48 | 0.85 |
| Bins_7 | o__Cytophagales (UID2936) | 30.47 | 3.42 |
| Bins_10 | k__Bacteria (UID203) | 29.31 | 0.00 |
| Bins_36 | p_Euryarchaeota (UID3) | 26.53 | 0.00 |
| Bins_38 | o__actinomycetales (UID1696) | 22.46 | 0.18 |
| Bins_17 | k__Bacteria (UID203) | 21.05 | 0.00 | 
| Bins_39 | p_Euryarchaeta (UID3) | 15.77 | 0.00 | 
| Bins_35 | k__Bacteria (UID203) | 13.79 | 0.86 |
| Bins_42 | k__Bacteria (UID2565) | 12.29 | 0.00 |
| Bins_23 | root (UID1) | 4.17 | 0.00 |
| Bins_9 | root (UID1) | 0.00 | 0.00 |

_Table 3: Bin evaluation summary realised by CheckM_

See full Results of the Quality here : [CheckM Quality assessment](https://github.com/Mabe1399/1MB462_GenomeAnalysis/blob/4572b4ddbeb47ee2f383792c462ee59f4a888e66/04_Binning/Bins_Evaluation/checkm_quality_assesment.txt)

The table above present the quality evaluation of the different bins produced using different metrics. 

The metrics used are:

* Completeness : An estimate of the fraction of genes that are expected to be there which were actually found. 

* Contamination : Based on identifying the number of single copy genes, that should only be there once.  

A visual representation is shown below:

![bin_qa_plot](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/6b698fed-a24b-49cc-94ee-718e8a6327f4)
_Plot 10: Visual representation of the Bin Quality, completeness (green), Contamination (yellow to red depending on the number of copy of the contaminant)_

After realising the Bin Evalution and assessed the different result (Table 2 and Plot 10), A certain threshold has been applied to keep the best quality bins.

The threshold used was based on the lectures on Binning realised in the course.

The threshold is:
* Completeness: >= 90%
* Contamination: <= 5%

Which means only the bins with more than 90% of expected gene and less than 5% of overrepresented gene are kept.

in conclusion, only four bins were then kept:

| Bin | Marker | Completeness | Contamination |
| :---: | :---: | :---: | :---: | 
| Bins_5 | c__Gammaproteobacteria (UID4274) | 98.83 | 1.20 |
| Bins_16 | k__Bacteria (UID2565) | 97.63 | 0.00 |
| Bins_29 | k__Bacteria (UID1453) | 93.16 | 5.63 |
| Bins_12 | k__Bacteria (UID2495) | 91.21 | 0.00 |

_Table 3: Table of the remaining Bin after selection_

# Functional Annotation

After Bin filtering a functional annotation has been done with prokkar. This Annotation can lead us to a better understanding in the genes present in the different Bins and can be used in further analysis.

Below is a table summarising the annotation:

| Bin | Contigs | Bases | CDS | tmRNA | tRNA | rRNA | hypothetical proteins |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Bins_5 | 41 | 2'533'022 | 2469 | 1 | 40 | 2 | 942 |
| Bins_12 | 46 | 1'734'091 | 1580 | 1 | 43 | 1 | 748 |
| Bins_16 | 210 | 3'679'418 | 2871 | 1 | 55 | 1 | 1599 |
| Bins_29 | 269 | 2'510'109 | 2504 | 0 | 44 | 1 | 1198 |

_Table 4: Summary of the Annotation of Prokkar for each Bin._

This table demonstrate that an important part of the features found in the annotation are "hypothetical protein" (non-predicted sequences that are identified only by open reading frames in sequenced genomes). This imply a big part of the bins genome is unidentified with no function assigned. 

Such result corroborate with the expectations due to the nature of the project: the sample analysed belong to uncultivated bacterioplankton with assume poorly studied species.

# Analysis of Expression level in different Bins/Taxa

As explained in the methodology the RNA reads have been mapped against the annotated Bins and counted to assess gene expression for each bins between environment (Oxic/Hypoxic).

The gene expression of all the bins has been combined into a heatmap to visualise the difference in expression between environment but also between bins in shared genes.

![Heatmap_expression](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/bd4668de-1479-443c-8fb7-864b3ce8486b)
_Plot 10: Heatmap of the gene expression (logged count) per Bin, NA shows as black, non expressed as white and the expression from blue to red (low-high) separated by the number of bins sharing the gene._

By using the [Interactive version](http://127.0.0.1:7118) of the heatmap, the gene expression can be observed in detail.

Overall, the Hypoxic environement seem to have way more expressed genes compare to the Oxic environment, the only bin which doesn't seem to follow this pattern is bin 16 with a fairly smaller amount of expression .

One hypothesis could be that the Bins are possible aneorobic bacteria and the genes expressed are involved in the specific metabolic pathway involved in bacteria survival in the environment (methane metabolism, Nitrate metabolism for example).

Further investigation could be done to link highly expressed genes to their implication in the bacteria metabolism.

# Phylogenetic Placement

The Phylogenetic placement allow us to identify the closest species related to the bins (SGB) found in a specific database using Phylophlan.

Unfortunately, our Bins don't match to any taxa in our database.

Here is the result:

```
#input_bin	[u|k]_[S|G|F]GBid:taxa_level:taxonomy:avg_dist
Bins_12 is close to an SGB not present in the SGB.Jan21 database
Bins_16 is close to an SGB not present in the SGB.Jan21 database
Bins_5 is not close to any SGB present in the SGB.Jan21 database
Bins_29 is not close to any SGB present in the SGB.Jan21 database
```

We can observe that our Bins don't match any SGB in the SGB.Jan21 database but at least two Bins (Bins_12 and Bins_16) can be found in another SGB database if further search is done.

## Extra research for taxonomic ID

As explained in the methods, further research can be done using the 16S rRNA found in Bin 5 and 29 against the NCBI 16S rRNA database using BLAST.

The result obtained for our Blast search (genus level) are: 

| Bin | whole 16S rRNA | identity % | V3 + V4 | identity % |
| :---: | :---: | :---: | :---: | :---: |
| Bin 5 | Thiohalobacter | 92.02 | Spongiibacter | 91.29 |
| Bin 29 | Illumatobacter | 94.91 | Illumatobacter | 93.67 |

_Table 5: Best Hit in the two different methodology._

The identity percent for each Blast is around 90% which is not a high similarity especially when it comes to species level identification.

For that reason, the "result" given by the Blast search has to be taken with precaution. 

But if the genus found are assumed as correct they are then:

Bin 5 might be a bacteria from the genus Spongiibacter which corroborate the belonging to Gammaproteobacteria initially assigned by CheckM. Members of the genus have been found in seawater.

Bin 29 might be a Illumatobacter, a aerobic bacteria, which species of the genus have been found only recently in soil studies.

Unfortunately both genus, have only been poorly studied and only a few information have been found.

# Extra Analysis

Some extra analysis have been realised based on the analysis made in the  Paper Which gave us some extra information on our sample.

The Extra Analysis done are:

* Abundance of different Bins
* Metabolic Reconstruction of Bins
* Ortholog gene clusterings of Bins
* Comparative genomics of bins

## Abundance of different Bins

The first extra analysis realised gives more insight in the relative abundance of the different Bins in relation to the different environment.

![Abundance_plot](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/160e11d0-f12c-42b5-9c36-3671f1884188)

_Plot 11: Relative abundance (nbr.reads mapped divided by the Total contig length) of the bins per environment._

The relative abundance plot shows an overall higher  abundance of the bins(species) in an hypoxic environment (D3) but one detail very striking is the big difference in relative abundance between environment in the bin 5. One guess would be that bin 5 is highly influenced by the environment in this case hypoxic which indicate a possible anoxic adapted bacteria but this abnormally high difference could be also explained by an entirely non presence of the bin in the oxic environment and the reads observed might just be noise such interpretation could be confirmed by looking at the actual coverage and nature of the reads mapped against bin 5.


Another interesting observation is the higher abundance of bin 12 as well, that could be also due to the same reason as Bin 5.

Unfortunately, due to the methodology used to create this relative abundance (very biased method), we cannot avoid the possibility that the entire difference between environment might be bias.

## Metabolic Reconstruction of Bin 12

The metabolic reconstruction analysis was realised principally in Bin 12. There is no particular reason of using this bin for the analysis except a possible more Anoxic respiration mechanism found in the bin due to the possible higher presence (abundance) of bin 12 in the Hypoxic environment (D3) as explained above. Such analysis could have been done in any Bin to visualise the possible metabolic pathway in plays in the different bins.

![map01100_20240515_102208](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/e5a1ba7a-6d65-40df-b3be-7381da95abb7)

_Figure 1: Overall Metabolic reconstruction of Bin 12 with complete pathway (bright red) and the incomplete pathway (transparent red)_

The figure 1 represent the entire metabolic reconstruction of the Bin with the complete pathway (all the genes are found in the bin) in the front in red and the incomplete pathway (who misses some genes in the pathway) in the background in red.

Such figure is hard to interpret due to his high complexity but is appreciated to have for an overall appraisal of the reconstruction (too few reconstructed pathway would have indicated something is odd).

But to actually assess some important feature in the Bin, it is advised to focus to specific pathway. For this project, One of the most interesting feature might be metabolic mechanism involved in anaerobic respiration such as methane metabolism. 

![map00680_20240515_162343](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/3b56dd86-7d76-450b-b202-815073987311)
_Figure 2: Reconstruction of the methane metabolic pathway in Bin 12 including any incomplete pathway.

It is interesting to observe that in the case of the methane metabolic pathway, an important amount of the genes involved have been found in the bin which can clearly indicate a possible anaerobic characteristic is present in the bin.


## Ortholog gene clustering of Bins

The Ortholog gene clustering is an attempt of classify genes per their relation to one ancestral gene (vertical descent).

As explained in the methods, the genes have been clustered by categories which represent their functions in the organism.

![COG Category](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/d6332aff-ab38-4c87-a5d9-4bfed4c3fda0)

_Plot 12: Barplot representing the percentage of genes present in the different cluster category in the bins._

All the bins seem to have the same Category has their most represented cluster (Category J), which following the documentation seem to be involved in Translation, Ribosomal structure and biogenesis. This is to be expected due to the high importance of such features to the replication and survival of the organism.

Bin 5 seem to have two other well represented category which are C and S. Category C is involved in energy production and conversion which imply a higher involvement in different energy production (methane, oxygen or Nitrate). The most intriguing is the representation of the S category which has no known function yet that could give some interesting perspective that Bin 5 is a highly unstudied bacteria with multiple unstudied metabolic processes.

Bin 16 show a high representation of genes clustered as involved in coenzyme transport and metabolism (category H) which are involved in multiple important processes such as the respiratory chain. It would be interesting to investigate the genes found in this category to observe in which processes they are involved in. This could probably lead to, if the genes are involved in respiratory processes, describe the characteristic of the bacteria represented by bin 16 as an aerobic bacteria.

The Bins 12 and 29 seem to have similar representation between them which are not very conclusive.

## Comparative genomics of bins

The last Analysis realised is a comparative genomic analysis across the bins to visualise the number of shared orthologs in the bins. This has been done following the methods described.

![jVenn_chart](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/c1c52e9d-a01d-4eb5-80cc-db338bd18d50)

_Plot 13: Venn diagram of the shared orthologs between the bins realised with OrthoVenn._

There is a total of 365 orthologs shared by all the bins which is a high amount (Around 1/3 or even more of the total for some bins) but the most interesting observation is to compare bin per bin.

Which can be done by observing the plot 14. which ordered the cluster amount per highest to lowest.
 
![UpSetJS](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/6142b8ce-202b-4bd2-93f7-71d21454419a)

_Plot 14: UpSetJS representation of the orthologs across bins realised with OrthoVenn._

The UpSetJS plot (plot 14) confirms the high similarity between all the bins (biggest cluster) but give some detail. the similarity between the bins seem to be higher between bin 5, 29 and 16, then between 5 and 16 which implies shared an overall similarity in orthologs in these bins but some specific ortholgs belong only to bin 5 and 16. 

Then the Bin 16 seems to have the highest number of specific genes. This could be the presence of very specific characteristic in the organism.

# Conclusions

To summarise, the multiple analysis run allow us to have a better understanding of the bacterioplankton found in the "Dead zones" of the northern gulf of Mexico (D1/D3) but also to differentiate between Hypoxic and Oxic environments.

Due to the time limitation, the deepness of the analysis was limited which restricts the number of conclusions that could been drawn. But some general assumptions still can be assessed: 

Bin 5: The bin might represent at the genus-level Thiolabacter or Spongiibacter but is definitely part of Gammaproteobacteria, member of Gammaproteobacteria are described has having very diverse metabolism which corroborate the findings found in relative Abundance (most Hypoxic), Orthologous cluster and Gene expression. 

Bin 12: The result found was inconclusive for the taxonomic placement (only Bacteria) but some information can still be found. The Bin seems more abundant in the hypoxic environment which is corroborate by the gene expression. The metabolic reconstruction shows also multiple pathway involved in Chemolithoautotrophic metabolism (Methane metabolism and Nitrate metabolism). 

Bin 16: The result found was also inconclusive for the taxonomic placement (only Bacteria) but on the contrary of Bin 12, only few information could be assessed. The gene expression was very low in both environment, The orthologous clustering did gave interesting result with the cluster related to coenzyme transport and metabolism highly present which has to be investigated further to draw any definitive conclusions concerning his implication.

Bin 29: The bin might represent at the genus-level Illumatobacter, an aerobic type of bacteria genus, which might explain the relative abundance in both environment (The least abundant) but also the even result when it comes to gene expression.

However, The results have all to be taken lightly in consideration of the probable low quality and partial sample (compare to the paper) used in the project but also the limited time allow to make the project.

Finally, multiple additional analysis (e.g. Metabolic reconstruction in all the bin) could have been done and also visualisation tools (e.g. Circos, which I missed time to make) to allow us to interpret the result better and get more accuracy.