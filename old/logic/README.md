# logic

Logic: either, both, not.

```
use logic
```

In `core`, it follows `joined`. Load order affects how definitions combine; see the [core order](../core/README.md).

| Words | Does | Example |
|---|---|---|
| `either A0 or A1` | True if A0 or A1 is true. | `either 1 > 2 or 3 > 2` |
| `both A0 and A1` | True if A0 and A1 are both true. | `both 1 < 2 and 3 > 2` |
| `not A0` | The opposite of A0. | `not 1 > 2` |
