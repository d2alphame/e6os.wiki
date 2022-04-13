# Executable Binaries
E6os programs are 64-bits programs and are loaded at memory address 0x400000 (that's the 4MB mark).

## The e6 Tag
Within the first 65536 bytes of the binary image must be an e6 tag - a 64-byte data structure which marks the binary image for e6. The entire 64 bytes of the tag must be within the first 65536 bytes of the e6 binary and *must* be 8-byte aligned.

### The e6 Tag
The following is the structure of the e6 tag.
```
8 bytes Signature. The e6os signature string 'FOR E6OS'.
4 bytes Entry Point. Relative offset from the beginning of the binary image to start executing code from
4 bytes Mappings. Relative offset from the beginning of the binary image where the mappings are located
4 bytes Reserved. Reserved for future use.
4 bytes Flags. Flags reserved for future use.
8 bytes Xor checksum
```