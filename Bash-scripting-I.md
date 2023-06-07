In the exercise on [file permissions](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/File-permissions/) you learned how to create empty files and make them executable. In this exercise we'll see how we can put these skill to use, by creating a simple bash script without even using a text editor!

Assuming that your current working directory is your home directory, let's have one more look at the file `hello_world.sh` (Hint: `cd` with no options will take you back to your home directory. The command `pwd` will confirm that you are in the right place.)

```bash
[pierre@rackham3 ~]$ ls -l hello_world.sh
-rwxrwxr-x 1 pierre pierre 0 Jun  7 14:06 hello_world.sh
[pierre@rackham3 ~]$ 
``` 

We know that the file is empty since there is a zero between the group name "pierre" and the time stamp "Jun  7 14:06". Do you remember how to confirm this using the command `find`? If not, have a look [here](https://github.com/DeWitP/Bioinformatic_Pipelines/wiki/Finding-files) again.

Next, let's add some content to the file, and run the script for the first time:

```bash
[pierre@rackham3 ~]$ echo "echo Hello World" > hello_world.sh 
[pierre@rackham3 ~]$ sh hello_world.sh 
Hello World
[pierre@rackham3 ~]$
``` 

The string "echo Hello World" was not sent to screen as we have seen before. Instead it was redirected, using ">", to our script. Finally we used the shell `sh` to execute the file, which subsequently executed the command `echo Hello World` that we had stored in the file.