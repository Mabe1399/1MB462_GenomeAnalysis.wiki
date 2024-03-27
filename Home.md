# 1MB462 Genome Analysis Project 
## Overview of the project 
### Goals
### Type of sample
### Type of data
## Project Planning
![+ Flowchart-3](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/9ffdbf26-9ff3-412f-a659-72edd36de851)

### Softwares

 | Software | Analysis | Running Time | Number of cores | Tutorial |
 | :---: | :---: | :---: | :---: | :--- |
 | FastQC | Reads Quality Control | ~15 min | 2 cores | https://www.bioinformatics.babraham.ac.uk/projects/fastqc/ |
 | Trimmomatic | Reads preprocessing | --- | 2 cores | http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf |
 | Megahit | Metagenomic assembly | ~6h | 2 cores | https://github.com/voutcn/megahit | 
 | Quast | Assembly evaluation | ~45 min | 2 cores | http://quast.sourceforge.net/docs/manual.html |
 | BWA | DNA or RNA Mapping (Aligner) | ~4-6h | 2 cores | http://bio-bwa.sourceforge.net/bwa.shtml |
 | Metabat | Binning | < 30min | 2 cores | https://bitbucket.org/berkeleylab/metabat/wiki/Home |
 | CheckM | Bin Quality assessment | ~2h | 2 cores | https://github.com/Ecogenomics/CheckM/wiki/Quick-Start |
 | Prokka | Annotation | ~1h | 2 cores | https://github.com/tseemann/prokka#invoking-prokka |
 | Phylophlan | Phylogenetic Placement | ~6h | 2 cores | https://github.com/biobakery/phylophlan/wiki |
 | Htseq | Differential Expression | --- | --- | https://htseq.readthedocs.io/en/release_0.9.1/count.html#count |
 | featureCounts | Differential expression | --- | --- | --- |

### Time frame

 | Days | Process | Status | Softwares | Estimated Time |
 | :---: | :---: | :---: | :---: | :---: |
 | 27/03 | Project Plan | Completed | Github | 4h |
 | 08/04 | Trimming + Quality Control | Incomplete | Trimmomatic/FastQC | 4h |
 | 12/04 | Metagenomic Assembly + evaluation | Incomplete | Megahit/Quast | 4h |
 | 16/04 | DNA Mapping | Incomplete | BWA | 4h |
 | 18/04 | Binning | Incomplete | Metabat | 4h |
 | 23/04 | Bin quality assessment + Annotation | Incomplete | CheckM/Prokkar | 4h | 
 | 25/04 | RNA Mapping + Analysis of Activity  | Incomplete | BWA/Htseq | 4h |
 | 02/05 | Extra Analysis (Analysis of Expression) | Optional | FeatureCount | 4h |
 | 06/05 | Extra Analysis (Abundance of Bins) | Optional | BWA/Htseq | 4h |
 | 08/05 | Phylogeny | Incomplete | Phylophlan | 4h |
 | 13/05 | Extra Analysis | Optional | --- | 4h |
 | 15/05 | Wiki | Incomplete | Github | 4h |
### Data management
![Untitled](https://github.com/Mabe1399/1MB462_GenomeAnalysis/assets/146963901/9a769c4f-ae80-480e-a371-8d846efdeb86)

