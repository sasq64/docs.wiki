To everyone that is used to "normal" text editors, Vim behaves strangely when pasting.


...

To make vim behave like a normal editor:

```
set virtualmode=onemore
nnoremap p=gP
```