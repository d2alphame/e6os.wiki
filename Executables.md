# Executable Binaries
The structure of e6 programs is quite simple. All e6 programs are loaded at memory address 0x400000 (that's the 4MB mark)


## The Header
Within the first 65536 bytes of the binary image must be an e6 tag - a 32-byte data structure which marks the binary image for e6. The entire 32 bytes of the tag must be within the first 65536 bytes of the e6 binary and *must* be 8-byte aligned.

### The e6 Tag
The following is the structure of the e6 tag.
```
8 bytes e6 signature 'FOR E6OS'
8 bytes preferred absolute address. Must be 2MB (or 0x200000) page-aligned.  
```