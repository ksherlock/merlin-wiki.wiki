# ENT - define a label as an ENTry label in a REL code module

```
label ENT
      ENT label [, label]*       ; Merlin 16 only
```

This pseudo-op will define the label column as an ENTRY label. An entry label is a label that may be referred to as an [[EXT]]ernal label by another REL code module, which may refer to the ENT label just as if it were an ordinary label. It can be [[EQU]]ated, jumped to, branched to, etc. The true address of an entry label will be resolved by the Linker.

### Compatibility
* Operand support was added in Merlin 16
