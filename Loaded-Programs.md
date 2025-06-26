# Loaded Programs

When a program is loaded, the following pieces of data are passed to the program:
```
Name     Offset  Size  Type         Description
cmd      0       2     Tiny String  Pointer to exact command line by which the program was loaded
infile   2       2     Tiny String  Pointer to full path of input file. Read from this file as if reading from a keyboard at a terminal
outfile  4       2     Tiny String  Pointer to full path of output file. Write to this file as if printing to a monitor at a terminal 
```