
Maximum label length is 13 characters (26 for Merlin 16). A label begins with a character >= `:` (`$3a`) and subsequent characters must be >= `0` (`$30`)  

Local labels begin with a `:` and are "attached" to the most recent global label.

Variables begin with a `]` and may be redefined.  Only backward references are allowed.


Merlin 16:

* indirect long (eg, `lda [$00],y`) address mode was added; a leading `[` or trailing `]` is therefore no longer allowed.

Merlin 16+

* `<` `>` `=` `#` were added as operators; `<` `=` `>` are no longer allowed in identifiers.
* `{` `}` was added for algebraic expressions; a leading `{` or trailing `}` is therefore no longer allowed.