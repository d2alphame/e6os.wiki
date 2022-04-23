# Executable Binaries
E6os programs are 64-bits programs and are loaded at memory address 0x400000 (that's the 4MB mark). When the binary is loaded, the first 2MB is mapped to a page that is both executable and read-write. That means code in this page is executable, and data can be read and written to it. Also, the stack points to the top of this memory page. Analogous to the 'tiny' memory model in segmented x86.

## The e6 Tag
Within the first 65536 bytes of the binary image must be an e6 tag - a 32-byte data structure which marks the binary image for e6. The entire 32 bytes of the tag must be within the first 65536 bytes of the e6 binary and *must* be 8-byte aligned.

The following is the structure of the e6 tag Note that all addresses are relative to the beginning of the executable binary.
```
8 bytes Signature. The e6os signature string 'FOR E6OS'.
4 bytes Entry Point. Relative offset from the beginning of the binary image to start executing code from
4 bytes Mappings. Relative offset from the beginning of the binary image where the mappings are located
4 bytes Reserved. Reserved for future use.
4 bytes Flags.
8 bytes Xor checksum. Xor checksum of this e6 tag.
```
The Xor checksum is not used if the value in the field is zero. To get e6 to checksum, the value of the Xor Checksum field must be non-zero

### Flags
The following are the bits in the Flags field and their uses
```
bit 0 Mappings. Set if Mappings is needed. Clear if there are no mappings or sections
bit 1 Small Pages. Set to use 4kb pages. E6 uses 2MB pages by default. When this is set, sections may be aligned to 4kb
```
All the other bits are reserved for future use.

### The Mappings
The mappings tells e6 how to map the sections of the code. Each section must be page-aligned (2MB by default and 4KB if the Small Pages flag is set). Each entry in the Mappings has the following fields
```
4 bytes Section name. Determines how to map the section
4 bytes Section offset. Relative offset into the executable where the section is. Must be 2MB aligned
```
The valid section names are
```
CODE - This maps to an executable read-only memory page
RODT - Read-only Data. Maps to a page for read only data
RWDT - Read-write Data. Maps to a page from/to which data can be read/written
STCK - Stack. Maps to a push-down data page
```