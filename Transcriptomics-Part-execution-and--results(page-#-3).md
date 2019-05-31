
## # Running quality control 
 It was run on a working node in commandline:

module load bioinfo-tools
  module load FastQC
1. fastqc WGS_forward.fq.gz
1. fastqc WGS_reverse.fq.gz

## # Rna preprocessing (trimming and quality check)
Trimming of untrimmed Rna reads was performed by using Trimmomatic/0.36 and then quality was check up on trimmed reads by following commands.

1. fastqc RNA-Seq_trim_paired_1.fg.gz
1. fastqc RNA-Seq_trim_paired_2.fg.gz
###
![quality](https://github.com/nadiahassan123/Genome-Analysis/blob/master/Analysis/Preprocessing%2BQuality%20Check/ERR1797969_pass_2(1).png)
###
The quality produced after fastqc was much better then before.
## RNA-seq reads mapping of each replicate into the genome
The RNA-seq reads were mapped to the assembled genome with BWA and then sorted with samtools using 6 scripts (one for each replicate).
###
[bwa_rna_seq_BH_replicate1](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/transcriptomics/RNA%20Mapping/bwa_rna_seq_BH_replicate1)
###
[bwa_rna_seq_serum_replicate1](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/transcriptomics/RNA%20Mapping/bwa_rna_seq_serum_replicate1)
###
6 replicates were produced total 3 for each medium Seruma and BHI.
## RNA-seq replicates reads listing by genes
The RNA-seq replicates from both BHI and Human Serum were listed by genes with htseq 0.9.1. This resulted in following reads counts file.
###
[bwa_rna_seq_reads_mapping_Htseq.sh](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/transcriptomics/Readcounting_htseq/bwa_rna_seq_reads_mapping_Htseq.sh)
###
The output is [counts.file](https://github.com/nadiahassan123/Genome-Analysis/blob/master/Analysis/Rna_seq/counts.file)
###

## Rna-seq reads differential expression
Differential expression analysis between the two conditions for bacteria: BHI and Human Serum was performed with a script utilising deseq2 R-package. Figure illustrates the 20 most differentially expressed genes (with their gene ID:s).
###
[deseq2.R](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/transcriptomics/Differential%20expression/deseq2.R)
###
the result showed the heat map of first 20 genes differential expression.
###
![differential ](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/diff_exp_heatmap.png)
###
For the Visualization of final results DEseq2 permits the output display with statistical significance of a gene. The visualization of results in graph is  good as the statistics were mainly focussed on the different parameters and log count of reads.there is significance changed between both the mediums and the expressions of the genes.The log fold indicate that whether and if gene has any significance result in BHI or Serum medium.The another drug for bacterial treatment can give beneficial treatment (except the vancomycin ).The identified genes are significance here so further analysis is done in annotation to check the metabolic pathways by eggnog.

## Plasmid Identification
Following plasmids were identified by using Plasmid finder.

###
![plasmid](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/plasmid.png)
###

## Antibiotic Resistance
Following resistant genes are found to specific antibiotics by using Res-finder and the output is as follows.
###
![genes](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/res.png)
##
so it was concluded that  bacteria was Vancomycin resistance and the results are supporting the hypothesis concluded from Paper.