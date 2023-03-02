You can write to a function by using the write command

First call the write command
next write the drive it is in as a capital letter and finally type the path but don't include the C:\ part

Here is an example

```console
write C Users\varun\OneDrive\Desktop\Language\BadCode.txt.txt
```

This will then put you into write mode where you can write whatever you want to the file such as.

```console
Hello
How are you doing
```

Finally type 
```console
`
```
To exit

Your data will be saved.

You can also open the path with a variable such as this

```console
$ path Users\varun\OneDrive\Desktop\Language\BadCode.txt.txt

write C $ path
```

Make sure that you put the drive that the file is in and also the $ sign so that the code will work