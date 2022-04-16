# Examples of e6os programs
The following are examples of programs written for e6os. Note that all examples are in NASM assembly language. The examples can be assembled with `nasm -f bin -o <FILENAME>`. Replace `<FILENAME>` with the name of the file.

## Example 1: The simplest executable
This first example is the simplest. It's a very minimal example of an e6 executable.
```nasm
; Make NASM assemble into 64 bits code. All e6 programs are 64 bits
BITS 64

; e6 Programs are loaded at Memory address 0x400000
ORG 0x400000

; The e6 tag. This tag must be anywhere within the first 64kb (65536 bytes) of the resulting binary and must be 8-byte aligned.
E6_Signature db 'FOR E6OS'         ; The e6 signature
E6_EntryPoint dd entry_point - $$  ; The entry point. Code starts executing from here 
E6_Mappings dd 0x00                ; Set to any value, since mappings will not be used here
E6_Reserved dd 0x00                ; Reserved for future use just set to 0
E6_Flags dd 0x00                   ; Clear bit 0 since mappings will not be used
E6_XorChecksum dq 0x00             ; Set this to 0 so the OS doesn't check, otherwise calculate the checksum and put it in this field

; Note that all 32-bytes of the e6 tag above must be within the first 64kb of the executable binary file

entry_point:
jmp $

some_data_len dd end_some_data - some_data
some_data db 'Some Data.'
end_some_data
```

## Example 2: With Mappings
This is same as example 1 but with Mappings containing 2 sections - a CODE and a RWDT. See Executables for the types of sections.
```nasm
; Make NASM assemble into 64 bits code. All e6 programs are 64 bits
BITS 64

; e6 Programs are loaded at Memory address 0x400000
ORG 0x400000

; The e6 tag. This tag must be anywhere within the first 64kb (65536 bytes) of the resulting binary and must be 8-byte aligned.
E6_Signature     db 'FOR E6OS'         ; The e6 signature
E6_EntryPoint    dd entry_point - $$   ; The entry point. Code starts executing from here 
E6_Mappings      dd E6_Sections - $$   ; The location of the Mappings. Can be anywhere within the executable
E6_Reserved      dd 0x00               ; Reserved for future use just set to 0
E6_Flags         dd 0x01               ; Set the first bit (bit 0) because there's mappings
E6_XorChecksum   dq 0x00               ; Set this to 0 so the OS doesn't check, otherwise calculate the checksum and put it in this field
E6_Sections:
    db 'CODE'                          ; Map to an executable and read-only page
    dd 0x200000                        ; This is 2MB from the beginning of this executable binary file

    db 'RWDT'                          ; Map to non-executable read-write data page
    dd 0x400000                        ; 4MB from the beginning of this executable

entry_point:
jmp START


align 0x200000
START:
jmp $

align 0x200000
DATA:
some_data_len dd end_some_data - some_data
some_data db 'Some Data.'
end_some_data
```