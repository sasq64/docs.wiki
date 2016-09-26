Take something simple as implementing memset:

`memset(target, value, count)`

If `target` can be anywhere we need 5 + 2 + 3 ~ at least 10 cycles per byte
Ie inner loop takes at least 10 cycles, and still needs self modified code.

```
; Length in X & Y
; Store target adress at LOOP+1
...
LOOP:
STA target,X
DEX
BNE LOOP
INC LOOP+2
DEY
BNE LOOP
```

If `target` is constant -- 4 cycles per byte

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
PHA
PHA
PHA
PHA
...
```


