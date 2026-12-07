# deflang-lib

The words of [deflang](../deflang-c): one file for each subject, and a program
`use`s the ones it needs. `languages.def`, `modifiers.def`, `statements.def` and `flags.def` declare the words a library is written with (`def`, `machine`, `beside`,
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
| `languages`, `modifiers`, `statements`, `flags` | what a library is written with (see [ENTRIES.md](ENTRIES.md)) |
| `forms` | set, choose, each, repeat, while |
| `console` | say, give, wait |
| `errors` | stopping with an error |
| `joined` | joining |
| `logic`, `comparison`, `phrases` | questions: either, both, not, `<`, `=`, contains, is between, is empty |
| `tables` | put, at, has |
| `numbers`, `math` | numbers, arithmetic, rounding, counting through |
| `text`, `lists` | words of, length of, split by, case; add, remove, sum, largest, average |
| `random`, `time` | chance and the clock |
| `kinds`, `formats`, `number-words` | what kind a value is; html and json; numbers in words |
| `compiler` | what `self` is exchanged through |

A word loaded earlier is looser, so the files form one chain, from loosest to tightest:
`forms`, `console`, `errors`, `joined`, `logic`, `comparison`, `phrases`, `tables`, `math`,
`text`, `lists`, `random`, `time`, `kinds`, `formats`, `number-words`, `compiler`. Using a file
loads the ones before it, so `use console` is small and `use number-words` brings nearly
everything. Tests are in `deflang-c/tests`.

`old/` is the previous library: its words are written in Python, and only the old
interpreter reads them. What is not yet in the new files (files, web, server, templates,
`every … seconds`) is still there to be ported.
