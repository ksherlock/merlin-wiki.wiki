# EXP - macro EXPansion control

```
      EXP  ON
      EXP  OFF
      EXP  ONLY
```

`EXP ON` will print an entire macro during the assembly. The `OFF` condition will print only the [[PMC]] pseudo-op. `EXP` defaults to `ON`. This has no effect on the object code generated. `EXP ONLY` will cause expansion of the macro to the listing omitting the call line and end of macro line. However, if the macro call line is labeled, it is printed. This mode will print out just as if the macro lines were written out in the source.

### Compatibility:
* Not supported in Merlin 32