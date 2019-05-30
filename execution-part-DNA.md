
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

canu -p efaecium -d efaecium-pacbio  genomeSize=2.7m -pacbio-raw
/home/nadia/genome_analysis/data/DNA/PacBio/*.fastq.gz

## Genome Assembly for Illumina and Nanopore by using Spades.
following bacth script was run in order to perform genome assembly for illumina and Nanopore assembly.

 spades.py /
    -1 /home/nadia/genome_analysis/data/DNA/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz \
    -2 /home/nadia/genome_analysis/data/DNA/SZAXPI015146-56_2_clean.fq.gz \
    --nanopore /home/nadia/genome_analysis/data/DNA/NanoPore/E745_all.fasta.gz \
    -o /home/nadia/genome_analysis/analyses/-k 21,31,41,51,61,71,81 \

## Assembly Correction.
Following steps were done in order to correct the genome assembly for Pacbio reads.
BWA

bwa index -p pacbio_index /home/nadia/efaecium-pacbio2/efaecium.contigs.fasta
bwa mem pacbio_index \
/home/nadia/genome_analysis/data/DNA/Illumina/WGS_forward.fq \
/home/nadia/genome_analysis/data/DNA/Illumina/WGS_reverse.fq \
> aln-pe.sam

Sorting and Conversion to Bam, samtools

samtools sort -T tmp -o aln-pb.sorted.bam aln-pb.bam
samtools view -bt ref.fa.fai aln-pe.sam > aln-pb.bam
samtools index aln-pb.sorted.bam

Re-assembly Pilon

java -Xmx16G -jar /sw/apps/bioinfo/Pilon/1.22/rackham/pilon-1.22.jar \
--genome /home/nadia/efaecium-pacbio2/efaecium.contigs.fasta \
--bam /home/nadia/aln-pb.sorted.bam

> 
***




## Assembly Evaluation By Quast.
Running the corrected genome assembly on Quast with following script showed the better assembly.


quast.py /home/nadia/efaecium-pacbio2/efaecium.contigs.fasta \
-o //home/nadia/genome_analysis/data/DNA/PacBio_assembly_evaluation/Quast/ \
-R /home/nadia/refrence_genome.fasta
##  assembly evaluation with Mummer
The sbatch script mummerplot.sh was utilised for evaluating the assembly of PacBio reads. In the script the query sequence is only the chromosome. This graph was produced by the script.
###
![corrected](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/matches_assembly_corrected_only_chromosomal.png)
###



## Functional and structural annotation
The functional and structural annotation were performed first with Prokka/1.12 and then with eggNOG-mapper. In eggNOG-mapper the bacteria were chosen to be prioritised both in HMM database and in Taxonomic Scope and the default values in prioritising coverage were used. The fasta input file to eggNOG-mapper was one of the output files from Prokka.
###
![prokka](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/q2.png)
###

## Alignment and Synteny of E.faecium
Alignment was performed by aligning the corrected assembly in Blastn and then by extracting the closely related genome from the results of alignment and then Synteny was performed by using the closely related genome against reference genome in Artemis. 
###
![synteny](https://github.com/nadiahassan123/Genome-Analysis/blob/master/images/act.png)
###