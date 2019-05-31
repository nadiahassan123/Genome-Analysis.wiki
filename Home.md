
REPOSITORY FOR THE COURSE GENOME ANALYSIS (1MB462)2019.
## INTRODUCTION
###
![bacterium.](https://github.com/nadiahassan123/Genome-Analysis/blob/master/enterococcus-faecium.png)
###
Enterococci are gram-positive, facultative anaerobic bacteria. E. faecium cause a variety of intestinal infections, including endocarditis, UTI, prostatitis, intra-abdominal infection, cellulitis, and wound infection as well as concurrent bacteremia. Enterococci are part of the normal intestinal flora.
Vancomycin has been used to treat these kind of disease but this drug later on showed the resistance against the disease. Clinical research has been done in order to investigate the reasons and factors for this resistance. 

# Project Plan

**Aim of the Project.**

The basic aim of the Project is to carry out the research on paper  Zhang et al ( https://www.ncbi.nlm.nih.gov/pubmed/29162049) and reproduce the results of bioinformatics part of paper.

what answers the research aims to provide .

1. * Which genes mainly contribute to the growth of bacteria E.faecium in human serum?
1. * which genes are identified as antibiotic resistant?


## Methods and Techniques.

What steps will be performed for analysis to get the final answers of the questions and what would the sequence of 
analysis performed.

In order to carry out the research I will follow the same workflow as done by the researcher of paper by using the metadata provided.The tools used might be alternates with respect to availability.
The basic flow of work is given as follows.

### # BASIC ANALYSIS.

1. Preprocessing
1. Genome Assembly.
1. Annotation.
1. Alignment and Synteny
1. Expression Analysis

### # EXTRA ANALYSIS 
1.  Genome assembly of illumination reads together with Nanopore(Minion/Spades)
1.  Assembly Evaluation with Mummerplot.
1.  Plasmid identification.
1.  Antibiotic resistant gene identification


### TOOLS USED
GENOME ASSEMBLY
1. Canu for long reads.
1. Spades(for short and long reads)
GENOME ASSEMBLY CORRECTION
1. Bwa
1. bam samtools
1. Pilon
### ASSEMBLY EVALUTION
1. Quast
1. Mummer-plot
### ANNOTATION
Prokka
### SYNTENY AND ALIGNMENT
1. blast 
1. Artemis/ACT

# TRANSCRIPTOMICS
## Rna Pre-preocessing (Trimming of untrimmed reads)
Trimmomatic
## Rna reads Mapping
BWA and sorting with samtools
## Reads counting
Htseq
## Differential Expression
Dseq2
## Plasmid finder for identification of plasmids

## Res_finder for antibiotic resistant gene finding

## Project Plan
I followed the following project plan in order to execute the work flow.
###
![plan](https://github.com/nadiahassan123/Genome-Analysis/blob/master/project_plan.png)
###