# Project Plan 
### Linnéa Good 

***
The aim of this project is to obtain a complete genome of L. ferriphilum in order to characterise adaptations and strategies relevant to its lifestyle, as well as to identify differences between the continuous culture and the chalcopyrite-containing bioleaching culture in order to find new strategies to stimulate bioleaching.  

## Analyses 

### 1 Genome assembly of PacBio reads
Software: Canu 

Estimated running time: 11,5 h (2 cores) 

### 2 Assembly quality assessment 
Software: MUMmerplot or QUAST 

Estimated running time: 5-15 min (1 core)

### 3 Structural and functional annotation
Software: Prokka 

Estimated running time: <5 min (2 cores) 

### 4 Synteny comparison with a closely related genome 
Software: MUMmerplot or another graphical tool 

### 5 Reads preprocessing: trimming + quality check (before and after) 
Software: Trimmomatic + FastQC
Estimated running time: 15 min per file (2 cores)

### 6 Mapping and counting RNA-seq reads, and analysing differential expression 
Software: BWA & Htseq & DESeq2 

Estimated running time: 5 + 8 h (2 cores) 

## Timeframe 
### Checkpoints for finished analyses: 
15/4: Genome assembly & genome annotation 

28/4: Synteny comparison 

4/5: RNA mapping 

11/5: Analysis of differential expression 

## Data & Organization 
### Data to be used: 
PacBio long reads and RNA-seq data. 

Overview of the data: 

![files_table](https://user-images.githubusercontent.com/78213575/114411776-c82cee00-9bac-11eb-9a4e-28eab58ba8bb.PNG)

### Organization: 
* Store the metadata in an excel sheet and keep the data structured: one sample per row and one variable per column. Avoid spaces and use consistent, informative names. Save in .csv files. 
* Keep the code in the GitHub repository, but not big data files. 
* Use informative file names to find things easily, and enumerate folders for the different steps of the analysis. 
* Compress big data files such as files in FASTQ and SAM format. 

File structure: 

* GenomeAnalysis
  * analyses
    * 01_genome_assembly
    * 02_quality_assessment
    * 03_annotation
    * 04_synteny_comparison
    * 05_reads_preprocessing
    * 06_mapping_diffexp
  * code 
  * raw_data 