---
transition: zoom
---

## Model 2: Be the Pipeline

> **Intuition:** Imagine a customs officer at an airport breaking your passport down into individual fields — name, date of birth, nationality — before any decision gets made. The lexer does exactly that: it reads a raw stream of characters and groups them into labeled chunks ("this is a number," "this is a variable name") so the later stages never have to squint at raw text again. In this model you'll write a tiny version of that officer.

Consider the source text: `total = 3 + price * 2`

**A minimal Python tokenizer — watch the pipeline live:**
```python
import re

source = "total = 3 + price * 2"

# A simple token spec: (type, pattern)
TOKEN_SPEC = [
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

### Critical Thinking Questions

5. As a team, list the tokens the lexer produced. How many are there? Did anyone's count differ?
6. The interpreter must compute `price * 2` before adding 3. Where in the pipeline is that ordering decided: the lexer, the parser, or the interpreter? Defend your answer.
7. Suppose the text were `total = 3 + * 2`. At which stage should the error be caught, and what should a *helpful* error message say?

> **Watch out!** The lexer cannot catch all errors — it only sees one token at a time and has no memory of what came before. `total = 3 + * 2` contains five perfectly valid tokens; the *sequence* is illegal. Only the parser, which knows the grammar rules about how tokens may be combined, can flag that two operators in a row is a syntax error.
