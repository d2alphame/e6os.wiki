# Examples of e6os programs
The following are examples of programs written for e6os. Note that all examples are in NASM assembly language. The examples can be assembled with `nasm -f bin -o <FILENAME>`. Replace `<FILENAME>` with the name of the file.
```nasm
; Make NASM assemble into 64 bits code. All e6 programs are 64 bits
BITS 64

; e6 Programs are loaded at Memory address 0x400000
ORG 0x400000

; The e6 tag. This tag must be anywhere within the first 64kb (65536 bytes) of the resulting binary and must be 8-byte aligned.
E6_Signature: db 'FOR E60S'         ; The e6 signature
E6_EntryPoint: dd                   ; The entry point. A jump is made here to start executing the program  
E6_Mappings: dd 0x00                ; Set to any value, since mappings will not be used here
E6_Reserved: dd 0x00                ; Reserved for future use just set to 0
E6_Flags: dd 0x00                   ; Clear bit 0 since mappings will not be used
```
