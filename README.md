# deflang-lib

The words of [deflang](../deflang-c): one file for each subject, `core.def` to load the
everyday ones. `entries.def` declares the words a library is written with (`def`, `machine`, `beside`,
`cshared`, ...), each with the C of its hooks; the kernel knows only `use` and the four words that declare them, and five
forms it works out itself (`forms.def` gives them their phrases). Everything else is here.

**A word is written in def-lang unless it cannot be.** C is for what def-lang is built
on (arithmetic, text and list access, the clock, chance) and for the few words whose
speed matters. A word has one body.

Text is where C stays. def-lang has no way to add to a text without copying it, so a
word that builds a text from many pieces (`joined with`, `split by`, `with … replaced by`)
is C: in def-lang it took 13 seconds for 20,000 items, in C 0.04. Words that look at a
text letter by letter or piece by piece (`trimmed`, `starts with`, `ends with`, the case
words) are def-lang, and so are `as html`, `as json`, `remove`, `smallest of`, `average of`,
`first of` and `last of`.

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
