# Proposal: an extendable language that compiles to fast code

Updated 2026-12-12. Steps 1 to 4 of the order of work are done; 5 and 6 are not implemented. The
measurements in the table below were made on scratch copies before step 1.

## The idea

There are only words, and some run while compiling.

> A word that touches `self`, or takes part of the line **as written**, runs while
> compiling. Every other word runs in the app.

So a modifier, a flag, a statement or a language is not a separate kind of thing. Each is a
word, and can be replaced or added to.

## `self`

An open table that holds the language while a program is compiled. Any key can be added,
including a whole new section. The app then uses plain values: nothing of `self` is left in
it, so a running app can't change the language.

```
def alongside (DEFINITION as written)
    DEFINITION["naming"] is self["last word"]["naming"]
```

An invented section, which the kernel knows nothing about:

```
self["units"] is a new table
self["units"]["km"] is 1000

def N (UNIT as written) in meters
    N * self["units"][UNIT]

say 5 km in meters          // the app contains 5 * 1000
```

## Arguments are in capitals

```
def PERCENT percent of WHOLE
    WHOLE * PERCENT / 100
```

## C words, and flags in brackets

`machine` is the one place for C: what def-lang has nothing below it to say. It replaces
`ccode`. Flags are written in brackets after the language.

```
machine[for SIGN in [>=, >, <=, <]] A SIGN B
    given int, int, gives bool
        return A SIGN B;
    given value, value, gives bool
        return dl_compare(A, B, where) SIGN 0;
```

One header makes four words. `for` writes each sign into the phrase and the body before the
word is made, so `SIGN` is never a value. `for` is a flag the library defines, and a
developer can define others.

## Kinds are asked in plain words

```
def A + B
    add whole A and B if both are whole numbers otherwise add any A and B
```

The compiler answers the question while compiling, so only the half that applies is in the
app. (`both are whole numbers` is shorthand here; the tested word spelled out both
questions.)

## Measured: `+` as a def-lang word

The running app, median of 7 runs, milliseconds.

| Benchmark | `+` in C (today) | def-lang, compiler unchanged | with compile-time kind answers | and lighter calls |
|---|---|---|---|---|
| loop | 48.5 | 235.7 | 47.9 | 49.0 |
| fib | 31.2 | 78.6 | 34.6 | 30.6 |
| list | 41.7 | 42.1 | 42.0 | not run |
| words | 100.8 | 104.7 | 102.8 | not run |
| count | 162.0 | 168.2 | 165.5 | not run |

So the compiler needs two things:

1. **Answer kind questions while compiling.** The test hardcoded this for two words; it has
   to work for any such question.
2. **Free calls to small library words**, without the recursion check and the record of the
   caller's line. Errors must still be reported at the program's line, by another way that
   costs nothing.

Only `+` was changed. `-`, `*` and the comparisons are not measured.

## Not proven yet

- **Running def-lang while compiling.** The largest piece of work. The units example depends
  on it.
- **A changeable reading order** (`self["reading"]`). The riskiest part, so it comes last.
- **Errors in compile-time words** must point at the program's line.

## Order of work

Stop after each step to judge it.

1. Compile-time kind answers and free library calls. **Done:** `answers` lines in `ccode`
   words; with `+` written in def-lang, all five benchmarks are within 2% of today.
2. Running def-lang while compiling, `self`, `beside` and the units example. **Done as a first
   version:** the units example and a modifier written in def-lang work. The library's own
   `beside` is still a C hook, because it is used before the `compiler` words are loaded.
   `self` now holds the words, the entries and a developer's own data, and changes to it
   change the language. The reading order (step 6) and the C of the hooks are not in it.
3. `machine` and flags in brackets; convert `comparison.def` and `math.def`. **Done:**
   `ccode` is now `machine` in every library file; `comparison.def` and `math.def` use capitals.
4. The rest of the library. **Done:** every word names its arguments in capitals.
5. `deflang words`, listing every phrase with its file and line, and the editor using it.
6. The reading order.

## Decided

- `self[...]`, not `self's`.
- Capitals mark arguments.
- `machine` for C words, with flags in brackets, as in the example above.

---

# Next: libraries that reach one step

Added 2026-12-08. Not implemented.

## How far a `use` reaches

> A file gets what the files it `use`s define or change themselves, not what they borrowed.
> Nothing goes the other way.

`main.def` uses `shapes.def`, which uses `math.def`:

| | `shapes.def` | `main.def` |
|---|---|---|
| What `math` brings (words, kernel changes) | yes | no |
| What `shapes` defines or changes itself | yes | yes |

- A library's lines are read with the library's own words, whatever its user loads.
- A word that runs while compiling also sees the kernel of the line that uses it, so a user
  can add a `mile` to a library of units.
- A missing word says what to write: `` `*` is in math: write `use math` ``.
- Two used files setting one kernel key differently is an error naming both.

## Grouping: from named levels to kinds

**Replaced** twice. First by numbered levels, `[level N]`, later named `[a line]` to `[a product]`;
then, in deflang-lib v0.5.0, by no levels at all: the compiler reads a line every way its words
could group it and keeps the one way where each word gets what it takes, in the shape its words
have (see the compiler's README, "How a line is grouped"). A word says only, where the kinds
cannot tell, what it goes inside: `COUNT hundred [inside thousand million billion]`. The generated
C stayed the same. The rest of this section is history.

Precedence comes from load order today, which forces each library file to `use` the one before
it. Instead, a word says what level it is on:

```
// levels.def: loosest first
level actions        // say, give
level choices        // if ... otherwise
level logic          // either, both, not
level comparisons    // <, =, contains
level sums
level products
level values         // a word that says nothing is here
```

```
machine[at sums] A + B
machine[at products] A * B

level powers tighter than products
def[at powers] BASE to the TIMES
```

- Words on one level group from the left; the one with more fixed words wins.
- Two words that could read a line equally well are an error, not "the later one loses".
- Level names are shared by every file. A line that depends on the order of two levels nobody
  has ordered is an error.
- `level` is a statement and `at` a flag, both written in the library.

The seven levels are a first guess; converting the library will show what it needs.

## `use kernel`

A file reaches the kernel only if it asks to, and says what it calls it:

```
use kernel as self
self["units"]["km"] is 1000
```

```
use kernel
kernel["units"]["km"] is 1000
```

- The kernel reads `use` itself; `kernel` is a name it recognizes.
- There is no default name, so the top of a file shows whether it changes the language.
- It replaces `use compiler`.
- The name is the file's own: it can differ between files, and a library's `use kernel` does
  not give its users the name. `kernel` stays free as a variable's name.

## `shared` variables

Local data is an ordinary variable. For data that words share while the app runs:

```
shared units is a new table
```

What is fixed when the program is written belongs in the kernel: it is looked up while
compiling and costs the app nothing. What changes while the app runs belongs in a variable.

## Speed

Reach, grouping and the kernel's name are settled while compiling, so the app should not change;
check that the generated C stays the same. Measure `shared` against a local variable once it
exists.

## Decided

- Nothing is visible in a file without `use`, including the `forms` words (set, loops,
  `if ... otherwise`).
- `use kernel`, not `kernel is NAME`.

## Order of work

Stop after each step to judge it.

1. Named levels, replacing the chain of `use` lines. **Done:** `levels.def`, with 26 levels, which
   keeps the readings the library had.
2. Words reach one step. **Done.** The words a library is written with (`def`, `machine`) and level
   names are still shared by every file.
3. Kernel changes reach one step. The riskiest of these. **Done:** keys in `self`, changes to
   words, and the entry words (`def`, `machine`, `beside`, ...), which now need `use languages` and
   its neighbors. Level names are still shared (levels were later removed: see Grouping).
4. `use kernel`. **Done:** `kernel.def` replaces `compiler.def`.
5. `shared`. **Done.** Another file takes a shared name only with `use NAME from FILE` or
   `use NAME as OTHER from FILE`. Measured against an ordinary variable: no difference for a loop over a
   number or reads of a list; a word that updates a shared number took 57 ms against 51 ms for
   100 million calls.

Steps 5 and 6 above (`deflang words` and the reading order) are still open; `deflang words`
is best done after step 2.

`deflang words` is **done**: `deflang words FILE` lists what the file sees, and the editor asks it.
