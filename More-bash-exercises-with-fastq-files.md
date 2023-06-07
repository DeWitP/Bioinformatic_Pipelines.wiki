Using `grep` in combination with other commands can be a very powerful tool. Below, we will work through some exercises that will highlight the utility of these commands for working with large text files such as fastq files. 
The files we will use can be downloaded using the following commands:

```bash
[pierre@rackham3 ~]$ wget --no-check-certificate https://github.com/DeWitP/Bioinformatic_Pipelines/raw/master/RNA-Seq_materials/data/FR32_ATCACG_before.fastq.gz
[pierre@rackham3 ~]$ wget --no-check-certificate https://github.com/DeWitP/Bioinformatic_Pipelines/raw/master/RNA-Seq_materials/data/FR82_GGCTAC_after.fastq.gz
```

Then you can uncompress the files with the command:

```bash
[pierre@rackham3 ~]$ gunzip *.gz
```

### Exercise 1. 
Use `cat` piped together with `grep` to pull out all the identifier lines from the files `FR32_ATCACG_before.fastq` and `FR82_GGCTAC_after.fastq`, and redirect them into a new file called "identifiers_combined.txt"

### Exercise 2. 
Pull out all of the identifiers belonging to sample FR32 from "identifiers_combined.txt", using the barcode sequence at the end of the identifier.

### Exercise 3. 
The FASTA sequence format is the standard used for regular sequence data. The format looks like this:

`>Identifier`

`ATATCATCAGAGAC… `

We want to convert our fastq files to one big FASTA file. 

Step one - get rid of the quality score and “+” lines in the fastq files (Hint: Using `grep`, you can print any number of lines after the line matching the argument. Use the manual page to find out how.) 

Step two - insert the character `>` at the beginning of the identifier lines. Finding and replacing in the bash shell can be done using the `sed` command. The syntax for this command is as follows: 

`sed -i 's/TEXT_TO_BE_REPLACED/REPLACEMENT_TEXT/g' FILENAME`