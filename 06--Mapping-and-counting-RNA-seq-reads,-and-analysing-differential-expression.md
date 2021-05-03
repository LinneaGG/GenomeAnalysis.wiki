3/5 - 21 

## Method 

Mapping the RNA reads was done using BWA. `bwa index` was first used to index the sequences, and then `bwa mem` was used on the trimmed RNA paired reads, which was piped into `samtools sort` to sort them. To run the command on all of the reads in the same script, a for-loop was used (see /code/06_bwa.sh). 



## Results 



## Discussion 