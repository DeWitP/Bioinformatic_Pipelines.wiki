# Quality check and assembly of short read data  

## What we will do:  
1. Quality check of sequencing data.  
2. Quality trimming and removing unwanted data.   
3. Assembly of test data sets.  
4. Evaluation of the results.  

## Checking of data quality  
Use "qlogin" to log in to one of the compute nodes as you learned yesterday.   
Before we start the actual quality check:  
Make a folder under `/proj/data19/pipelines2018` (give it the same name as your username) where you keep your own files.   

Copy the files:  
`Test1.fastq.gz`  
`Tst2.fastq.gz`  

from `/proj/data19/pierre/pipelines2018/QC_trimming_and_assembly/` to your own folder.  

Check the sizes of the files.  

As you notice there is a spelling error in the name of the second file.  
	 Correct it so they are named in the same way.  

Uncompress the file `Test1.fastq.gz`.  
How big is it now? View the file to see what it looks like.  
How many sequences are there in the file?  

HINT: Commands you can use to solve the above: `mkdir, cp, ls, mv, gunzip, more/less, wc.` If you need a calculator to figure out how many sequences there are in the file you can use the command `bc`. 
HINT: Remember that you can use the "man" command.  


## Running FastQC on some test sets  
FastQC: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/  
  

Which fastqc?  
    
    $ which fastqc

Which version?  

    $ fastqc -v  

What can it do?
  
    $ fastqc -h  

Want a GUI? It is also possible, but we want to avoid that from now on…  

First test, simply run fastqc on the file you unzipped above:  

    $ fastqc test1.fastq  

Check what happened. Copy the resulting *.zip files to your local computer. Unzip them and inspect the results. 

OK, let’s do the other test sample.  

Fastqc can read the compressed files directly and understands “wildcards” so:  
	
    $ fastqc *.fastq.gz  

Should do the trick.  

While it is running take some time to read through the help of “fastqc” to see what it can do.  

Once samples are finished you can inspect and compare the results of the different datasets as you did before.

How long are the reads?  
Are both samples sequenced with the same technology? 
Did your own test of the number of sequences in the first file correspond to the fastqc report?   
Based on this initial test, what kind of trimming would you suggest?    


## OK, now we are ready to work with some "real" data, let’s start with a genomic dataset:  

1. Make a new work directory for this data and call it something useful.  

2. Copy the files: “Genomic1_fwd_short.fastq.gz” and “Genomic1_rev_short.fastq.gz” 
   These files are forward reads and reverse reads from the same sample. 

3. Run fastqc on these two files.  


## Let's also do it on the transcriptome data we will use tomorrow. 
Make a new folder to hold the transcriptome data:  
The files are located in the subfolder "truncated_RNAseq_data" (should be 23 files in total).   
These samples are multiple replicates from an RNA-seq experiment with two different treatments.  
Run fastqc on all of these files.  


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


Find out how to run trimming on the dataset “Genomic1_fwd_short.fastq.gz” and “Genomic1_rev_short.fastq.gz”.
Adjust settings based on your initial fastqc run.  
This is one example how it might look (but check the help for trim_galore and change things if you like):

    $ trim_galore -q 20 -a AGATCGGAAGAG -a2 AGATCGGAAGAG --paired --length 50 --retain_unpaired Genomic1_fwd_short.fastq Genomic1_rev_short.fastq


Use fastqc on the resulting files to see what happened by comparing to the original files.  
(Trim galore might already have run this for you depending on the settings you used). 

## QC and trimming of transcriptome data:  
Use your newly acquired skills to trim the transcriptome datasets for tomorrow (these are single end data):  
Name the resulting files in a proper way: Like "Original_trimmed.fastq" or similar.
Once you are done, keep them for tomorrow!

## Let's try to assemble the genomic data sets.
You will use a de bruijn based assembler called SOAPdenovo.
You should have a few template files needed for the assembly in the subfolder "assembly_templates".

Make a new folder to hold the files for your assembly.  
Copy the template files here.
Use the command "ln" to make links to your trimmed datasets and the data called “Genomic2_*_short.fastq.gz” already trimmed by me.

    $ ln -s /path/to/trimmed/file


Let's inspect the file "assembly_template.config" first:

    # Assembly config file template for SOAPdenovo to be used in pipelines 2018 course
    # Optimal k is 68 according to an earlier preqc analysis.
    # Change according to test data
    # Pierre De Wit, 1 Nov 2018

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

    #in which order the reads are used while scaffolding, starting with shortest inserts first
    rank=1

    #Using cutoff of 3
    pair_num_cutoff=3

    #Standard mapping length
    map_len=32

    #Pair of fastq files
    q1=
    q2=

    #Single reads
    q=
    q=

    #Genomic data 2
    [LIB]
    #average insert size
    avg_ins=
    #Paired end library, orientation is correct as it is
    reverse_seq=0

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

    #Single reads
    q=
    q= 


Make a copy of that file and make necessary changes in the copy you just made.

Make a sge script that look like this and call it "runSOAP.sge"

    #$ -cwd
    #$ -q Annotation-1
    #$ -pe mpich 8
    #$ -S /bin/bash

    #Actual soap command follows here:
    SOAPdenovo-127mer all -s assembly_1.config -K 67 -R -p $NSLOTS -o assembly_1 1>ass.log 2>ass.err


Make a copy and the changes needed for your own data. 
Check http://soap.genomics.org.cn/soapdenovo.html for details.  

Once you are happy with the config file and the sge-script, use the command "qsub" to submit your assembly job to the queue.  

    $ qsub mySGEscript.sge


This may take a while...
In the meantime let's talk about how to evaluate the results!


## Finally, let's evaluate the results.
Soap will write quite some useful information on the assembly stats in the different log files.
  
Try the script: /usr/local/packages/PBSuite_15.8.24/bin/summarizeAssembly.py  
Run BUSCOs on your own assembly using the sge script "runBUSCOS_template.sge".   
Or, if assemblies take long time we can try on the already assembled data in the subfolder "pre_assembled_data".   
