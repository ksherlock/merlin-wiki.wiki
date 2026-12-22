# REL - generate a RELocatable code file

```
       REL
```

This opcode instructs the assembler to generate a relocatable code file for subsequent use with the relocating Linker.
This must occur prior to definition of any labels. You will get a BAD REL error if not.

*Prior to Merlin 16+, REL files are not compatible with the [[SAV]] pseudo-op. To get an object file to the disk you must use the [[DSK]] opcode for direct assembly to disk. In Merlin 16+, REL files are compatible with both [[DSK]] and [[SAV]].*

There are additional illegal opcodes and procedures that are normally allowed with standard files, but not with REL files. For example, an [[ORG]] at the start of the code is not allowed. The [[ORG]] address is specified at link time. A further restriction on REL files is that multiplication, division or logical operations can be applied to absolute expressions, but not to relative ones.

Examples of absolute expressions are:

- An [[EQU]]ate to an explicit address
- The difference between two relative labels
- Labels defined in [[DUM]]MY code sections

Examples of relative expressions that are not allowed are:

- Ordinary labels
- Expressions that utilize the current Program Counter (PC), like: `LABEL = *`

The initial reference address of a REL file is `$8000`. Note that this is only a fictional address, since it will later be changed by the Linker. It is for this reason that no ORG opcode is allowed.

There are some restrictions with the Merlin 8 Linker involving use of EXTernal labels in operand expressions. No operand can contain more than one external. For operands of the following form:
```
    #>expression
```
or
```
    >expression
```
where the expression contains an external, the value of the expression must be within 7 bytes of the external label's value.

These restrictions do not apply to the Merlin 16 Linkers.

Object files generated with the `REL` opcode are given the file type `LNK` under ProDOS. This is the type that will show if the disk is cataloged by Merlin 8/16. This type is file type `$F8`.

### Compatibility
* Not supported by Merlin 32

### See Also
* [[REL File Format]]