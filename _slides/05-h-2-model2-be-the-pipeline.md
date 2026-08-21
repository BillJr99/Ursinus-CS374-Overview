---
transition: zoom
---

## Model 2: Be the Pipeline

**A minimal Python tokenizer — watch the pipeline live:**

```python
import re

source = "total = 3 + price * 2"

TOKEN_SPEC = [                      # (type, pattern)
    ("NUMBER",  r"\d+(\.\d*)?"),
    ("IDENT",   r"[A-Za-z_]\w*"),
    ("ASSIGN",  r"="),
    ("PLUS",    r"\+"),
    ("STAR",    r"\*"),
    ("WS",      r"\s+"),
]

master = "|".join(f"(?P<{name}>{pat})" for name, pat in TOKEN_SPEC)
tokens = []
for m in re.finditer(master, source):
    kind = m.lastgroup
    if kind != "WS":
        tokens.append((kind, m.group()))

for tok in tokens:
    print(tok)
```
