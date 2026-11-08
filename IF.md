# IF - IF so then do.

```
      IF   char,]var
      IF   mx-expr               ; merlin 16+
      IF   xc-expr               ; qasm
```

This checks to see if char is the leading character of the replacement string for ]var. `IF` cannot be used for testing whether a label is equal to a value, etc. Use the [[DO]] pseudo-op for value tests.

NOTE: Position is important since the assembler checks the first and third characters of the operand for a match. If a match is found then the following code will be assembled. As with [[DO]], this must be terminated with a [[FIN]], with optional [[ELS]]Es between. The comma is not examined, so any character, such as the equal sign, may be used there. For example:

```
      IF   "=]1
```

could be used to test if the first character of the variable ]1 is a double quote (") or not, perhaps needed in a macro which could be given either an ASCII or a hex parameter.

In Merlin 16, `IF` can be used to check the status of the assembler M & X bits. MX is interpreted as though it has a value in the range 0-3, depending on the current MX flag. The MX can then be included in an expression to control a conditional assembly. This is intended for use in macros to determine register length. For example:
```
      IF MX/2                    ; DO if M is short
      IF MX/2-1                  ; DO if M is long
      IF MX&l                    ; DO if X is short
      IF MX&l-l                  ; DO if X is long
      IF MX/3                    ; DO if both M and X are short
      IF MX!3/3                  ; DO if both M and X are long
      IF MX-2/-1                 ; DO if M is long and X is short
      IF MX-3/-1                 ; DO if M is short and X is long
      IF MX+1&3                  ; DO if either M or X or both are long
      IF MX                      ; DO if either M or X or both are short
```

*n.b. Merlin 16+ added <, >, =, and # (not equal) operators which can be used to more clearly express intent.*

In QAsm, `IF` can also be used to check the status of the XC bits (0 = 6502, 1 = 65c02, 2 = 65816).   

### Historical Note

TED and the original MERLIN supported DO/FIN/ELS[E] for conditional evaluation.  `IF` was added as a way to check the leading character of a variable in Merlin PRO.  It was then repurposed to also check the MX bits in Merlin 16.  Why `DO` wasn't used is a mystery to me.

### Compatibility
* `IF` support was added in Merlin Pro.
* Use `,` or `=` as a separator for maximum compatibility and understandability.
* xc-expr is only supported in QAsm
* MX (or XC) must be the first term in the expression to activate mx-expr or xc-expr evaluation
