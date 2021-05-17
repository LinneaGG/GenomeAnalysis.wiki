9/4 - 21 

## Method 

Canu was used for the assembly since it is an assebler that is specifically made for assembling PacBio sequences. Canu was run specifying the genome size as 3 MB and that the reads are from PacBio (see /code/01_canu_script.sh). 

## Results 

An output file with the contigs in fasta format was retrieved, and the report file specified results such as the number of contigs, N50 and amount of overlaps. The number of contigs found was 5. 

## Discussion 

In the article, they had 2 contigs while I have 5. The extra contigs I got are all very small and don't seem to be anything of value to the project, and likely only appeared randomly due to the stochasticity of the assembly. 