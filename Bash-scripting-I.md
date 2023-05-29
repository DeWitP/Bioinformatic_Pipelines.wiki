In the exercise on [file permissions](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/File-permissions/) you learned how to create empty files and make them executable. In this exercise we'll see how we can put these skill to use, by creating a simple bash script without even using a text editor!

Assuming that your current working directory is your home directory, let's have one more look at the file `hello_world.sh` (Hint: `cd` with no options will take you back to your home directory. The command `pwd` will confirm that you are in the right place.)

```bash
[mtop@albiorix ~]$ ls -l hello_world.sh
-rwxr-xr-x 1 mtop diatom 0 Oct 23 13:07 hello_world.sh
[mtop@albiorix ~]$ 
``` 

We know that the file is empty since there is a zero between the group name "diatom" and the time stamp "Oct 23 13:07". Do you remember how to confirm this using the command `find`? If not, have a look [here](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Finding-files) again.

Next, let's add some content to the file, and run the script for the first time:

```bash
[mtop@albiorix ~]$ echo "echo Hello World" > hello_world.sh 
[mtop@albiorix ~]$ sh hello_world.sh 
Hello World
[mtop@albiorix ~]$
``` 

The string "echo Hello World" was not sent to screen as we have seen before. Instead it was redirected, using ">", to our script. Finally we used the shell `sh` to execute the file, which subsequently executed the command `echo Hello World` that we had stored in the file.