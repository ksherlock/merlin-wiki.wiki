
```

label EQU expr
label =   expr
      ORG expr
      PUT path
      VAR expr [; expr]*
      SAV path
      DSK path
      END
      DUM expr
      DEND
      LST ON | OFF | null
      EXP ON | OFF | null
      PAU
      PAG
      AST expr
      SKP expr
      TR ON | OFF | null
      
* string-related.
* d-string allows almost any delimiter (exceptions are ]0-9a-f;,) or hexbytes
* merlin-32 only allows '" as delimiters

      DCI  d-string [, d-string]*
      ASC  d-string [, d-string]*
      REV  d-string [, d-string]*
      INV  d-string [, d-string]*
      FLS  d-string [, d-string]*
      ASI  d-string [, d-string]*        ; merlin 64/128 only
      TXT  d-string [, d-string]*        ; merlin 64/128 only
      STRL d-string [, d-string]*        ; merlin 16+

* data-related
      DA expr [, expr]
      DDB expr [, expr]
      DFB expr [, expr]
      HEX hexbytes [, hexbytes]*
      DS expr

      DO expr
      ELSE
      FIN
      IF char,]var
      IF char=]var
      IF mx-expr            ; merlin 16

label ENT
      ENT label [, label]*  ; merlin 16

label EXD                   ; merlin 16+
      EXD label [, label]*  ; merlin 16+

label EXT
      EXT label [, label]*  ; merlin 16

label KBD
label KBD d-string

      FLO string            ; merlin 16+

      LST FILE,filename     ; merlin 16+
```
