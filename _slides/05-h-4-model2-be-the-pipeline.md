---
transition: zoom
---

## Model 2: Be the Pipeline (cont.)

> **Watch out!** The lexer cannot catch all errors — it only sees one token at a time and has no memory of what came before. `total = 3 + * 2` contains five perfectly valid tokens; the *sequence* is illegal. Only the parser, which knows the grammar rules about how tokens may be combined, can flag that two operators in a row is a syntax error.
