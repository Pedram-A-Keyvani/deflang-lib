# questions

Questions: A0 ?, is not ?, A0 that A1.

```
use questions
```

Dependencies (installed automatically): `flag`.

In `core`, it follows `loops`. Load order affects how definitions combine; see the [core order](../core/README.md).

| Words | Does | Example |
|---|---|---|
| `is not ?` | Flips the answer the line before left, like an else; an error if it left none. | `is not ?` |
| `A0 ?` | Asks a question: the indented lines below run only if A0 is true. | `5 > 3 ?` |
| `A0 that A1` | Puts the value of A0 in front of A1 and runs it. | `2 that > 1` |
