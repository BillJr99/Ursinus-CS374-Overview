---
transition: zoom
---

## Model 2: Be the Pipeline (cont.)

```python
TOKEN_SPEC = [
    ("NUMBER",  r"\d+(\.\d*)?"),
    ("IDENT",   r"[A-Za-z_]\w*"),
    ("ASSIGN",  r"="),
    ("PLUS",    r"\+"),
    ("STAR",    r"\*"),
    ("WS",      r"\s+"),
]
```
