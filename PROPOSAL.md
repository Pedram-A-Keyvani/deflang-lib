# Proposal: an extendable language that compiles to fast code

Updated 2026-12-07. Steps 1 to 4 of the order of work are done; 5 and 6 are not implemented. The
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
def beside (DEFINITION as written)
    DEFINITION["level"] is self["last word"]["level"]
```

An invented section, which the kernel knows nothing about:

```
self["units"] is a new table
self["units"]["km"] is 1000

def N (UNIT as written) in metres
    N * self["units"][UNIT]

say 5 km in metres          // the app contains 5 * 1000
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
