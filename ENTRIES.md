# Writing entries

The words a library is written with. The kernel reads only `use` and the four words that
declare an entry: `language`, `modifier`, `statement` and `flag`. Every other word of a line,
like `def`, `machine`, `naming` or `cshared`, is declared in a library: one folder for each kind
of entry (`languages/`, `modifiers/`, `statements/`, `flags/`), one file for each, and what it does is the C of its hooks. A library, or a program, can declare its own, or leave one out.

A file must `use` the folder that declares a word (`languages`, `modifiers`, `statements` or `flags`, or `deflang-lib/languages` and so on from outside this package), or declare its own entries, before it writes that word.

An entry has these lines under it:

  words PATTERN        how a statement or flag is written: `words for A0 in A1`. A0, A1, ...
                       take the words in their places, up to the next word of the pattern.
                       Without it, the name is the pattern.
  on define in c       a language, modifier or flag: runs when a word is made, before its
                       phrase is read. A language first, then the modifiers in front of it
                       from the left, then a flag: `language[flag, flag] phrase`.
  on body in c         a language: runs when the lines below a word are known.
  on line in c         a statement: runs when its line is read.

The C is the body of `void hook(Hook *self)`, written against src/deflang.h:
  self->word      the word being made (level, takes, naming, blocks, leftward, does, reads,
                  versions), self->before the word made before it
  self->phrase    the phrase as written; a hook may change it
  self->line      the header, or the statement's line, with the lines below it
  self->args[]    what `words` took
  self->replace   lines to read in the place of the header or statement
  self->program   what the program keeps: words, shared C, its own lines
