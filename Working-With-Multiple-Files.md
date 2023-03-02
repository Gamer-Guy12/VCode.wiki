First you can make a file that you want to import by making a new file
Next type out the code you want to make
To make a function that the user can run do the following

```console
func *function_name*
*code*
*code*
*code*
`
```

Now when you import the code you will be able to run that function

You can also define a default function that the user can name on import

To do so make sure that you write some sort of code at the top before you define any function
If you want you can use the null command which just says that there are parts of the default function below
Here are some examples

Default function with a command at the top:

```console
print Hello World!!

func read_console
$ text null

read $ text
print $ text
`

print hello
```

Default function without a command at the top:

```console
null

func read_console
$ text null

read $ text
print $ text
`

print hello
```

You can also import a file so that you can use it

Here is the code to do so

```console
import *name of default function* *drive* *file path*
```

You can choose the name of the default function
Also make sure to remove the C:\ part from the file path

Here is an example:

```console
import hello C Users\bob\OneDrive\Desktop\Language\BadCode.txt.txt
```

You can import a function from anywhere in the code

To run the imported functions just use the run command
For the default function just use the run command followed by the name of the default function
If you don't know the names of all the functions just type 

```console
funcs
```