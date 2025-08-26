# TR - Truncation control

```
       TR
       TR   ON
       TR   OFF
       TR   ADR                   ; Merlin 16 only
```

TR ON or just TR limits object code printout to three bytes per source line, even if the line generates more than three.  TR OFF resets all object bytes.

TR ADR can be used in Merlin 16 to suppress the bank byte part of the address listing at the left of an assembly listing.

### Compatibility
* TR ADR was added in Merlin 16
* Not supported in Merlin 32