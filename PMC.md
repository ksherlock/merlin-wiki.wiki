# PMC - Put Macro Call

```
      PMC  macro
      PMC  macro,expr[;expr]*

      >>>  macro
      >>>  macro,expr[;expr]*

      macro
      macro expr[;expr]*
```

This instructs the assembler to assemble a copy of the named macro at the present location. It may be labeled.
Parameters, if any, may be separated from the macro name by any of these characters: `(` `,` `.` `-` `/` ` ` (space).

`PMC` is only necessary for macro names that conflict with an opcode/pseudo opcode or start with DEND or POPD (if sweet 16 is supported).