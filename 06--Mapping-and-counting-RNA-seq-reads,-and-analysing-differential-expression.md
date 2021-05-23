28/4-21 -> 3/5-21 

## Method 

Mapping the RNA reads was done using BWA. `bwa index` was first used to index the sequences, and then `bwa mem` was used on the trimmed RNA paired reads, which was piped into `samtools sort` to sort them. To run the command on all of the reads in the same script, a for-loop was used (see /code/06_bwa.sh). 

Htseq was used to count the features, but before running there were some things that needed to be done: 
* Any nucleotide sequences in the annotation.gff file from step 03 had to be removed. 
* In the metadata, the RNA reads that were from the continuous culture or batch culture had to be indentified. 

Htseq was then run for each of the output files from the bwa run as well as the annotation.gff file from the annotation step. This was done by using `samtools index` and then `htseq-count` (see /code/06_htseq). 

DESeq2 was used to analyse the differential expression. DESeq2 is an R package that does a differential gene expression analysis based on the negative binomial distribution. 

DESeq2 was run in R by using the output files from running htseq, and labeling which were from the continuous culture and which were from the batch culture (see /code/06_deseq2). A plot was then made to visualise the reults, and a report was generated to show more details of the genes that differ. 

## Results 


The plot generated from DESeq2: 

![Rplot_deseq2](https://user-images.githubusercontent.com/78213575/118504573-ecd83080-b72b-11eb-9237-f78dee2d20a8.png)

A report was also generated from DESeq2, showing the the gene IDs along with their log fold change value. 

## Discussion 

In the DESeq2 plot, each point represents a gene and how much expression differs between the continuous and the batch culture. The points higher or lower on the y-axis are the genes that are more expressed in either the continuous or batch culture, i.e. these genes are where the cultures differ the most. The more statistically significant points are coloured blue. 

By filtering the genes in the report by all genes with a log fold change over 4 or below -4, I can see the genes that differ the most in expression between the cultures. The genes have an ID that can be looked up (using `grep`) in the annotation.gff file from the annotation step. 

7 genes were found to have a log fold change over 4, and 9 with a log fold change below -4. Several of the genes were annotated as "hypothethical protein", so additional investigation would have to be done to learn more about those genes. The rest of the genes were annotated as follows: 

Continuous culture: 
* Adenylylsulfate reductase subunit alpha
* Adenylylsulfate reductase subunit beta 
* Sulfite reductase [ferredoxin]

Batch culture: 
* Flagellar FliL protein
* Flagellar biosynthetic protein FlhB
* Cytochrome c4
* Cation efflux system protein CusA
* Cation efflux system protein CusB
* Cbb3-type cytochrome c oxidase subunit CcoN1

(For full outputs from annotation.gff, see analyses/06_mapping_diffexp/diffexp_genes.txt)

In the paper, they found that the batch culture that grew on chalcopyrite had enhanced motility, which could be explained by the two flagellar proteins that were found here. 

They also found that the batch culture had decreased transcript counts of some cytochromes, which we can also see here. They theorise this could indicate a shift in electron transport away from proton motive force and ATP generation toward
the production of reducing power in the form of NAD(P)H. 

The cation efflux system proteins that were found have to do with metal resitance, which was also found in the article to be more highly expressed in the batch culture. This is because in the continuous culture, the bacteria was grown with only trace concentrations of metals required for cellular metabolism, which is why they didn't have as highly expressed metal resistance systems. 

Adenylylsulfate reductase and sulfite reductase were also found to be more highly expressed in the continuous culture. 