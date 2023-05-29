Sometimes you might wonder where a particular program is installed on the computer. Wouldn't it be great if there were a command that could **locate** any program on the system? Or something that could **find** a particular file in a subdirectory? You're in luck, there are actually programs that can do these things and in this exercise you will learn how to find programs, files and directories. 


# Finding programs
When you type a command in your shell, the computer will start looking for a program with that name in the directories stored in the `PATH` variable ('the path', for short). Return to the exercise about [your environment](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Your-environment) if you need to refresh your memory on environmental variables. While we are at it, let's have a look at what the `PATH` variable has in store:

```bash
[mtop@albiorix ~]$ echo $PATH
/home/mtop/bin:/opt/openmpi/bin:/usr/lib64/qt-3.3/bin:/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/opt/bio/ncbi/bin:/opt/bio/mpiblast/bin:/opt/bio/EMBOSS/bin:/opt/bio/clustalw/bin:/opt/bio/tcoffee/bin:/opt/bio/hmmer/bin:/opt/bio/phylip/exe:/opt/bio/mrbayes:/opt/bio/fasta:/opt/bio/glimmer/bin:/opt/bio/glimmer/scripts:/opt/bio/gromacs/bin:/opt/bio/gmap/bin:/opt/bio/tigr/bin:/opt/bio/autodocksuite/bin:/opt/bio/wgs/bin:/opt/eclipse:/opt/ganglia/bin:/opt/ganglia/sbin:/usr/java/latest/bin:/opt/maven/bin:/opt/pdsh/bin:/opt/rocks/bin:/opt/rocks/sbin:/opt/gridengine/bin/linux-x64:/home/mtop/bin:/usr/local/sge/userspecific:/usr/local/bin/wgs-8.1/Linux-amd64/bin:/usr/local/bin/amos-3.1.0/bin:/usr/local/bin:/usr/local/bin/prokka-1.11/bin:/usr/local/bin/barrnap-0.6/bin:/usr/local/sge/userspecific:/usr/local/bin/wgs-8.1/Linux-amd64/bin:/usr/local/bin/amos-3.1.0/bin
[mtop@albiorix ~]$
````

The output is a list of directories separated by colons (:). The computer will search each of them, in the order they occur, for a program with the name of the command typed and then run that program. This is what you'll see if no program with that name exists:

```bash
[mtop@albiorix ~]$ hello
-bash: hello: command not found
[mtop@albiorix ~]$ 
```

This means that there is no program called `hello` located in any of the directories in the path. Such a program might be located somewhere else, but your shell can't find it right now.

Sometimes a program is installed in many different locations in your path. You can find them using the command `whereis`:

```bash
[mtop@albiorix ~]$ whereis vim
vim: /usr/bin/vim /usr/local/bin/vim /usr/share/vim /usr/share/man/man1/vim.1.gz
[mtop@albiorix ~]$
```

In this example we're looking for the text editor `VIM` and find the binary program (`/usr/bin/vim` and `/usr/local/bin/vim`), the source files (`/usr/share/vim`), and the manual pages (`/usr/share/man/man1/vim.1.gz`) for the program. Alright, so we have two binaries to chose from. Which one is first found when searching the directories in the `PATH` variable? Let's find out:

```bash
[mtop@albiorix ~]$ which vim
/usr/local/bin/vim
[mtop@albiorix ~]$
```

OK, so when typing `vim` in the shell it is the version of the program installed in `/usr/local/bin` that will be executed.

# Finding files
Finding regular files and directories is just as easy as finding a program. On Albiorix, move over to the directory `/nobackup/data18/Assembly_exercise/files` to see if there are any PDF files located there (if you are working on your local machine or on another remote server you can instead move to e.g. the directory `/tmp` or `/`). 

```bash
[mtop@albiorix ~]$ cd /nobackup/data18/Assembly_exercise/files/
[mtop@albiorix files]$ 
```

Notice how the prompt (`[mtop@albiorix ~]$`) changed to indicate that you moved from your home directory `~` to a directory called `files`. Now, search for PDF files like this:

```bash
[mtop@albiorix files]$ find -name '*.pdf'
./supplementary_material_bbz058.pdf
./AllPaths-LG_Manual.pdf
```

Note how we used the string `*.pdf` to indicate "files of any name that end with .pdf". The character \* is a [wildcard character](https://en.wikipedia.org/wiki/Wildcard_character) that here represents "any number of any type of character". Each line contains the path to a PDF files in this directory (or a subdirectory). Also note that each path begins with the character `.`. This character has a special meaning in Unix, where it represents the current working directory (e.g. `/nobackup/data18/Assembly_exercise/files`). 

You can have a look at one of the files like this:

```bash
[mtop@albiorix files]$ xdg-open AllPaths-LG_Manual.pdf
```
 
In bioinformatics you'll often create very many, and very large files. These files may cause problems by filling up your filesystem and increasing your backup costs, so it is a good idea to keep an eye on them so that you can compress them or simply remove them after an analysis is finished. You can find files that are larger then, say, 1M like this:

```bash
[mtop@albiorix files]$ find -size +1M
./supplementary_material_bbz058.pdf
[mtop@albiorix files]$ 
```

And you'll find empty files like this:

```bash
[mtop@albiorix files]$ find -empty
./empty_file.txt
[mtop@albiorix files]$ 
```

You can read more about the find command [here](https://www.linux.com/training-tutorials/10-tips-using-gnu-find).

# Find things fast
The find command can sometimes be a bit slow, for example if you are searching directories with lots of files. There is a (sometimes) faster way of finding files called `locate`. The computer will on a regular basis go over all the files on the system and store their location in a database. Searching this database is much faster then searching the whole filesystem for a particular file. Here we try to locate a file called "beagle_optimiser":

```bash
[mtop@albiorix files]$ locate bamboozle
/export/home/local/modulefiles/NGS/bamboozle
/export/home/local/modulefiles/NGS/bamboozle/v1.1
[mtop@albiorix files]$
```

Note how it also found the files `.git` and `README`. The reason for that is that they have the word "beagle_optimiser" in their path. The downside with the `locate` command is that it may take some time before a file is incorporated into the database, making this command less useful for newly created files. 