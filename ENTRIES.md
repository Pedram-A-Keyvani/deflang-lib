# Writing entries

The words a library is written with. The kernel reads only `use` and the four words that
declare an entry: `language`, `modifier`, `statement` and `flag`. Every other word of a line,
like `def`, `machine`, `naming` or `cshared`, is declared in a library: one folder for each kind
of entry (`languages/`, `modifiers/`, `statements/`, `flags/`), one file for each, and what it does is said by its hooks: def-lang that sets facts the kernel acts on, or C. A library, or a program, can declare its own, or leave one out.

A file must `use` the folder that declares a word (`languages`, `modifiers`, `statements` or `flags`, or `lib/languages` and so on from outside this package), or declare its own entries, before it writes that word.

An entry has these lines under it:

  words PATTERN        how a statement or flag is written: `words for NAMES in ITEMS`. NAMES, ITEMS, ...
                       take the words in their places, up to the next word of the pattern.
                       Without it, the name is the pattern.
  hook define          a language, modifier or flag: runs when a word is made, before its
                       phrase is read. A language first, then the modifiers in front of it
                       from the left, then a flag: `language[flag, flag] phrase`.
  hook body            a language: runs when the lines below a word are known.
  hook line            a statement: runs when its line is read.

The C is the body of `void hook(Hook *self)`, written against src/deflang.h:
  self->word      the word being made (level, takes, naming, blocks, leftward, does, reads,
                  versions), self->before the word made before it
  self->phrase    the phrase as written; a hook may change it
  self->line      the header, or the statement's line, with the lines below it
  self->args[]    what the names of `words` took, in order
  self->replace   lines to read in the place of the header or statement
  self->program   what the program keeps: words, shared C, its own lines

`hook define WORD` is written in def-lang instead, with WORD the table of the word being made and
the names in capitals of `words` what they took:

    language def
        hook define WORD
            WORD["does"] is "def"
            WORD["reads"] is "words"
            WORD["leftward"] is true

    flag level
        words level LEVEL
        hook define WORD
            WORD["level"] is LEVEL

Its facts: `level` (a number), `naming`, `blocks`, `leftward` (true or false), `does` (def, c,
set, choose, each, repeat, while or rule), `reads` (nothing, words or versions: a body of `given`
lines, which the kernel reads), `literal` (`add "NAMES" to WORD["literal"]` adds words) and `one for
each` (`"NAMES in [a b, c d]"`: the line once for each item, as `[for ...]` does).
`hook line LINE` is a statement's, with these facts of its line: `shared c` (true: the lines below
are C the library's words share) and `shares` (true: `NAME is VALUE` after it makes a name the
words share). What the names of `words` took is written in where they stand, in a text too. Lines that only set a fact to a number, a text, true or
false the kernel does itself, so the words this library is written with are declared so. Any
other def-lang runs while compiling, and its file needs `use kernel`: it may read `self`, like
`WORD["level"] is self["last word"]["level"]`.
