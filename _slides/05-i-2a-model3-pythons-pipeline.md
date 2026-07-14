---
transition: zoom
---

## Model 3: Python's Own Pipeline (cont.)

Python itself uses the same pipeline. You can inspect every stage:

```python
import ast, dis, tokenize, io

source = "total = 3 + 2 * 5"

# Stage 1: Tokens
print("=== TOKENS ===")
tokens = list(tokenize.generate_tokens(io.StringIO(source).readline))
for tok in tokens:
    if tok.type not in (tokenize.NL, tokenize.NEWLINE, tokenize.ENDMARKER):
        print(f"  {tokenize.tok_name[tok.type]:10} {tok.string!r}")
```
