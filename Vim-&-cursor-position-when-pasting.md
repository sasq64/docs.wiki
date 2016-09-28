To everyone that is used to "normal" text editors, Vim behaves strangely when pasting.
The plain _`p`_ command actually pastes your text one char to the right of the cursor position. To paste exactly where you are, you need to use _`P`_.

Both commands however, leave the cursor _on_ the last pasted character instead of after it.

Further more, in line mode, _`p`_ leaves the cursor _before_ all pasted text.

This behavior seems to stem from the fact that Vim normally will not let you position the cursor past the end of a line (unless that line is empty). That means pasting at the end of the line is not allowed to place the cursor after the pasted text anyway.

This also means you need two different paste commands to be able to both paste at the very beginning and the very end of a line.

It does however let you easily _swap_ letters or lines with the _`xp`_ and _`ddp`_ key combinations.

So if you prefer Vim to behave like your old editor, you need to both configure it to allow positioning just to the right of the last character, _and_ use a paste command that both inserts text _at_ the current cursor position and leaves the cursor _after_ the pasted text. The latter is accomplished with _`gP`_. The former is a setting called `virtualedit`;

```
set virtualedit=onemore
nnoremap p=gP
```