# Higher Grade Questions

See Below the questions with answers

## Reads quality control

__1. What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified?__

The file is constituted by the sequence identifier, the sequence, the quality score identifier line and the quality score for the sequence (in ASCII characters). 

Example:
@SRR039902.sra.1
GATAAGTGGCAAATATAACTATCGTATGCCGTCT
+SRR039902.sra.1
IIIIIIIIIIIIIIIIIIIIIIIII3I0I<I4II

The Quality Score (Q Score) of a base is an integer value representing the estimated probability of an error (the base being incorrect). If P is the error probability, then: P = 10-Q/10 Q = -10 log10(P).

If the data is paired, a second file is created with the reverse reads, containing the same headers in the same order.

__2. What is read preprocessing?__

Read preprocessing is the process of checking and improving quality of the reads for subsequent analysis

__3. What parameters are of interest when looking into read quality?__

* GC content 
* Quality score 
* Sequence length 
* Adapter content 
* N content 

__4. How is the quality of your data?__

for full detail [(see Results)](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#reads-quality-control-before-trimming)

__5. How important is read preprocessing for downstream analyses and why?__

Read preprocessing is an important step for further analyses. By removing low quality reads, it increases accuracy and reliability for further analyses as Assemblies for example.

__6. What can generate the “fails” in FastQC that you observe in your data? Can
these cause any problems during subsequent analyses?__

The "fails" could be made by different reasons like sample type (our case metagenomic data), which in the different analysis the "success" expected result like the GC content curve is based on different data content. (for project result detail see Result)

## Reads preprocessing

__7. How many reads have been discarded after trimming?__

|  | Site D1 RNA | Site D3 RNA |
| :---: | :---: | :---: | 
| Input Read pair | 1 304 686 | 1 213 040 |
| Both Surviving |803 816 | 675 888 |
| Forward Only Surviving | 211 972 | 174 258 |
| Reverse Only Surviving | 13 453 | 9 529 |
| Dropped | 275 445 | 353 365 |

__8. How can this affect your future analyses and results?__

The trimming of the RNA is reducing the number of reads, which lead to reduce the coverage, however the quality is increased. This will lead to a better mapping quality.

__9. How is the quality of your data after trimming?__

for full detail ([see Results])(https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#trimming)

__10. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?__

SLIDINGWINDOW 4:15

A sliding window of 4 bp with a threshold of 15 was made to avoid too big fluctuation on the base per sequence quality and control the inside of the reads.

TRAILING 20

Cut the bases at the end of the reads below a quality threshold of 20.

20 is the minimum "medium" quality score represented in FastQC

LEADING 20

Cut the bases at the beginning of the reads below a quality threshold of 20.

20 is the minimum "medium" quality score represented in FastQC

## Genome and Metagenome Assembly

__11. What does it mean to assemble genomic reads and what should the output
be?__

To summarise, Assembling genomic reads consist to reconstruct the original genomes sequenced due to the fact that DNA sequencing technology are not able to read the whole genome in one go but multiple small fragments of it. After assembly, the sequence created are called contigs and can represent multiple object (chromosomes, whole genome, species, etc.)

__12. What information can you get from the plots and reports given by the
assembler (if you get any)?__

Megahit doesn't give any specific reports or plots but some information can be found in the log file.

```
--- [STAT] 346472 contigs, total 291644549 bp, min 200 bp, max 266140 bp, avg 841 bp, N50 980 bp
```

__13. What intermediate steps generate informative output about the assembly?__



__14. How many contigs do you expect? How many do you obtain?__

The paper on which the project is based produced 28,080 contigs over 3 Kbp. Because the project only uses a subset of the data on the paper we expect obviously less contigs in general. 

We got 346'472 contigs and to compare with the paper 303 contigs in the paper were above 50 Kbp for 55 in the project (around 1/6).

__15. What are “contigs”, “unitigs” and “scaffolds”?__

Contigs: A sequence contig is a continuous sequence resulting from the reassembly of the small DNA fragments (reads) representing a consensus region of DNA.

Unitigs: A sequence Unitigs represent the sequence without any branches (in the de brui
jn graph for example). In other words, an assembled sequence made of overlapping fragments without any competing choices in the overlaps.

Scaffolds: A set of ordered, oriented contigs, assembled relative to each other by mate pairs in adjacent contigs.

__16. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?__

k-mers are all the sub-chains of k length contained in a character chain. The benefit of small k-mers is that it increases the chances of all the k-mers to overlap (better for the Brujin graph), however it also a problem because if they are too small, the Brujin graph will have too many complicated paths.

On the other end, having big k-mers has the benefit of having less paths in the graph, the construction of the genome will be easier, but the problem is that it increases the risk of k-mers not overlapping and therefore lead to a smaller number of contigs.

__17. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?__

__18. Do you expect the same result between different assemblers, for the same
data?__

__19. What does it mean that coverage of a genome is 98% at depth of 40X?__

__20. Would you expect to see other letters than A, T, G, C in the DNA sequence of
an assembly? If so, what would they mean?__

## Assembly evaluation

21. What are the measures that we can use to summarize the quality of an
assembly? Name and explain at least three.
22. How does your assembly compare with the reference assembly? What could
have caused the differences?
23. Why do you think your assembly is better/worse than the public one?

## Binning

24. Metabat uses information about the contig coverage and tetranucleotide
frequency to classify contigs into bins. What are they?
25. Check how many contigs you have in your metagenome assembly. And look
at how many contigs are in your bins.
a. Do the numbers add up?
b. Is this expected? What does it mean?

## Binning evaluation

26. How does CheckM estimate the completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
27. What is the difference between the estimates of “contamination” and
“heterogeneity”?
28. Is it useful to have a rough ID of your assembled genome? Why?

## Annotation

29. What is the difference between structural and functional annotation?
30. What types of features are detected by the software? Would you trust the
prediction of some features over others and why?
31. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?
32. Why is it more difficult to do the functional annotation in eukaryotic genomes?
33. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?
34. How can you evaluate the quality of the obtained functional annotation?

## Phylogenetic placement

38. How precise are the taxonomic IDs you got?
a. How could you improve them?
b. What are the implications of erroneous IDs to the analyses?
## Mapping

39. What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?
40. What percentage of your reads map back to your contigs? Why do you think
that is?
41. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
42. Why can there be reads that don’t align to genes? How does that relate to the
type of sequencing data you are mapping?
43. What do you interpret from your read coverage differences across the
genome?
44. Do you see big differences between replicates?

## Post-mapping analyses (Optional for all papers, questions 45-48)

45. What are VCF files and what information can we find in them? How are BCF
files different from VCF files?
46. Why is filtering important for variant calling? What parameters can we use to
filter out low quality variants and what are they?
47. How many SNPs and INDELs do you get?
a. What is the quality of those variants?
b. How are the variants distributed along the genome?
48. What is the difference between the variant quality, the mapping quality and
the fastq quality?

## Read counting

49. In the metagenomics project, the data doesn’t offer enough statistical power
for a differential expression analysis. Why not? What can you still tell from the
data only from the read counts?
50. What is the distribution of the counts per gene (plot a histogram of read
counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed?
