# ENC - ENCrypt data.

```
      ENC  expr
```

This opcode accepts a byte value to be EORed with every output byte.  `ENC` 0 is the default, which disables encryption.

It should not be use to encrypt relocatable code as the linker and/or loader will fail.

### Compatibility
* Only supported by QAsm and Merlin 16+ Z08