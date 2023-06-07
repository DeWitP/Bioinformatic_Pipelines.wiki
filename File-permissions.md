Not all files are created equal. Some are more important then others and needs to be protected (e.g. the file `/etc/passwd` that contains information about user accounts). Let's have a look at `/etc/passwd` to see how it is protected:

```bash
[pierre@rackham3 ~]$ ls -l /etc/passwd
-rw-r--r-- 1 root root 3986 Apr  5 09:51 /etc/passwd
[pierre@rackham3 ~]$ 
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
[pierre@rackham3 ~]$ ls -l /usr/bin/vi 
-rwxr-xr-x 1 root root 928200 Dec 15  2020 /usr/bin/vi
[pierre@rackham3 ~]$ 
```

The character "x" here indicates that the owner, group and everyone else have e**x**ecution rights for this file. This means we are allowed to run this program.

# Changing file permissions
Now it's time to create a file of our own and manipulate the permissions for that file. First, make sure you are back in your home directory by typing `cd` with no options:

```bash
[pierre@rackham3 pipelines_2023_data]$ cd
[pierre@rackham3 ~]$
```

Then create an empty file and look at its file permissions:

```bash
[pierre@rackham3 ~]$ touch hello_world.sh
[pierre@rackham3 ~]$ ls -l hello_world.sh
-rw-rw-r-- 1 pierre pierre 0 Jun  7 13:42 hello_world.sh
[pierre@rackham3 ~]$
```

As the owner of the file `hello_world.sh`, I have both read and write permissions but I'm not allowed to run this file as a program. It is not (yet) executable, but we can change that using `chmod`:

```bash
[pierre@rackham3 ~]$ chmod u+x hello_world.sh 
[pierre@rackham3 ~]$ ls -l hello_world.sh
-rwxrw-r-- 1 pierre pierre 0 Jun  7 13:42 hello_world.sh
[pierre@rackham3 ~]$
```

We can in a similar way add (`+`) or remove (`-`) the `r`, `w` and `x` permissions for groups (`g`) and everyone else (`o`). We can also change the permissions for all type of users at once, like this:

```bash
[pierre@rackham3 ~]$ chmod +x hello_world.sh 
[pierre@rackham3 ~]$ ls -l hello_world.sh
-rwxrwxr-x 1 pierre pierre 0 Jun  7 13:42 hello_world.sh
[pierre@rackham3 ~]$
```

With an executable `hello_world.sh` script we can now add some code to the file and use it as a program, also called and "executable".

```bash
[pierre@rackham3 ~]$ echo "echo Hello World" > hello_world.sh
```

...and we can run the program with the following command:

```bash
[pierre@rackham3 ~]$ ./hello_world.sh
```

Take some time to play around with the `chmod` command before you continue.