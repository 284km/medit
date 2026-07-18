# medit

A tiny modeless text editor written in [Mere](https://merelang.org/), in
pure Mere. It loads a file into a line buffer, lets you move with the
arrow keys, insert and delete text, split and join lines, undo, and save
— a few hundred lines with no dependencies beyond the runtime.

```sh
mere -c medit.mere > me.c && clang -O2 me.c -o medit
./medit notes.txt      # arrows move, Ctrl-S save, Ctrl-Q quit, Ctrl-U undo
./medit --selftest     # run the pure buffer-core tests, no terminal needed
```

## What it does

- Loads a file (or starts empty), draws the buffer with a status line,
  and places the terminal cursor at the logical position.
- Editing: printable characters insert at the cursor; Enter splits the
  current line; Backspace deletes the character before the cursor, or
  joins with the previous line at column 0.
- Movement: the four arrow keys, clamped to the buffer.
- Undo (Ctrl-U): a stack of prior buffers; each edit pushes one.
- Save (Ctrl-S) writes the buffer back out; Ctrl-Q quits.

## Structure

The **buffer core** — the list helpers, the edit operations, and the
`apply_key` dispatch — is pure: `Ed -> key -> Ed`, no I/O. It is
exercised headlessly by `--selftest`, which drives a scripted sequence
of normalized keys through `apply_key` and checks the resulting text
(insert, line split, line join, mid-line delete, undo).

The **tty shell** wraps that core: raw-mode input via `read_key`,
arrow-key escape-sequence decoding, full-screen redraw with ANSI
escapes, and load/save through `read_file` / `write_file`.

## Why it exists

medit is a dogfood program — a small real tool written to find where the
language is thin. Unlike the earlier dogfoods, it forces **no** new
runtime capability: raw-mode terminal input, file read, and file write
all already existed. So it is an *ergonomics* probe instead — a measure
of what a stateful, interactive program costs to write in a
pure-functional ML, where the whole editor state is threaded through
every keystroke and there is no built-in mutable, growable,
random-access sequence for the line buffer. `PAIN.md` records what that
felt like — including the one place the functional representation quietly
won.

Native only (the terminal FFI is a C-backend capability).
