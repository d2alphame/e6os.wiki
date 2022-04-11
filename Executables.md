# Executable Binaries
The structure of e6 programs is quite simple. All e6 programs are loaded at memory address 0x400000 (that's the 4MB mark)


## The Header
Within the first 65536 bytes of the binary image must be an e6 tag - a 64-byte data structure which marks the binary image for e6. The entire 64 bytes of the tag must be within the first 65536 bytes of the e6 binary and *must* be 8-byte aligned.

### The e6 Tag
The following is the structure of the e6 tag.
```
8 bytes e6 signature 'FOR E6OS'.
8 bytes Reserved for future use.
4 bytes Relative offset of the entry point. This is where execution of the code begins.
4 bytes Flags. Flags reserved for future use.
8 bytes Xor checksum
```