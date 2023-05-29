Not all files are created equal. Some are more important then others and needs to be protected (e.g. the file `/etc/passwd` that contains information about user accounts). Let's have a look at `/etc/passwd` to see how it is protected:

```bash
[mtop@albiorix ~]$ ls -l /etc/passwd
-rw-r--r-- 1 root root 10275 Oct 20 11:42 /etc/passwd
[mtop@albiorix ~]$ 
```

The first part of the output (`-rw-r--r--`) indicates the permissions for this file. The output also tells us that the file is owned by the user "root" (first occurrence of "root" in the output) and the group "root" (second occurrence)

The weird looking permission string holds the following information:

* This is a regular file (first character is "-", a "d" would indicate a `directory`)

    **-** rw-r--r-- 

* The owner "root" has **r**ead and **w**rite permissions (characters 2-4)

    \- **rw-** r--r-- 

* The group "root" has **r**ead permissions (characters 5-7)

    -rw- **r--** r-- 

* Everyone else has **r**ead permissions (characters 8-10)

    -rw-r-- **r--** 

OK, so we (category "everyone else") have rights to read this file but not change/write to it. Let's have a look at one more file. This time we'll look at a binary (program) file:

```bash
[mtop@albiorix ~]$ ls -l /usr/bin/vi 
-rwxr-xr-x 1 root root 2137360 Sep  2 13:28 /usr/bin/vi
[mtop@albiorix ~]$ 
```

The character "x" here indicates that the owner, group and everyone else have e**x**ecution rights for this file. This means we are allowed to run this program.

# Changing file permissions
Now it's time to create a file of our own and manipulate the permissions for that file. First, make sure you are back in your home directory by typing `cd` with no options:

```bash
[mtop@albiorix files]$ cd 
[mtop@albiorix ~]$
```

Then create an empty file and look at its file permissions:

```bash
[mtop@albiorix ~]$ touch hello_world.sh
[mtop@albiorix ~]$ ls -l hello_world.sh
-rw-r--r-- 1 mtop diatom 0 Oct 23 13:07 hello_world.sh
[mtop@albiorix ~]$
```

As the owner of the file `hello_world.sh`, I have both read and write permissions but I'm not allowed to run this file as a program. It is not (yet) executable, but we can change that using `chmod`:

```bash
[mtop@albiorix ~]$ chmod u+x hello_world.sh 
[mtop@albiorix ~]$ ls -l hello_world.sh
-rwxr--r-- 1 mtop diatom 0 Oct 23 13:07 hello_world.sh
[mtop@albiorix ~]$
```

We can in a similar way add (`+`) or remove (`-`) the `r`, `w` and `x` permissions for groups (`g`) and everyone else (`o`). We can also change the permissions for all type of users at once, like this:

```bash
[mtop@albiorix ~]$ chmod +x hello_world.sh 
[mtop@albiorix ~]$ ls -l hello_world.sh
-rwxr-xr-x 1 mtop diatom 0 Oct 23 13:07 hello_world.sh
[mtop@albiorix ~]$
```

With an executable `hello_world.sh` script we can now add some code to the file and use it as a program, also called and "executable".

```bash
[mtop@albiorix ~]$ echo "echo Hello World!" > hello_world.sh
```

...and we can run the program with the following command:

```bash
[mtop@albiorix ~]$ ./hello_world.sh
```

Take some time to play around with the `chmod` command before you continue.