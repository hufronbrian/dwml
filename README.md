# DWML - DontWorry Markup Language

A simple, escape-free markup language for structured data.

"DontWorry" - you don't have to worry about special characters breaking your data.

## Why DWML?

| Feature | YAML | TOML | JSON | DWML |
|---------|------|------|------|------|
| Escaping needed | Yes | Yes | Yes | No |
| Nesting | Indent | Tables | Braces | Tags |
| Comments | # | # | No | Yes |
| Human readable | Yes | Yes | Ok | Yes |
| LLM friendly | Ok | Ok | Ok | Yes |
| Safe for diffs | No | No | No | Yes |

DWML tags are designed to be unique - they almost never appear in normal text.

## Format

### Block Tags

Open: `=d=name=w=`
Close: `=q=name=e=`

```
=d=config=w=
=x= theme;|dark|; =z=
=x= language;|en|; =z=
=q=config=e=
```

### Inline Tags

| Tag | Purpose |
|-----|---------|
| `=dw=...=wd=` | Container/grouping |
| `=x=...=z=` | Key-value content |
| `=+=...=o=` | Added line (diff) |
| `=-=...=o=` | Removed line (diff) |
| `=#=...=o=` | Comment |

### Value Syntax

```
=x= key;|value|; =z=
```

- `;|` opens value
- `|;` closes value
- `,` separates multiple values

Examples:

```
=x= file;|./doc.txt|; =z=
=x= tags;|red|;,;|green|;,;|blue|; =z=
=x= host;|localhost|; port;|5432|; =z=
```

### Why `;|` and `|;`?

Semicolon + pipe is extremely rare in normal text. This means content with pipes, colons, quotes, code - anything - just works:

```
=x= path;|C:\Users\name|; =z=
=x= json;|{"key": "value"}|; =z=
=x= code;|function() { return x; }|; =z=
=x= table;|col1 | col2 | col3|; =z=
```

No escaping. No corruption. DontWorry.

## Examples

### Simple metadata

```
=d=meta=w=
=x= file;|./document.txt|; =z=
=x= version;|1.0|; =z=
=x= created;|2026-01-15T10:00:00Z|; =z=
=q=meta=e=
```

### Config with comments

```
=d=config=w=
=#= application settings =o=
=x= app_name;|MyApp|; =z=
=x= debug;|false|; =z=
=#= database =o=
=x= db;|localhost|;,;|5432|;,;|myapp|; =z=
=q=config=e=
```

### History with diffs

```
=d=history=w=
=dw=
=x= 2026-01-15T14:00:00Z;|initialized|; =z=
=wd=
=dw=
=x= 2026-01-15T14:10:00Z;|save:1|; =z=
=+= added this line =o=
=-= removed this line =o=
=wd=
=q=history=e=
```

## Python Parser

A reference parser is included:

```python
from dwml import DWML

# Parse
doc = DWML.parse(content)
meta = doc.block("meta")
file = meta.get("file")
tags = meta.get_list("tags")

# Create
doc = DWML()
doc.add_block("config", {
    "theme": "dark",
    "fonts": ["Arial", "Helvetica"]
})
output = doc.render()
```

### Functions

```python
import dwml

# Quick helpers
dwml.has_block(content, "meta")
dwml.get_field(content, "meta", "file")
dwml.create_block("config", {"key": "value"})
dwml.update_field(content, "meta", "version", "2.0")
```

## File Extensions

Recommended: `.txt`, `.dwml`, or `.dwd`

## Use Cases

- Config files (escape-free values)
- History/changelog logs
- Diff storage (added/removed lines)
- LLM context/memory files
- Any structured data with unpredictable content

## Related

- [DocWire](https://github.com/hufronbrian/docwire) - Per-file versioning system using DWML

## Fork This

This project may not be actively maintained. That's okay.

DWML is a format, not a product. If it works for you:
- Use it
- Fork it
- Extend it
- Build something better

The spec is yours to evolve.

## License

[GPLX-XBasic](https://github.com/hufronbrian/gplx) - See LICENSE for details. 
