# formats

Values written for others to read: as HTML (escaped, so a browser shows it as text), as JSON.

```
use formats
```

In `core`, it follows `lists`. Load order affects how definitions combine; see the [core order](../core/README.md).

| Words | Does | Example |
|---|---|---|
| `A0 as html` | The text A0 as HTML shows it: <, >, & and quotes written so a browser shows them as text. | `"<b>" as html` |
| `A0 as json` | A0 as JSON: a table is an object, a list an array. | `[1, "a"] as json` |
