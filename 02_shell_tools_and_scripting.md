# Shell Tools and Scripting

Bash is also scripting language

### Variables
used to store data like the following

```sh
foo=bar
```

you can access the data in the variable using `$`.

```sh
echo $foo
```
this prints `bar` to the output.

> [!WARNING]  
> You need to be careful with spaces when dealing with bash, since space used to seperate arguments.  
> `foo=bar` works, but not `foo = bar`

#### String

There are two ways string can be declared vairables. Using single quotes and using double quotes. Both are different.

```sh
echo "Value is $foo"
```
prints
> Value is bar  

but
```sh
echo 'Value is $foo'
```
prints
> Value is $foo  

### Functions

We can define functions in bash. It helps with sequential execution of commands.

```sh
mcd() {
    mkdir -p "$1"
    cd "$1"
}
```

You can write this in a file `mcd.sh` and then do `source mcd.sh` to execute the script and load the function to the shell and use it.

> [!INFO]  
> In the above example, `$1` refers to first argument given to the script. In similar way there are some standard variables. `$2` to `$9` are 2nd to 9th arguments given to the command or the script.  
> `$0` name of the script  
> `$?` error code from the previous command  
> `$_` the last argument of the previous command  
> `!!` (bang-bang) inserts the previous command
