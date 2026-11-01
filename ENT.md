# ENT - define a label as an ENTry label in a REL code module

```
label ENT
      ENT label [, label]*       ; Merlin 16 only
```

This defines the label in the label column as an ENTry label. This means that the label can be referred to by an [[EXT]]ernal label in another source file somewhere. This facility allows other REL modules to use the label as if it were part of their source file. If a label is meant to be made available to other REL modules it must be defined with the [[ENT]] opcode, otherwise other modules wouldn't know it existed and the Linker would not be able to reconcile it.

ENT labels will be flagged in the symbol table listing with an E.

### Compatibility
* Operand support was added in Merlin 16
