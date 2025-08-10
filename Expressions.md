Operators
* `+`
* `-`
* `/`
* `*`
* `!` (exclusive or)
* `.` (or)
* `&` (and)
* `<` (merlin 16+)
* `>` (merlin 16+)
* `=` (merlin 16+)
* `#` (not equal; merlin 16+)

Immediate data modifiers (8-bit)

* `<` (unary; low byte)
* `>` (unary; high byte)
* `/` (unary; high byte)
* `^` (unary; bank byte; merlin 16)

Immediate data modifiers (16-bit)

* `<` (unary; low word)
* `>` (unary; high word)
* `^` (unary; bank byte)


Merlin 16+ added algebraic support; this is enabled with `{` expr `}` -or- a setting in the parms file.

Precedence:


* `< = > #`
* `+ -`
* `* /`
* `& . !`
* `-` (unary)