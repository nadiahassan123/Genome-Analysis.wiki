
## # Running quality control 
 It was run on a working node in commandline:

module load bioinfo-tools
  module load FastQC
1. fastqc WGS_forward.fq.gz
1.   fastqc WGS_reverse.fq.gz

## # Rna preprocessing (trimming and quality check)
Trimming of untrimmed Rna reads was performed by using Trimmomatic/0.36 and then quality was check up on trimmed reads by following commands.

1. fastqc RNA-Seq_trim_paired_1.fg.gz
1. fastqc RNA-Seq_trim_paired_2.fg.gz

## RNA-seq reads mapping of each replicate into the genome
The RNA-seq reads were mapped to the assembled genome with BWA and then sorted with samtools using 6 scripts (one for each replicate).
https://github.com/nadiahassan123/Genome-Analysis/tree/master/code/transcriptomics/RNA%20Mapping

## RNA-seq replicates reads listing by genes
The RNA-seq replicates from both BHI and Human Serum were listed by genes with htseq 0.9.1. This resulted in following reads counts file.
https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/transcriptomics/Readcounting_htseq/bwa_rna_seq_reads_mapping_Htseq%20copy.sh



## Rna-seq reads differential expression
Differential expression analysis between the two conditions for bacteria: BHI and Human Serum was performed with a script utilising deseq2 R-package. Figure illustrates the 20 most differentially expressed genes (with their gene ID:s).
https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/transcriptomics/Differential%20expression/deseq2.R
###
the result showed the heat map of first 20 genes differential expression.
###
![differential ](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/diff_exp_heatmap.png)
###

## Plasmid Identification
Following plasmids were identified by using Plasmid finder.
###
https://github.com/nadiahassan123/Genome-Analysis/blob/master/plasmid/results_tab.tsv
###

## Resistant gene identification
Following resistant genes are found to specific antibiotics
https://github.com/nadiahassan123/Genome-Analysis/blob/master/resistant%20gene/resistence.pdf