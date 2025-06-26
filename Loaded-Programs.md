# Loaded Programs

When a program is loaded, the following pieces of data are passed to the program  

*__Size (offset 0, size 1, unsigned byte)__*  
The size in bytes of this data structure.  

*__Minor Version (offset 1, size 1, unsigned byte)__*  
Minor version of this structure which is passed to the program.  

*__Major Version (offset 2, size 1, unsigned byte)__*  
Major version of this structure which is passed to the program.  

*__Flags (offset 3, size 1, unsigned byte)__*  
Flags. The following describe the bits of the flag.  
+ _Bits 0 to 1: How the program was launched_  
          00 - Launched by typing name at command line  
          01 - Launched automatically when the OS booted up  
          10 - Launched by another program  
          11 - Launched by reading the command line from a file  
+ _Bit 2: Keyboard present: Set to 1 if there's a keyboard present at the terminal_
+ _Bit 3: Screen present: Set to 1 if there's a monitor present at the terminal_
+ _Bits 4 to 7: Reserved for future use_. 

*__Command Line (offset 4, size 2, pointer to tiny string)__*  
Command line with which the program was called. This is what the user typed at
the keyboard to invoke the program.  

*__Input File (offset 6, size 2, pointer to tiny string)__*  
Pointer to a full path of input file. Read from this file as if reading from a
terminal with a keyboard.  

*__Output File (offset 8, size 2, pointer to tiny string)__*.  
Pointer to full path of output file. Write to this file as if printing to the screen of a terminal.

All of the above as well as the strings pointed to are contained within the first 2MiB of the program's
virtual memory. 