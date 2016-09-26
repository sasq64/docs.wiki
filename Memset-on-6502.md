memset(target, value, count)

If `target` can be anywhere ; 5 + 2 + 3 ~ at least 10 cycles per byte

Ie inner loop takes at least 10 cycles, outer loop still uses self modified code.

```
...
LOOP:
STA target,X
INX
Bxx LOOP
INC LOOP+x
LDA ..
Bxx LOOP
```

If `target` is constant -- ~ 4 cycles per byte

```
; Store 'RTS' opcode at fill + count*3
...
fill:
STA target
STA target+1
STA target+2
...
```
If `target` can be located on STACK -- 3 cycles per byte

```
PXA
PXA
PXA
PXA
...
```


