# number-words

Numbers written in words are numbers: `twenty one`, `one hundred and five`.

```
use number-words
```

Dependencies (installed automatically): `flag`.

In `core`, it follows `random`. Load order affects how definitions combine; see the [core order](../core/README.md).

| Words | Does | Example |
|---|---|---|
| `(A0: (?:(?:zero|one|two|three|four|five|six|seven|eight|nine|ten|eleven|twelve|thirteen|fourteen|fifteen|sixteen|seventeen|eighteen|nineteen|twenty|thirty|forty|fifty|sixty|seventy|eighty|ninety|hundred|thousand|million|billion)(?:\s+and\s+|-|\s+|$))+)` | numbers written in words: twenty one, one hundred and five, two thousand twenty six | `one hundred and five` |
