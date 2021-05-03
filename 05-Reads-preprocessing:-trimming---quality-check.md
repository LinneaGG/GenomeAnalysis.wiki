23/4 - 21 

## Method 

In the raw data, we already have both untrimmed RNA data as well as trimmed reads. In this step, I trimmed and checked the quality of one of the RNA raw data files, but going forward in the project I will be using the already trimmed reads. This step is simply to visualise the differences in quality between trimmed and untrimmed reads. 

First, the quality of the untrimmed reads were checked using FastQC, specifying the input file and the output path. 
Next, Trimmomatic was used on the same input file with the parameters LEADING:20 TRAILING:20 MINLEN:50  to trim it which gave 4 output files (see /code/05_fastqc_trimmomatic). FastQC was then used on these reads to check the quality again. 

## Results 

FastQC outputs an html file that contains a report of the quality of the reads. 

Here are the per base sequence quality graphs from before and after trimming: 

Before trimming: 

![fastqc1](https://user-images.githubusercontent.com/78213575/115855936-1dc68d80-a42c-11eb-8a3e-983796b0b1f4.png)

After trimming: 

![fastqc2](https://user-images.githubusercontent.com/78213575/115856014-33d44e00-a42c-11eb-863e-f18e4dbe430d.png)

## Discussion 

As expected, it's clear that the quality of the reads have gone up after using Trimmomatic. 