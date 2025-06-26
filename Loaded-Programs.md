# Loaded Programs

When a program is loaded, the following pieces of data are passed to the program  

*__Size (offset 0, size 1, unsigned byte)__*  
The size in bytes of this data structure.  

*__Minor Version (offset 1, size 1, unsigned byte)__*  
Minor version of this structure which is passed to the program.  

*__Major Version (offset 2, size 1, unsigned byte)__*  
Major version of this structure which is passed to the program.  

*__Flags (offset 2, size 1, unsigned byte)__*  
Flags. The following describe the bits of the flag
