# Pain found writing medit

A dogfood log. medit is an *ergonomics* probe: it forces no new runtime
capability (raw-mode input, file read, and file write all already
existed). So the interesting output is not "what was missing from the
runtime" but "what did a stateful, interactive program cost to write."

## 1. No random-access, growable sequence for the line buffer

An editor's central data structure is a sequence of lines you index
into, splice, and grow at arbitrary positions. Mere's stdlib has neither
list indexing/splicing nor a vec with insert-at / remove-at (vec only
pushes at the end). So the first thing medit does is hand-roll the line
buffer's access layer over a plain `str list`:

```
llen, nth, set_nth, ins_nth, del_nth
```

Five small recursive helpers before any editing logic exists. None is
hard; the point is that every list-backed program that needs random
access re-derives them. A `list_set` / `list_insert` / `list_remove` (or
a growable vec) in the stdlib would delete this preamble.

## 2. The functional representation quietly wins at undo

The flip side, and the nicer half of the story. Because the buffer is a
persistent list, a snapshot for undo is a single cons:

```
let snapshot = fn (ed: Ed) -> ({ ed | hist = Cons (ed.lines, ed.hist) } : Ed);
```

The old and new buffers share all their unchanged structure, so the undo
stack costs one cons cell per edit, not a copy of the file. The
representation you'd fear (immutable lists) is exactly what makes the
feature you'd dread (undo) trivial. It is worth stating plainly because
the reflex — "an editor needs mutable buffers" — is wrong here.

## 3. Record-update ascription repeated at every edit site

Every state transition ends the same way:

```
({ ed | col = ed.col + 1, ... } : Ed)
```

The `: Ed` ascription on a record update is required, so the type name is
repeated at each of the ~dozen edit and movement sites. It is a small,
mechanical papercut — the update already names existing fields of a known
record — but it is the single most-repeated token in the program.

## 4. `read_key` returns one byte, so arrow keys are decoded by hand

`read_key` yields a single key at a time, and an arrow key arrives as the
three bytes `ESC [ A`. The shell therefore runs a small inline state
machine: on `ESC`, read two more keys and map `A/B/C/D` to
up/down/right/left. This is how raw terminals work, so it is fair — but
it means the editor, not the runtime, owns escape-sequence decoding.

## 5. `read_lines` is interpreter-only

The first draft loaded the file with `read_lines : str -> str list`. It
type-checks and runs under the interpreter, but the C backend does not
implement it — the compiled program failed to link on `read_lines`. The
fix was to load with `read_file` (whole file to a string, which the C
backend does have) and `str_split` on newlines. A backend capability gap
that the type checker doesn't see is worth a note: the surface language
promised something the native target couldn't deliver.

## Not pain

Cursor arithmetic itself is clean. Splitting a line at the cursor is a
one-liner because `substring` exists:

```
let left  = substring l 0 ed.col in
let right = substring l ed.col (str_len l) in
```

No `substring` would have turned every edit into a `char_at` loop; having
it kept the edit operations short and readable.
