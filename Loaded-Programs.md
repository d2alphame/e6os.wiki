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
+ _0 to 1: How the program was launched_  
          0 - Launched by typing name at command line  
          1 - Launched automatically when the OS booted up  
          2 - Launched by another program  
          3 - Unused  
+ _2 to 7: Reserved for future use_