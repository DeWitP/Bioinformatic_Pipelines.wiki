A number of variables such as the name of your home directory, your username and default text editor are stored in something called environmental variables. To view these you use the command `env`.

```bash
[pierre@rackham3 ~]$ env
MANPATH=:/opt/puppetlabs/puppet/share/man:/usr/share/man:/sw/uppmax/man:/opt/thinlinc/share/man
XDG_SESSION_ID=27561
HOSTNAME=rackham3.uppmax.uu.se
__LMOD_REF_COUNT_MODULEPATH=/sw/mf/rackham/applications:1;/sw/mf/rackham/build-tools:1;/sw/mf/rackham/compilers:1;/sw/mf/rackham/data:1;/sw/mf/rackham/environment:1;/sw/mf/rackham/libraries:1;/sw/mf/rackham/parallel:1
TERM=xterm-256color
SHELL=/bin/bash
LMOD_ROOT=/usr/share/lmod
HISTSIZE=1000
TMPDIR=/scratch
LMOD_DEFAULT_MODULEPATH=/sw/mf/rackham/applications:/sw/mf/rackham/build-tools/:/sw/mf/rackham/compilers/:/sw/mf/rackham/data/:/sw/mf/rackham/environment/:/sw/mf/rackham/libraries/:/sw/mf/rackham/parallel/
MODULEPATH_ROOT=/sw/mf/rackham
SSH_CLIENT=130.241.163.7 62857 22
LMOD_PKG=/usr/share/lmod/lmod
QTDIR=/usr/lib64/qt-3.3
QTINC=/usr/lib64/qt-3.3/include
LMOD_VERSION=8.2.7
MODULE_INCLUDE=/sw/mf/common/includes
SSH_TTY=/dev/pts/85
__LMOD_REF_COUNT_LOADEDMODULES=uppmax:2
QT_GRAPHICSSYSTEM_CHECKED=1
MODULE_MACH=x86_64
USER=pierre
SNIC_RESOURCE=rackham
...
[pierre@rackham3 ~]$
```

Here we see, for example, that my username is `pierre` and the computer I'm loged into is `rackham3.uppmax.uu.se` (HOSTNAME). We can also retrieve values for specific variables like this:

```bash
[pierre@rackham3 ~]$ echo $SHELL
/bin/bash
[pierre@rackham3 ~]$
```

`SHELL` is the name of the environmental variable, and `$SHELL` represents the value of that variable. Try for example to type `echo SHELL` and see what happens.

An alternative way of finding information about your environment is with this command:
```bash
[pierre@rackham3 ~]$ env | grep "HOME"
HOME=/home/pierre
MODULESHOME=/usr/share/lmod/lmod
[pierre@rackham3 ~]$
```

This command list all lines in the environment that contain the word "HOME", showing the location of your home directory and also the home directory for modules.

In order to change your environment, and to run different versions of software, many remote servers use the "module" system. You can see which modules are available by typing `module avail`. You can scroll down the list with the arrow keys. Note that there sometimes are many versions available of the software you might want to use, so pick the correct version for your needs.

Say that we want to run a python script that requires python3, version 3.10. We can ensure that we are using the right version of python by loading the correct module, and then checking the version loaded:

```bash
[pierre@rackham3 ~]$ module load python3/3.10.8
[pierre@rackham3 ~]$ python3 -V
Python 3.10.8
[pierre@rackham3 ~]$
```

Now we know how to view our environmental variables and the next step is to add new ones. Let's say we want to store the current time and date in a variable so that we can use it later. We can call the variable `NOW` but first let's make sure it does not already exist:

```bash
[pierre@rackham3 ~]$ echo $NOW

[pierre@rackham3 ~]$
```
Great. This variable name is free, as indicated by `echo` only returning an empty line. Next we'll store the current time and date in `NOW`:

```bash
[pierre@rackham3 ~]$ export NOW=`date`
[pierre@rackham3 ~]$ echo $NOW
Wed Jun 7 10:57:34 CEST 2023
[pierre@rackham3 ~]$
```

Make sure you find the character \` (which is different from ´ and ') on your keyboard. Here, `date` is enclosed by \` characters which indicates that the output from the program should be stored in the variable `NOW`. Compare this to just typing `export NOW=date`. What is the output of `echo $NOW`? Don't forget to reset the variable to the current time and date afterwards with the command: 

```
export NOW=`date`
```

Let's wrap things up and put our new variable to use in a small (but rather silly) oneliner.

```bash
[pierre@rackham3 ~]$ echo "The exercise started on $NOW and finished on `date`"
The exercise started on Wed Jun  7 10:57:34 CEST 2023 and finished on Wed Jun  7 10:58:15 CEST 2023
[pierre@rackham3 ~]$
```