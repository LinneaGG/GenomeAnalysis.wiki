14/4 - 21

## Method 

For the quality assessment I used both MUMmerplot and QUAST in order to compare the results. With MUMmerplot you get a dot-plot of the assembled contigs and the reference genome, while QUAST generates a report in .pdf form with a more detailed evaluation of a genome assembly. 

In order to run MUMmerplot you first have to run MUMmer with your assembled contigs and your reference genome. Here I used the parameters -mum, -b, and -c. There parameters will find all maximal unique matches (-mum) between the reference and query on both the forward and reverse strands (-b) and report all the match positions relative to the forward strand (-c) (see /code/02_mummer). 

Next, MUMmerplot was run using the parameter -R with the reference genome and -Q with the contig assembly, as well as --png in order to make the output graph a .png file. 

QUAST was also run with the assembled contigs and the reference genome (see /code/02_quast). 

## Results 

MUMmerplot generated a plot of the reference genome against the assembled contigs: 

![](https://raw.githubusercontent.com/LinneaGG/GenomeAnalysis/main/analyses/02_quality_assessment/mummer.png)

QUAST generated a report with information such as contig lengths and GC content (see /analyses/02_quality_assessment/quast_results). 

## Discussion 

You can see in the MUMmerplot that the assembled contigs align well against the reference genome. At the right-most side of the graph one of the small contigs align inversely, but none of the three other contigs align with anything in the reference. 