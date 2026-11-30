# settings

Validate a program's settings table against the names and value kinds it supports.
Settings can come from a file, memory, or another source. The website sample loads
`settings.toml` and checks it again whenever the file changes.

```
use settings
```

| Words | Does | Example |
|---|---|---|
| `A0 checked against A1` | The table A0, when each of its names is one of the table A1, and each value is of the kind A1 gives that name: "a whole number", "a number", "true or false" or "a text". Otherwise an error says which: a name it doesn't take, or a value of another kind. | `settings checked against kinds` |
