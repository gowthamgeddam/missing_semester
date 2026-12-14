# Lecture 1: Course Overview and the Shell

As a computer science student, we all will be using lots of tools for programming. But how to use them effectively? no one teaches. Let's learn about such tools and interesting ways to use them, so that we can be more productive in our learning and programming.

## Shell
- Shell is a command line interface(CLI) through which we can interact with our computer instead of using buttons and sliders(GUI - Graphical User Interface)
- We can do much more things with shell than we can do with GUI or visual interfaces. Textual tools are built to be composible with one another and tons of different ways to combine and automate them.  
- On Linux, MacOS terminal application will let us use shell. In Windows also there is [terminal](https://aka.ms/terminal) application which will allow us to use shell but most of the commands discussed here will be based on "bash" shell (Born Again SHell)

### Shell prompt
- When we open a terminal, we will see a single line at the top which is called "Shell Prompt" and blinking cursor denotes that the terminal is waiting for us to give commands to it.
- Shell prompt may look similar to this
    ```
    user@laptop:~$
    ```
    - where first there is username
    - then `@` symbol and the device name
    - then `~` symbol which denotes that we are home directory
    - then dollar symbol `$` which means that you are a normal user (and not root)
    - then blinking cursor where you can give commands
- You can customize the prompt in many ways to your liking, but that's not the focus.
- Commands can be used to run programs giving arguments and also do file manipulations etc.

Let's see some useful commands  

### `date`
Writing `date` at the prompt and hit enter/return will run "date" program and outputs date and time

> We can also give arguments while running a program to modify the behaviour of the problem.  

### `echo`
echo is a program that takes input text and prints it out. We can give text as an argument and it will print it to the terminal.  
- Eg: `echo Hello` will print "Hello" to the terminal <!-- without quotes -->
- Eg2: You can escape characters using backslash `\`.
    ```sh
    echo Hello\ World
    ```
    - Since we escape space, Hello World is considered as single argument, if we don't escape space, then hello and world will be considered as two arguments.
> Arguments are seperated by a space

Now how does the shell know what these commands are supposed to 
do?

Well you computer comes with few (or a lot of) built-in terminal based programs.

### Environment Variables
- Shell knows the location of a program in file system by use of **Environment Variable**
- These are automatically set everytime you open a shell, you don't need to do manually
- They store where is your home directory, what's your username etc.
- Most importantly, Path variable which stores list of paths in which the shell have to search for programs.
- You can check it using
    ```sh
    echo $PATH
    ```
- Also to find the path of a program, you can use `which`
    ```sh
    which echo
    ```
    it will tell you the path where echo program is stored.

### Path
- Paths are way to name a location of a file on our computer
- On Linux and MacOS these paths contains forward slashes, in Windows it uses backward slashes
- Eg: (Linux/MacOS)
    ```sh
    /usr/local/bin/
    ```
    - The begining `/` means "root", that is the top of the filesystem.
    - Then local directory > bin directory
- In linux, every absolute path starts from root `/`
- In windows, it starts with the letter of a partition like `C:\` or `D:\`
- *Absolute path*s give full path of a file while *relative path* is path of the file with respect to the current directory we are in.

## Navigating file system
All the commands will run in current working directory unless specified otherwise.

### `pwd`
- Print Working Directory - this command prints current working diretory
### `cd`
- change working directory
- give path as an argument to specify which directory to change.
- if not specified, it will go to home diretcory
- Eg:
    ```sh
    cd /home/username
    ```
    will go to the `username` directory under `home` directory under root.
### `.` and `..`
- these are special directories
- `.` means the current directory
- `..` means parent directory, that is directory that contains current directory
    ```sh
    cd ..
    ```
    &uarr; will change to parent directory.

### `ls`
- this command will list the files in the current directory
- you can also give it a path(relative or absolute) as an argument, to list the files in that particular path.

### `~`
- tilde is used to denote home directory of the user

### `-`
- `cd -` will change directory to previous working directory.

### Flags and options
- these are used along with commands, and usually start with a dash
- most useful one is `--help` which will print information about the usage of the command. try `ls --help`
- anything that doesn't take a value is flag (eg: `-a`)
- and options take values (eg: `--color[=WHEN]`)
- `-l` flag used with `ls` will use long listing format which shows a lot more information about each file.

### File Permissions
- The first column of long listing `ls -l` is a string of 10 characters.
- The first character shows whether the item is a file or a directory. If its a directory, it'll show `d`, and `-` for files
- The next 9 characters are file permissions, grouped into three.
- First three characters for owner of the file.
- Next three characters for group
- Last three characters for everyone else.
- `r` means read
- `w` means write
- `x` means execute
- These mean different for files and directories.
- For files, if you have read permission, you can read its contents, if you have write permission you can add to the file, save it or replace it. If you have `x` that is execute permission, you are allowed to execute that file.
- For directories, read means you are allowed to list the contents of a directory, write means you are allowed to rename or create new files or delete files in that directory. Execute on a directory is search(that is you are allowed to `cd` into that directory).
- So if you want to do anything to a file, you need execute permission on the directory that contains the file and all its parent directories.

> [!IMPORTANT]  
> There are special bits also `s`, `t` and `l`

### `mv`, `cp`, `rm`
- `mv` helps you to move files from one path to another, you can also rename a file. It takes two paths(source and destination) as arguments.
    ```sh
    mv foo.md food.md
    ```
    &#8593; this will rename the file foo.md to food.md
    ```sh
    mv bar.md ../bar.md
    ```
    &#8593; this will move bar.md file to the parent directory of the current working directory
- `cp` works in a similar way, but instead moving the file, it makes a copy of the file.
- `rm` to delete a file or folder (but it is not recursive by default so non-empty folders won't be deleted; you have to use `-r` flag for recursive deletion)

### `mkdir` and `rmdir`
- `mkdir` command to create a new directory, it takes name of the directory as argument
- `rmdir` to delete a directory (it only deletes the directory if it is empty, for recurcive delete use `-r` flag)

### `man` help
- `man` command provides you with manual pages for any command.
    ```sh
    man ls
    ```
    &#8593; will show manual page of `ls` command
- to exit the man page you can click `q`

> [!TIP] 
> Shortcut "Ctrl + L" will clear the terminal, to make the prompt come to the top of the screen.  

### Input and output streams
- Terminal programs have somethings called streams (streams of data), primarily input and output streams
- Input stream is how the program gets the input
- and output stream is to which the program writes the output.
- By default, input stream is keyboard input through terminal, and output is to terminal.
- But you can change them!

### Redirection `>`, `<`, `>>`
- `>` used to redirect output stream to a file
    ```sh
    echo hello > hello.txt
    ```
    here output of echo will be redirected to hello.txt file and nothing will be printed on terminal
- `<` used to redirect input stream from a file
    ```sh
    cat < hello.txt
    ```
    cat will get content of hello.txt as input
- `>>` is append operator, it adds output to the end of the file instead of overwriting it.

### Pipe `|`
- we can combine commands using this, it redirects the output of a command on the left as input of the command on its right
- Eg:
    ```sh
    ls -l | tail -n1
    ```
    - individually `ls -l` will list files in current directory and `tail -n1` will show last line of its input.
    - But here pipe-ing results in `tail` printing last line of output from `ls`.

## Root User and `sudo`
- userID 0
- similar to administrator in windows
- root user is special because it is allowed to do whatever it wants to do on the system.
- Generally, you don't use your computer as root user.
- But sometimes, you have to be root user to do something. For these cases you use `sudo` that is for 'super user do'.

### sys
- There is a special filesystem in linux systems called "sysfs"
- if you `cd` into `/sys/class`, it exposes a number of kernal parameters that you can modify without gui tools, like screen brightness, led etc.
- here if you need value for any parameter, you need to be root
- You can use `sudo su` to get shell as root (which can be dangerous sometimes).
- when you do `sudo su`, terminal prompt changes from `$` to `#` denoting that you are now root.
- you can also be normal user and use `sudo` but need to be careful when redirecting. Eg:
    ```sh
    sudo echo 1060 > /sys/class/backlight/intel_backlight/brightness
    ```
    &#8593; it won't work because it is just redirecting, `sudo` is only for echo and when terminal try to write to the brightness file it does so as normal user which results in "permission denied" error  
    Instead you can do something like this &#8595;
    ```sh
    echo 500 | sudo tee /sys/class/backlight/intel_backlight/brightness
    ```
    here `tee` command takes it input and write it to a file and also to standard output.

## `xdg-open`
- This command lets you open files in their appropriate applications.

### Other useful commands
- `echo $SHELL` to know the shell you are using
- `man` for manual pages
- `touch` Create specific files or update their timestamps to current time if they already exist.
- `chmod` to change permissions of a file.
- If you want to know more about any command - try `man <command-name>` or `<command-name> --help`
