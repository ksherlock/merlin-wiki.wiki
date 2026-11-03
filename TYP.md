# TYP - Set ProDOS file type

```
      TYP  expression            ; merlin pro
      TYP  typename              ; merlin 16+
```

This sets the file type to be used by the [[DSK]] or [[SAV]] opcodes. The default is the `BIN` type. Valid file types for Merlin 8 are `$00`,`$06`,`$F0`-`$F7` and `$FF` (no type, BIN, CMD, user defined, SYS). In Merlin 16, there are no restrictions on the filetypes available.

## Merlin 16+

A standard type name abbreviation (`S16`, `BIN`, `SYS`, etc) may be used instead of a numeric expression.

The assembler now supports TYP in REL files. Even though the saved file will have type `LNK`, the filetype specified in the `TYP` directive will be passed to the linker and will be the default file type of the final object file. This is mostly intended for use by the Apple-6 command to assemble and link without the use of a linker command file, and avoids the necessity of changing the file type of the final object file. For example, if the source has a `TYP CDA` line in it and is assembled with the Apple-6 command then the final file will be of `CDA` type.

