28/4-21 -> 3/5-21 

## Method 

Mapping the RNA reads was done using BWA. `bwa index` was first used to index the sequences, and then `bwa mem` was used on the trimmed RNA paired reads, which was piped into `samtools sort` to sort them. To run the command on all of the reads in the same script, a for-loop was used (see /code/06_bwa.sh). 

Htseq was used to count the features, but before running there were some things that needed to be done: 
* Any nucleotide sequences in the annotation.gff file from step 03 had to be removed. 
* In the metadata, the RNA reads that were from the continuous culture or batch culture had to be indentified. 

Htseq was then run for each of the output files from the bwa run. This was done by using `samtools index` and then `htseq-count` (see /code/06_htseq). 

DESeq2 was used to analyse the differential expression. DESeq2 is an R package that does a differential gene expression analysis based on the negative binomial distribution. 

DESeq2 was run in R by using the output files from running htseq, and labeling which were from the continuous culture and which were from the batch culture (see /code/06_deseq2). A plot was then made to visualise the reults. 

## Results 


The plot generated from DESeq2: 

![](https://raw.githubusercontent.com/LinneaGG/GenomeAnalysis/main/analyses/06_mapping_diffexp/deseq_plot.png)

## Discussion 