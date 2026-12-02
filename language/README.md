# language

Choose a language to write a definition's body. Each language is declared in its own
file:

| File | Use | Gives |
|---|---|---|
| `def.def` | `use language/def` | `def …`: a definition whose body is def-lang |
| `html.def` | `use language/html` | `html …`: a def whose body is HTML |
| `css.def` | `use language/css` | `css …`: a def whose body is a style sheet |
| `javascript.def` | `use language/javascript` | `javascript …`: a def whose body is JavaScript for the browser |
| [`rust/main.def`](rust/main.def) | install `language/rust`, then `use rust` | `rust …`: a def whose body is compiled Rust |

The Rust library includes its own `adapter.py`, named directly by the `adapter`
field under `language rust`; the kernel loads it when `use rust` imports the
library. It requires `rustc` to compile Rust bodies. Install it with:

```console
def-lang install https://github.com/Pedram-A-Keyvani/deflang-lib.git#language/rust
```

The adapter implements the generic body-adapter contract. Def-lang keeps
phrase matching, modifiers, statements, hooks, scopes, and values in its one shared
kernel. Rust bodies can call back into that kernel through the host API.

## def

- The body's lines run one by one, like a file's lines, with `A0`, `A1`, … put in:
  a number, true or false, or nothing written as code; any other value (a text, a
  list, a table, a line kept for later) as a variable of the call named `A0`, `A1`,
  …, so a text never joins the words around it; or the words as they are written for
  a definition that keeps its arguments' words (`def[written]`).
- Its value is the value of the last line that has one.
- The variables it sets are its own and end with it. A `written` definition has none
  of its own: it runs where its words were written, with the variables there.
- Its definitions may have flags, like every language's: `def[written] …`.

```
use core
def A0 doubled
    A0 + A0
say 4 doubled
```

```console
8
```

## html

- The body is the def's value, with `A0`, `A1`, … filled in as escaped text.
- An element with `def="name"` and nothing inside gets that def's result as its
  content: `<nav def="site nav"></nav>`, `<script def="web script"></script>`,
  `<style def="hello style"></style>`.
- An `html`, `javascript` or `css` def's result goes in as it is (it is your own
  code); any other value is escaped.
- HTML templates, files with `{{ def-lang }}` in them, are the `template` library.

```
use core
use language/html
html greeting A0
    <p>Hello A0</p>
say greeting "<b>Sam</b>"
```

```console
<p>Hello &lt;b&gt;Sam&lt;/b&gt;</p>
```

## css

- The body is the def's value, with `A0`, `A1`, … filled in as they are.
- A value with `{`, `}`, `;` or `<` in it is refused, so it can't break out of its
  rule, or out of the page's `<style>`.
- An HTML def puts it in with `<style def="name"></style>`; in a view, it only styles
  that view.

```
use core
use language/css
css accent A0
    h1 { color: A0; }
say accent "teal"
```

```console
h1 { color: teal; }
```

## javascript

- The body is the def's value, as code, with `A0`, `A1`, … filled in as JavaScript
  values (text is quoted, and can't end the page's `<script>` early).
- An HTML def puts it in with `<script def="name"></script>`.

```
use core
use language/javascript
javascript welcome A0
    alert(A0)
say welcome "Sam"
```

```console
alert("Sam")
```

**Writing your own:** [ENTRIES.md](../ENTRIES.md) says what each word of a language means.
