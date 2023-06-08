# Quality check  of short read data  

## What we will do:  
1. Quality check of sequencing data.  
2. Quality trimming and removing unwanted data.   
3. Evaluation of the results.  

## Checking of data quality  
Use "salloc" to log in to one of the compute nodes as you learned yesterday.   
Before we start the actual quality check:  
If you haven't done so already, make a folder under `/proj/pipelines_2023_data/nobackup` (give it the same name as your username) where you keep your own files.  

In this assembly exercise we will use Illumina whole-genome data from a marine bivalve, just to showcase the steps used in quality control. There are 3 biological samples in the dataset (VAGS_20, VAGS_21 and VAGS_22). The data is from paired-end sequencing, so each biological sample has two files with matching names, in which the read identifiers will also match each other in the best of worlds. 

Create a directory called "QC_exercise" or something similar within your personal directory, and move into this folder. Then copy the data files to your directory, they are located in: `/proj/pipelines_2023_data/nobackup/QC_data`, and unzip them using `gunzip` like we did yesterday.

Check the sizes of the files, and also count the number of sequences in each of them.  

HINT: Commands you can use to solve the tasks described above: `mkdir, cp, ls, wc.` If you need a calculator to figure out how many sequences there are in the file you can use the command `bc`. 
HINT: Remember that you can use the "man" command.  


## Running FastQC on some test sets  
FastQC: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/  

Loading the right modules for running FastQC:

    $ module load bioinfo-tools
    $ module load FastQC/0.11.9

Which fastqc?  
    
    $ which fastqc

Which version?  

    $ fastqc -v  

What can it do?
  
    $ fastqc -h  

Want a GUI? It is also possible, but we want to avoid that from now on…  

First test, simply run fastqc on the files you copied above:  

    $ fastqc *fq 

Check what happened. Copy the resulting *.zip files to your local computer. Unzip them and inspect the results. 

While it is running take some time to read through the help of “fastqc” to see what it can do.  

Once samples are finished you can inspect and compare the results of the different datasets.

How long are the reads?  
Did your own test of the number of sequences in the first file correspond to the fastqc report?   
Based on this initial test, what kind of trimming would you suggest? Discuss a strategy with the teachers and the other students.   


## We are now ready to start trimming our datasets.  

There are many different options for trimming.   
We will use software called Trim_galore and cutadapt  
There are several different versions installed on the system.    
Running the following will list your options:  

    $ module avail

In order to load the right version try:   

    $ module load TrimGalore/0.6.1

And also load cutadapt at the same time:   

    $ module load cutadapt/4.0

Have a look at the different options available for trim_galore:

    $ trim_galore -help

This is one example how it might look (but check the help for trim_galore and change things if you like and also make sure to give the correct file names):

    $ trim_galore -q 20 -a AGATCGGAAGAG -a2 AGATCGGAAGAG --paired --length 50 --clip_R1 6 --clip_R2 6 --retain_unpaired FILE1.fastq.gz FILE2.fastq.gz


Note that the first 12 bases of the adapter sequence for the Nextera Transposase is: CTGTCTCTTATA .

Use fastqc on the resulting files in the same way as described above to see what happened by comparing to the original files.
(Trim galore might already have run this for you depending on the settings you used). 

Have the issues been solved?

Finally, examine the paired and unpaired output files. How many of the trimmed reads still have pair mates? How many reads are unpaired?
