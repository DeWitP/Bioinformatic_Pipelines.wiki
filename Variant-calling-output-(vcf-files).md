## Variant calling output file format

Output of variant calling software is usually encoded in Variant Calling Format (VCF) files. These files contain information about all polymorphic loci in a dataset, along with quality scores, genotype information for indviduals used in the calling, and many different statistics. We will today, as a final exercise, examine a vcf file and see how we can pull out interesting pieces of information from the file.

## Resource:

[VCFtools](https://vcftools.github.io/index.html)

[BCFtools](http://www.htslib.org/download/)

## VCF file structure

Vcf files (and their binary compressed counterparts BCF files), just like SAM/BAM files contain a header and a data part.

In a vcf file, the header lines always begin with "##", making them easy to grep using the regular expression term `^##` (where the hat means the beginning of the line). You can also get rid of the header with an inverse grep: `grep -v` . 

Just like in a SAM/BAM file, the header contains information about the file, and also a history of the analysis steps it has gone through. So it can be very important, don't throw it away!

The last line of the header only has one #, and contains all the information about the columns in the data part of the file, so this line is critical. 

A normal formatting of the data section of a vcf file contains the following columns:


```bash
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	SAMPLE1	SAMPLE2	SAMPLE3	SAMPLE4	...
```

Where:

* The first 5 columns contain information about the position of the variant and the reference and alternative allele.
* Column 6 has the variant quality score (phred scale).
* Column 7 has information if the putative variant has passed previous filters applied to it, or if it has failed one or more.
* Column 8 contains more information about the putative variant site, in terms of different types of mapping statistics extracted from the bam files.
* Column 9 - IMPORTANTLY - has information about how the following columns (the sample information) are structured.
* Finally, columns 10+ contain sample-specific information, such as genotype likelihoods, probabilities, sequencing depths, allele depths, etc etc. The included statistics depend on the variant calling software settings.

As an example, the fields in column 9 and 10 for one line (one variant) could look like this:

```bash
FORMAT                          SAMPLE1
GT:AB:AD:DP:FA:GQ:MQ0:PL	0/1:0.55:550,450:1000:0.450:99:0:6120,0,410
```

Where we can see from column 9 that each information field is separated by a colon. In this case, the provided data for the sample in column 10 are: GT, AB, AD, DP, FA, GQ, MQ0 and PL. What these abbreviations mean can be found in pp. 5-6 [here](https://samtools.github.io/hts-specs/VCFv4.2.pdf).

The most important piece of information can be the most probable genotype (the GT field), where 0/0 is a homozygote for the ref allele, a 1/1 is a homozygote for the alt allele, and 0/1 is a heterozygote. But equally important is the genotype quality field (phred scale) and the relative genotype probabilities (how sure are we that the most probable genotype is the true genotype?).

## Exercise

First, connect to your interactive allocation on the compute node using `ssh`(or create a new allocation using `salloc`if the old one has expired), and then move into your directory where you have been working on the herring data. You also need to load the required modules:

    $ module load bioinfo-tools
    $ module load vcftools/0.1.16

Now, examine one of your vcf output files from the herring mapping exercise earlier today. By using a combination of `grep` and `head`, you can pull out the last line of the header and the first 50 variants in the file, save them to a new file, open it using `gedit` or `less -S`, and try to answer the following questions:

1. Are all variants SNPs or are there also InDel variants in your vcf file?

2. Which genotype fields are encoded in your vcf file? What do they mean? 

3. What is the range of the sequencing depth for the variants?

## Filtering

As fun as it is to manually extract data from vcf files, it can be time-consuming. Therefore, we have software that can help us and simplify the task. One very useful such is [vcftools](https://vcftools.github.io/index.html). Check out all the options of the software with

    $ man vcftools

You can filter variants for example based on SNP/genotype quality, depth, allele frequency, missing data, heterozygote or Hardy-Weinberg bias, or you can exclude sets of individuals or loci in certain genomic regions. The general syntax for vcftools is (a simple example just excluding loci with more than 20 % missing data and non-biallelic loci):

    $ vcftools --vcf INPUTFILE.vcf --remove-filtered-all --max-missing 0.8  --min-alleles 2 --max-alleles 2 --recode --recode-INFO-all --out OUTPUTFILEPREFIX 

Now, use vcftools to filter your vcf file, and see how many loci remain after (do each step consecutively):

1. Filtering out non-biallelic loci

2. Filtering our SNPs with QUAL < 30

3. Filtering out loci with more than 20 % missing data

4. Filtering out loci with a minor allele frequency < 0.1

5. Remove all indels, keeping just SNPs


## Output data

vcftools can also extract and summarize data from a vcf file in multiple ways. You already did Fst in the previous exercise, but you can also get information about linkage disequilibrium, deviations from Hardy-Weinberg equilibrium, or statistics about depth distributions. You can also output a genotype matrix that can be used in classical population genetics software such as GENEPOP.

The general syntax for outputting stats from a vcf file is: 

    $ vcftools --vcf INPUTFILE.vcf --out OUTPUTFILEPREFIX --OUTPUT_OPTION

Use this tool to:

1. Output a 012 genotype matrix.

2. Calculate transition-transversion ratio as a function of SNP quality threshold

3. Output Tajima's D along the chromosome with a window size of 10 KB

4. Calculate the relatedness among individuals

5. Calculate the inbreeding coefficient for each individual
