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

Megahit doesn't generate any informative outputs during intermediary steps.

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

__17. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?__

It allows to correct any missing or incorrect read found in the sample before doing the assembly mostly by checking if the read is present twice (read and reverse complement) and if not (appears only once) the read or complement is corrected using the closest correct read as error correction.

__18. Do you expect the same result between different assemblers, for the same data?__

The result is not expected to be the same due to Assemblers algorithms which can be different and lead to different results.

__19. What does it mean that coverage of a genome is 98% at depth of 40X?__

A coverage of 98% means that 98% of the genome is mapped by at least one read and a depth of 40X is the number of reads matching per base in average. 

__20. Would you expect to see other letters than A, T, G, C in the DNA sequence of
an assembly? If so, what would they mean?__

We are not expecting to any other letters in the assembly due to them being the nucleotides bases and they are mostly removed beforehand but if any appears it would mean an error in our assembly.

## Assembly evaluation

__21. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.__

N50: This is the sequence length in bp of the smallest contig which the sum of contig equal or bigger than him makes 50% of the total length. (same can be done with 75%: N75 or 90%: N90)

L50:  This is the  count of smallest number of contigs whose length sum makes up half of genome size. (same can be done with 75%: L75 or 90%: L90)

NG50: It is similar to N50 But based on reference genome size and not the Assembly size.

__22. How does your assembly compare with the reference assembly? What could have caused the differences?__

The number of contigs is quite different, the number of contigs larger than 5kbp in our assembly is 6 times smaller than the one in the original paper. The causes are that there are a fewer number of reads, therefore less coverage compared to the initial study. (we work with a subsample of the original data)

__23. Why do you think your assembly is better/worse than the public one?__

That doesn't mean the assembly is better or worse because we didn't find anything we didn't expect, especially knowing as explained above that the project is run with a subset of the original data . 

## Binning

__24. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they?__

The contig coverage represents the number of overlapping reads for each base in one contig. This is important because the higher the coverage, the higher is the quality of the contig.

The Tetranucleotide frequency shows how often a certain order of four bases appears in a genome (e.g. AATG, GCGC). The deviance from the expected frequency of those small DNA fragments is often similar in closely related species and offers therefore a way to compare genomes without aligning them

__25. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.__

__a. Do the numbers add up?__

They don't add up at all: there is 10'149 Contigs in our Bins in total compare to 346'472 contigs formed after Assembly.

__b. Is this expected? What does it mean?__

it was expected to have less contigs due to multiple reason on of them is the procedures of dataset construction in Metabat where the minimum contig size is 2 500 bp with 31 overlapped bases. That bring the number of contigs after assembly to only 13'320 larger than 2,5 kbp which is closer to the number we get after Binning. the rest might be due to not enough overlapped sequence.

## Binning evaluation

__26. How does CheckM estimate the completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and contamination of your genomes?__

CheckM estimates the completeness and the contamination of our genomes by finding and using marker genes that are specific to a genome's inferred lineage within a reference genome tree.

That doesn't reflect completely the completeness and contamination because CheckM use reference genomes wich in our project is not very accurate because we work with microbial data not well documented.

__27. What is the difference between the estimates of “contamination” and “heterogeneity”?__

Contamination is estimated with the number of multi copy of a marker gene in a certain marker set.

Contamination resulting from multiple strains being binned into a single putative genome is identified by examining the Amino acid identity between multicopy marker genes. Finally the heterogeneity index is estimated as the fraction of multi copy gene pairs above a certain threshold. 

__28. Is it useful to have a rough ID of your assembled genome? Why?__

Having a rough ID of the assembled genomes allow us to have a certain idea if the Bins produced are good or not (if any ID were outside of Bacteria or Archea something would be wrong) and the information can be used for further analysis (Cross validation e.g.).

## Annotation

__29. What is the difference between structural and functional annotation?__

Structural annotation aim to locate the different element in the genome (exons, introns, promoters,...). While functional annotation aim to identify the function of the genomic element by relating them to biological process.

__30. What types of features are detected by the software? Would you trust the prediction of some features over others and why?__

The feature detected are CDS,tRNA, tmRNA, rRNA. The most reliable ones might be the RNAs since those are encoded by highly conserved regions, and would be less susceptible to change.

__31. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?__

see [Functional annotation](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#functional-annotation). The Question is not really relevant to the project du of no clear result for features in the paper.

__32. Why is it more difficult to do the functional annotation in eukaryotic genomes?__

Eukaryotic genomes, as opposed to prokaryotic, contain introns and exons, and a lot of repetitive sequences. These characteristics mean that for the eukaryotes we need to work to find the ORF, and since they go through alternative splicing you cannot predict the number of proteins based on the number of exons. Also, eukaryotes have variability in their upstream genomes. All of these make the annotation process a little more complicated.

__33. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?__

for the number see [Functional Annotation](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#functional-annotation)

Has seen in the result the number of hypothetical protein is high probably due to the fact that we are working with mostly unknown genomes with means the protein might as well be quite unknown and Prokka uses dataset of sequences to analyse them. 

One way to tackle the problem would be to change some settings as the e-value or to use another database. Finally to most accurate way would be to do it manually for the hypothetical protein we are the most interested in (maybe the most expressed for example). 

__34. How can you evaluate the quality of the obtained functional annotation?__

We could check the e-value of the proteins found, Which in our case isn't really reliable because we work mostly with unreferenced genome. Proteins and hypothetical proteins might have low e-value only for that reason.

Another way might to use a different annotation software to compare with.

## Phylogenetic placement

__38. How precise are the taxonomic IDs you got?__

The Result gotten by Phylophlan were inconclusive which is why some extra work has been done but only for two Bins ([see Result](https://github.com/Mabe1399/1MB462_GenomeAnalysis/wiki/2_Results#extra-research-for-taxonomic-id)). 

If compared to CheckM the level of assignment is better (genus-level) But the result has to be taken lightly due to the unorthodox method use to draw them.

__a. How could you improve them?__

We could further look through multiple databases for Phylophlan but also for the Blast search (Mainly aim the curated one). But it is expected to not find the most precise taxonomy due to the nature of our sample (poorly studied species).

__b. What are the implications of erroneous IDs to the analyses?__

Erroneous IDs is a problem because we don't want to end up with wrong conclusions about organisms that might not even belong to this environment.

## Mapping

__39. What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?__

SAM files (sequence alignment map) are a text based format made to store information about sequence aligned to a reference sequence. The files are made of a header and an alignment section made of 11 mandatory fields and possible optional ones. This gives information such as mapping position, aligner specific information or else.

Bam files are a binary compressed version of the sam files and are usually used due to their compressed nature (less storage space).

__40. What percentage of your reads map back to your contigs? Why do you think
that is?__

| Bin | D1 (Oxic) | % Mapped | D3 (Hypoxic) | % Mapped |
| :---: | :---: | :---: | :---: | :---: |
| Bin 5 | 19463 | 1.21 | 5958 | 0.44 |
| Bin 12 | 13843 | 0.86 | 6332 | 0.47 |
| Bin 16 | 1845 | 0.11 | 941 | 0.07 |
| Bin 29 | 9846 | 0.61 | 1883 | 0.14 |

__41. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?__

mRNA is composed of Coding regions (CDS), Untranslated regions (5'UTR and 3'UTR) and Poly A tail. Only the coding region is part of the DNA. If for any reason the poly A tail is not properly removed the mRNA cannot mapped back to the DNA.

Another issue is the presence of repeated sequences. Some read would map to more than one region Which can cause an overestimate of mapping for further analysis (like read counting) but it won't influence the mapping.

Eukaryote specifically also have one more problematic is the Introns/Exons: Since the Introns are not found in mRNA the reads with contain two exons might not map correctly due to the presence of an Introns between them in the genome.

__42. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?__

There is possible errors in the read quality due to primers, poly A, etc . same problematic as question 41. 

__43. What do you interpret from your read coverage differences across the genome?__

The read coverage difference across the genome can come from the gene expressed (some are more than others) and if we look between several genomes it might be a difference in abundance in each species.

__44. Do you see big differences between replicates?__

Not relevant for our project.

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

__49. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?__

As mentioned in the paper, it is not possible to do a differential expression analysis due to statistical power mostly because of lack of sequencing depth. the recommended read depth is around 20-30 millions reads per sample but in this project our number of reads is around 2 million reads only.

__50. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?__

![Barplot gene count](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/d1ac5bdc-e4de-47f8-a01d-d95935740f5c)

_Plot: Barplot of the count per genes in Bin 5 for each environment (D1/D3)_

The plot describe the distribution of count for bin 5 as example, we observe quite a big fluctuation.

As we explained previously, some reads can be mapped incorrectly in case of a repeated sequence or even errors because of mismatches, this indicates us that genes with little reads are likely to be erroneous. 

Furthermore the threshold should not be the same in every bin because as we know some bins are possibly more present than others in the sample. There is also a difference in gene length which also brings a new parameter to take into account.
