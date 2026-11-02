# SAV - Save object code

```
       SAV filename
```

"SAV filename" will save the current object code under the specified name.  This acts the same as the Main Menu object saving command, but it can be done several times during assembly.

This pseudo-op provides a means of saving portions of a program having more than one [[ORG]].  It also enables the assembly of extremely large files.  After a save, the object address is reset to the last specification of [[OBJ]] or to $8000 by default.

Files saved with the SAV command will be save to BLOAD at the correct address.

**Note:** Prior to Merlin 16+, SAV is incompatible with REL files.  As of Merlin 16+, SAV is compatible with REL files, but also acts as and END opcode in REL mode so it should only be used at the end of the file.


### Compatibility
* Compatibility with REL files was added in Merlin 16+
* Not supported in Merlin 32; use [[DSK]] instead.

### See Also
* [[DSK]]