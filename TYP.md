# TYP - Set ProDOS file type

```
      TYP  expression
      TYP  name                  ; merlin 16+
```

This sets the file type to be used by the [[DSK]] or [[SAV]] opcodes. The default is the `BIN` type. Valid file types for Merlin 8 are `$00`,`$06`,`$F0`-`$F7` and `$FF` (no type, BIN, CMD, user defined, SYS). In Merlin 16, there are no restrictions on the filetypes available.

In Merlin 16+, a standard abbreviation (`S16`, `BIN`, `SYS`, etc) may be used as well.


### Compatibility:
* Not supported for DOS or Commodore.
