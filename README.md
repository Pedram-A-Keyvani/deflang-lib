# deflang-lib

The words of [deflang](../deflang-c): one file for each subject, `core.def` to load the
everyday ones. The kernel knows only five forms (`forms.def` gives them their phrases);
everything else is here.

**A word is written in def-lang unless it cannot be.** C is for what def-lang is built
on (arithmetic, text and list access, the clock, chance) and for the few words whose
speed matters. A word has one body.

| File | Gives |
|---|---|
| `core` | loads the everyday words, in order: earlier is looser |
| `forms` | set, choose, each, repeat, while |
| `console` | say, give, wait |
| `numbers`, `math` | numbers, arithmetic, rounding, counting through |
| `comparison`, `logic`, `phrases` | questions: `<`, `=`, contains, is between, either, both, not, is empty |
| `text`, `joined` | words of, length of, split by, upper and lower case, joining |
| `lists`, `tables` | add, remove, sum, largest, average, put, at, has |
| `random`, `time` | chance and the clock |

Each file starts with `use` for the files it needs. Tests are in `deflang-c/tests`.

`old/` is the previous library: its words are written in Python, and only the old
interpreter reads them. What is not yet in the new files (files, web, server, templates,
json and html, number words, `every … seconds`) is still there to be ported.
