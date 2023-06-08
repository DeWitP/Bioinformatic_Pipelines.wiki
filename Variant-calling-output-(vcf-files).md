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


