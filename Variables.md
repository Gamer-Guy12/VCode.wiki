VCode has a way to create variables that can be very useful for storing things

There are two types of Variables

Strings and Floats

Variables can be used in many places that allow you to dynamically do things.
Strings

To create a string use the $ symbol
The syntax is as follows:

```console
$ *string_name* *Data*
```

The data can have spaces in it and it will all be included

You can change the data of a variable as follows:

```console
$ *existing_string* *new_data*
```

You can print the value of a string using the following syntax:

```console
print $ *variable_name*
```

You can also read from the console and write it into a string with the following syntax




```console
read $ *variable_name*
```

Remember to print and read stuff make sure that the variable already exists

Floats

You can make a float with the following syntax

```console
# *variable_name* *Data*
```

You can rewrite the data of a float with the following syntax

```console
# *existing_variable* *new_data*
```

You can also write the data of a float to the console with the following syntax

```console
print # *float_name*
```

Also like strings you can read the console and write it to a variable like this

```console
read # *float_name*
```

You can also multiply floats
To do so use the mult command and then the float that you want to multiply to and the float you want to multiply

The syntax is

```console
mult *variable 1* *variable 2*
```

The result will be that variable 1 will be equal to variable 1 times variable 2

And like strings to read and write to floats make sure that variable exists first

To push a variable's value to another one use the push command and without a space make sure to put a # for floats or a $ for strings
Then type the variable you want to push to and the variable you want to pull from

The syntax for floats is as follows

```console
push# *float you want to push to* *float you want to pull from*
```

For strings it is this

```console
push$ *string you want to push to* *string you want to pull from*
```

To add two variables use the add command and then without a space type the symbol of that variable
This will add the to variables and then set the value of the first one to the value of the ones you added

For floats the syntax is 

```console
add# *float you want to add to* *float you want to add*
```

For strings the syntax is

```console
add$ *string you want to add to* *string you want to add*
```

All variables are defined in the global scope and there is no way to change that