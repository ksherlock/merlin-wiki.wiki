# EXT - Save to disk

```
       DSK  filename
```

"DSK filename" will cause Merlin to create the specified file and place all assembled code in that file.  It is used at the *start* of a source file before any code is generated Merlin then writes all the following code directly to disk.  If DSK is already in effect, the old file will be closed and the new one opened.  This is useful primarily for extremely large files.

The DSK opcode has three basic purposes:

1. It allows you to assemble programs that result in object code larger than Merlin can normally keep in memory.
2. It allows you to automatically put your object code on disk without having to remember to use the the Main Menu Object save command.
3. It is used in conjunction with the [[TYP]] command to create object files with a filetype other than BIN.

The first purpose is the most often used reason for utilizing the DSK opcode.

## See Also
* [[SAV]]