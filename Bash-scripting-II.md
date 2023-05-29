In the previous exercise on [bash scripting](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Bash-scripting-I) you learned how to add commands to a text file and execute it using the command `sh`. In this exercise we'll practice how to change our script with a text editor and to turn it into a standalone program.

The first thing we have to add to our script is some code that will let your shell know how to interpret the content of the script. This so-called "shebang" has to go on the first row of the file, and you can add it using your favourite [text editor](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Text-editors). In this example I'll use `nano`.

```bash
[mtop@albiorix ~]$ nano hello_world.sh
``` 

...which will produce an output similar to this:

```bash
  GNU nano 2.0.9               File: hello_world.sh                                     

echo Hello World








^G Get Help   ^O WriteOut   ^R Read File  ^Y Prev Page  ^K Cut Text   ^C Cur Pos
^X Exit       ^J Justify    ^W Where Is   ^V Next Page  ^U UnCut Text ^T To Spell
```

On the first line we see the command `echo Hello World` that we added previously. Let's move that down a couple of lines and add a shebang in its place:

```bash
  GNU nano 2.0.9               File: hello_world.sh                           Modified  

#!/bin/bash

echo Hello World




^G Get Help   ^O WriteOut   ^R Read File  ^Y Prev Page  ^K Cut Text   ^C Cur Pos
^X Exit       ^J Justify    ^W Where Is   ^V Next Page  ^U UnCut Text ^T To Spell
```

There you go. Close the file (Ctrl + X (which `nano` calls "^X"), and then press "y"), and run your script without `sh` this time.

```bash
[mtop@albiorix ~]$ ./hello_world.sh 
Hello World
[mtop@albiorix ~]$
```

Recall from the exercise about [finding files](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Finding-files) that the shell will look in the directories stored in the `PATH` variable each time you type a command. In this example, we say "in the present working directory (abbreviated to a dot), find the executable file `hello_world.sh` and follow the instructions in it".

Let's open the file again and make the script more dynamic. Change the script to look like this:

```bash
#!/bin/bash

echo Hello $USER  
```

```bash
[mtop@albiorix ~]$ ./hello_world.sh 
Hello mtop
[mtop@albiorix ~]$ 
``` 

Do you remember how the shell stores your username? If not, have a look [here](https://github.com/The-Bioinformatics-Group/Learning_Unix/wiki/Your-environment) again before you continue.

You can add some other commands to the script you just made, for instance displaying time (use the command `date`) and working directory (`pwd`) with text. 