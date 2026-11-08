# DO - DO if true.

```
      DO   expr
```

This together with [[ELSE]] and [[FIN]] are the conditional assembly pseudo ops. If the operand evaluates to zero, then the assembler will stop generating object code (until it sees another conditional). See the section on "Building Expressions" for more examples of testing for certain values. Except for macro names, it will not recognize any labels in such an area of code. If the operand evaluates to a non-zero number, then assembly will proceed as usual. This is very useful for macros.

It is also useful for sources designed to generate slightly different code for different situations. For example, if you are designing a program to go on a ROM chip, you would want one version for the ROM and another with small differences as a RAM version for debugging purposes. Conditionals can be used to create these different object codes without requiring two sources.
Similarly, in a program with text, you may wish to have one version for Apples with mousetext characters and one for those without. By using conditional assembly, modification of such programs becomes much simpler, since you do not have to make the modification in two separate versions of the source code.

Every `DO` should be terminated somewhere later by a [[FIN]] and each [[FIN]] should be preceded by a `DO`. An [[ELSE]] should occur only inside such a `DO`/[[FIN]] structure. `DO`/[[FIN]] structures may be nested up to eight deep, possibly with some [[ELSE]]'s between. If the `DO` condition is off, i.e. value 0, then assembly will not resume until its corresponding [[FIN]] is encountered, or an [[ELSE]] at this level occurs. Nested `DO`/[[FIN]] structures are valuable for putting conditionals in macros.
