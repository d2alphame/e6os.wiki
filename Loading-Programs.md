# Loading Programs
The following is how programs are loaded and run.

1. The 2MB page at the address 0x400000 is set to executable and read-write.
2. The program is loaded from disk into memory address 0x400000.
3. The e6 signature string ('FOR E6OS') is then searched for within the first 64kb (65536 bytes).
4. On finding the signature string, e6 assumes it has now found the 32-byte e6 tag.
5. 
