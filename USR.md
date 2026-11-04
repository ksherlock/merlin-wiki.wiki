# USR - USeR definable opcode

```
      USR  ????
```

The default `USR` operand is used (as of merlin 16+) for the opcode hashing algorithm to convert a 4-byte opcode into a 16-bit integer as such:

The operand is upper-cased and padded with space (0x20) to a length of 4 characters.
```
aaaaa_bbbbb_ccccc_d

bit 11-15: operand[0] & 0x1f
bit 6-10:  operand[1] & 0x1f
bit 1-5:   operand[2] & 0x1f
bit 0:     1 if this is LSTDO or operand[3] is L (ADCL, etc); 0 otherwise
```





### Compatibility:
* Not supported in Merlin 32
* QAsm support for user-definable functions is not implemented
