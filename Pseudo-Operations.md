
```

; merlin-64 is equivalent to merlin
; merlin-128 is equivalent to merlin-pro

; Directives
label EQU expr
label =   expr


label ENT                   ; merlin pro
      ENT label [, label]*  ; merlin 16

label EXD                   ; merlin 16+
      EXD label [, label]*  ; merlin 16+

label EXT                   ; merlin pro
      EXT label [, label]*  ; merlin 16

      ORG expr
      OBJ expr
      REL                   ; merlin pro
      PUT filename
      VAR expr [; expr]*
      SAV filename
      DSK filename
      TYP expr              ; merlin pro
      END
      DUM expr              ; merlin pro
      DEND



; Formatting
      LST ON | OFF | null
      LST RTN               ; merlin 8/16
      LST FILE,filename     ; merlin 16+
      LSTDO OFF | null      ; merlin pro
      EXP ON | OFF | null
      EXP ONLY              ; merlin pro
      PAU
      PAG
      AST expr
      SKP expr
      TR ON | OFF | null
      TR ADR                ; merlin 8/16
      DAT                   ; merlin pro
      DAT expr              ; merlin 16+
      CYC OFF | AVE | null  ; merlin pro
      CYC FLAGS             ; merlin 8/16
      TTL string            ; merlin 16

; Strings
* d-string allows almost any delimiter (exceptions are ]0-9a-f;,) or hexbytes
* as of merlin-pro, hexbyte data may be included after the d-string
* as of merlin 16+, hexbyte data may be interspersed.
* merlin-32 only allows '" as delimiters
* ASC # (merlin 16+) may also include ', ", or > modifiers.
      ASC  d-string
      ASC  #expr           ; merlin 16+
      DCI  d-string
      INV  d-string 
      FLS  d-string 
      REV  d-string 
      STR  d-string         ; merlin pro
      ASI  d-string         ; merlin 64/128 only
      TXT  d-string         ; merlin 64/128 only
      STRL d-string         ; merlin 16+

; Data and Allocating

      DA expr [, expr]
      DW expr [, expr]              ; merlin pro
      DDB expr [, expr]
      DFB expr [, expr]
      DB expr [, expr]              ; merlin pro
      HEX hexbytes [, hexbytes]*
      DS expr
      DS expr,expr                  ; merlin pro
      DS \                          ; merlin pro
      DS \,expr                     ; merlin pro
      FLO string                    ; merlin 16+
      ADR expr [, expr]             ; merlin 16
      ADRL expr [, expr]            ; merlin 16

; Miscellaneous
label KBD
label KBD d-string                  ; merlin pro
      LUP expr
      CHK
      ERR expr
      ERR \expr                     ; merlin pro
      SW                            ; merlin 8 only
      XC                            ; merlin pro
      MX expr                       ; merlin pro                    
      USR ...
      CAS IN | SE | null            ; merlin 16+

; Conditionals

      DO expr
      ELSE
      FIN
      IF char,]var
      IF char=]var
      IF mx-expr            ; merlin 16

; Macros

label MAC
      EOM
      <<<
      PMC macro [; expr]*
      >>> macro [; expr]*

      






```
