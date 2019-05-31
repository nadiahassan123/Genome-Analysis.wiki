
# REPORT.
# 19/4/2019

## SOFT LINKS
soft symbolic links were made to carry out the genome assembly for pacbio reads

Pacbio.subreads_1.fastq.gz,Pacbio.subreads_2.fastq.gz,Pacbio.subreads_3.fastq.gz
Pacbio.subreads_4.fastq.gz,Pacbio.subreads_5.fastq.gz,Pacbio.subreads_6.fastq.gz


Soft symbolic links were also made to the Rna-seq raw data in Serum medium.

RNA-Seq_Serum_replicate_1_forward.fastq.gz ,RNA-Seq_Serum_replicate_1_reverse.fastq.gz

 ## Genome Assembly for PacBio data by using Canu.
 first of all assembly of long pacbio reads will be done by using canu.
###
[Genome_assembly_Pacbio.sh](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/Genomics/Genome%20assembly/Genome_assembly_Pacbio.sh)
###
The output produced is as follow.
###
![can](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/canu.png)![gc](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/canu_gc.png)![cumulative](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/canu_cumulative.png)
###
As we see the contigs produced here are 8 in numbers while the paper had 10 .the difference maybe in different parameters.

## Genome Assembly for Illumina and Nanopore by using Spades.
following bacth script was run in order to perform genome assembly for illumina and Nanopore assembly.
###
[genome_assembly_illuminananopore_spades.sh](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/Genomics/Genome%20assembly/genome_assembly_illuminananopore_spades)
###
  output is as follows
###
![spades](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/spades.png)  ![nx](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/spade_nx.png)
![gc](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/gc_spades.png)
###
the no of contigs produced here more then  40.so in my opinion I will proceed with canu as it has less no of contigs.
## Assembly Correction.
Following steps were done in order to correct the genome assembly for Pacbio reads.
BWA
###
[bwa_assembly_correction.sh](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/Genomics/assembly%20correction/bwa_assembly_correction.sh)
###
Sorting and Conversion to Bam, samtools
###
[samtools_aln_index.sh](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/Genomics/assembly%20correction/samtools_aln_index.sh)
###
SAM stands for Sequence Alignment Map format and it is a tab-delimited text format that begins with a (optional) header section followed by alignment section. BAM files store the same data from a SAM file in a compressed binary representation.

Re-assembly Pilon
###
[pilon_corrected_pb_il_assembly.sh](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/Genomics/assembly%20correction/pilon_corrected_pb_il_assembly.sh)
###

> 
***




## Assembly Evaluation By Quast.
Running the corrected genome assembly on Quast with following script showed the better assembly.
###
[quast_PacBio_corrected_Illumina.sh](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/Genomics/assembly%20evaluation/quast_PacBio_corrected_Illumina.sh)
###
![Quast](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/q2.png)
###
![quast1](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/qq.png)
###
Figure . Quast analysis summary of with Illumina reads corrected PacBio assembly. We can see that the new corrected assembly is superior to the assembly produced by Canu.
##  assembly evaluation with Mummer
The sbatch script https:[	mummerplot_corrected_assembly_only_chromosomal.sh	](https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/Genomics/assembly%20evaluation/mummerplot_corrected_assembly_only_chromosomal.sh) was utilised for evaluating the assembly of PacBio reads. In the script the query sequence is only the chromosome. This graph was produced by the script.
###
![corrected](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/matches_assembly_corrected_only_chromosomal.png)
###
In addition Mummer and mummerplot script was run on the assembled chromosome



## Functional and structural annotation
The functional and structural annotation were performed first with Prokka/1.12 and then with eggNOG-mapper. In eggNOG-mapper the bacteria were chosen to be prioritised both in HMM database and in Taxonomic Scope and the default values in prioritising coverage were used. The fasta input file to eggNOG-mapper was one of the output files from Prokka.
https://github.com/nadiahassan123/Genome-Analysis/blob/master/code/Genomics/Annotation/prokka.sh
![egg](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/Egg_nog.png)
###
## Alignment and Synteny of E.faecium
Alignment was performed by aligning the corrected assembly in Blast and then by extracting the closely related genome from the results of alignment and then Synteny was performed by using the closely related genome against reference genome in Artemis.
###
    formatdb -i efaecium_assemble_genome_chromosome.fasta -p F
    blastall -i Enterococcus_casseliflavus_ec20.fasta -d pilon.fasta -o alignment_e
    blastall -i Enterococcus_faecalis_V583_ref_genome.fna -d pilon.fasta -o align 
###
![synteny](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/act.png)
###
The red regions represent areas of similarity between the genomes where the sequences are present in the same orientation. The blue regions are representative of inversions between the sequences.