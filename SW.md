# SW - Enable Sweet 16 opcodes.

```
       SW
```

This enables [Sweet 16](https://en.wikipedia.org/wiki/SWEET16) opcodes.  If SW, and similarly for [[XC]], is not selected, then those opcode names can be used for macros.  This, if you are not using Sweet 16, you can use macros named ADD, SUB, etc.

### Compatibility:

* Removed from Merlin 16



## Sweet 16 Opcodes

The assembler accepts all Sweet 16 opcodes with the standard mnemonics.  The usual Sweet 16 Registers R0 to R15 do not have to be equated and the "R" is optional.  For the SET opcode, either a space or a comma may be used between the register and the data part of the operands; that is, `SET R3,LABEL` is equivalent to `SET R3 LABEL`.  It should be noted that the NUL opcode is assembled as a one-byte opcode (the same as `HEX OD`) and not a two-byte skip as this would be interpreted by ROM Sweet 16.  This is intentional, and is done for internal reasons.

## Instructions

```
       SET  Rn,expr               ; load constant
       LD   Rn                    ; load
       ST   Rn                    ; store
       LD   @Rn                   ; load indirect
       ST   @Rn                   ; store indirect
       LDD  @Rn                   ; load double indirect
       STD  @Rn                   ; store double indirect
       POP  @Rn                   ; pop indirect
       ADD  Rn                    ; add
       SUB  Rn                    ; subtract
       POPD @Rn                   ; pop double indirect
       CPR  Rn                    ; compare
       INR  Rn                    ; increment
       DCR  Rn                    ; decrement
       RTN                        ; return to 6502
       BR   ea                    ; branch always
       BNC  ea                    ; branch if no carry
       BC   ea                    ; branch if carry
       BP   ea                    ; branch if plus
       BM   ea                    ; branch if minus
       BZ   ea                    ; branch if zero
       BNZ  ea                    ; branch if not zero
       BM1  ea                    ; branch if minus 1
       BNM1 ea                    ; branch if not minus 1
       BK                         ; break
       RS                         ; return from subroutine
       BS   ea                    ; branch to subroutine