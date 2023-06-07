# Quality check  of short read data  

## What we will do:  
1. Quality check of sequencing data.  
2. Quality trimming and removing unwanted data.   
3. Evaluation of the results.  

## Checking of data quality  
Use "salloc" to log in to one of the compute nodes as you learned yesterday.   
Before we start the actual quality check:  
If you haven't done so already, make a folder under `/proj/pipelines_2023_data/nobackup` (give it the same name as your username) where you keep your own files.  

In this assembly exercise we will use Illumina RNA-Seq data from a marine crustacean, just to showcase the steps used in quality control.

Create a directory called "QC_exercise" or something similar, and move into this folder. Then copy the data files to your directory, they are located in: `/proj/pipelines_2023_data/nobackup/RNAseq_data`, and unzip them using `gunzip` like we did yesterday.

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

    $ fastqc *fastq 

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

    $ module load Trim_Galore/v0.4.2

And also load cutadapt at the same time:   

    $ module load cutadapt/v1.10

Have a look at the different options available for trim_galore:

    $ trim_galore -h

This is one example how it might look (but check the help for trim_galore and change things if you like and also make sure to give the correct file names):

    $ trim_galore -q 20 -a AGATCGGAAGAG -a2 AGATCGGAAGAG --paired --length 50 --retain_unpaired FILE1.fastq.gz FILE2.fastq.gz


Use fastqc on the resulting files to see what happened by comparing to the original files.  
(Trim galore might already have run this for you depending on the settings you used). 

Some of the Kordia sp. datasets has a very high read coverage. Try to make a subset of high quality reads (long length and high phread score quality) that corresponds to roughly 20-50 times coverage. Use the information about the read length, number of reads and genome size to figure out how many reads you need. 

## QC and trimming of transcriptome data:  
Use your newly acquired skills to trim the transcriptome datasets for tomorrow (these are single end data):  
Name the resulting files in a proper way: Like "Original_trimmed.fastq" or similar.
Once you are done, keep them for tomorrow!

## Let's try to assemble the genomic data sets.
You will use a de bruijn based assembler called SOAPdenovo.
There are a few template files needed for the assembly in `/proj/data19/pierre/pipelines2018/Kordia_sp_SMS9`. They are called `runSOAP_template.sge` and `assembly_template.config`.

Make a new folder to hold the files for your assembly.  
Copy the template files here.
Use the command `ln` to make links to your trimmed datasets.

    $ ln -s /path/to/trimmed/file

HINT: `man ln`


Let's inspect the file "SOAP_template.config" first:

```bash
# Assembly config file template for SOAPdenovo to be used in pipelines 2018 course
# Optimal k is 69 according to an earlier preqc analysis.

#maximal read length
max_rd_len=

#Genomic data 1
[LIB]
#average insert size
avg_ins=
#Paired end library, orientation is correct as it is
reverse_seq=0

#Use this library for all steps
asm_flags=3

#In which order the reads are used while scaffolding, starting with shortest inserts first
rank=1

#Using cutoff of 3
pair_num_cutoff=3

#Standard mapping length
map_len=32

#Pair of fastq files
q1=
q2=

#Genomic data 2
[LIB]
#average insert size
avg_ins=

#Paired end library, orientation is correct as it is (0); MP library, orientation reversed (1)
reverse_seq=1

#Use this library for all steps
asm_flags=3

#in which order the reads are used while scaffolding, starting with shortest inserts first
rank=2

#Using cutoff of 3
pair_num_cutoff=3

#Standard mapping length
map_len=32

#Pair of fastq files
q1=
q2=
```

Make necessary changes in the copy you just made. As you can see the value for the maximal read length in each dataset and the average insert size has to be added. Also the correct names of the input files has to be included.

Make a sge script that look like this and call it "runSOAP.sge"

```bash
#$ -cwd
#$ -q Annotation-1
#$ -pe mpich 40
#$ -S /bin/bash

module load SOAPdenovo2/r240

K=69
CONFIG=SOAP_template.config

#Actual soap commands follows here:
SOAPdenovo-127mer sparse_pregraph -s $CONFIG -K $K -z 5484998 -d 3 -R -o assembly_1 -p $NSLOTS 1>pregraph.log 2>pregraph.err

SOAPdenovo-127mer contig -s $CONFIG -g assembly_1 -R -p $NSLOTS 1>contig.log 2>contig.err

SOAPdenovo-127mer map -s $CONFIG -g assembly_1 -k $K -p $NSLOTS 1>map.log 2>map.err

SOAPdenovo-127mer scaff -g assembly_1 -p $NSLOTS  1>scaff.log 2>scaff.err
``` 

Make a copy and the changes needed for your own data (e.g. the name of the configuration file). 
Check http://soap.genomics.org.cn/soapdenovo.html for details.  

Once you are happy with the config file and the sge-script, use the command "qsub" to submit your assembly job to the queue. Make sure you are not logged in to one one of the compute nodes when you submit the SGE script to the queue.

    $ qsub runSOAP.sge


This may take a while...

## Finally, let's evaluate the results.
Soap will write quite some useful information on the assembly stats in the different log files. Look at these results to see if the assembly parameters can be modified in order to improve the result. For example, did you specify the correct insert sizes for your libraries. If not, update your configuration file and restart the analysis. Do this until you are happy with the result. Further information about the assembly result can be found using the follosing commands:
  
Try the script: /usr/local/packages/PBSuite_15.8.24/bin/summarizeAssembly.py

You can also get information about the length distribution of the resulting contigs with the following command:
```bash
$ fp.py --length <ASSEMBLY_FILE>.fasta | sort -nr > LENGTH.txt
```
Run BUSCOs on the assembly using the sge script "runBUSCOS_template.sge".   

Is the result good enough for e.g. being published as a new reference genome? If not, how could the assembly be improved? Discuss with the teachers and the other students.