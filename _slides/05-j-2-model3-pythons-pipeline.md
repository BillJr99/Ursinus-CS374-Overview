---
transition: zoom
---

## Model 3: Python's Own Pipeline

```python
# Stage 1: Tokens
tokens = list(tokenize.generate_tokens(io.StringIO(source).readline))
for tok in tokens:
    if tok.type not in (tokenize.NL, tokenize.NEWLINE, tokenize.ENDMARKER):
        print(f"  {tokenize.tok_name[tok.type]:10} {tok.string!r}")

# Stage 2: AST
tree = ast.parse(source)
print(ast.dump(tree, indent=2))

# Stage 3: Bytecode (compiled)
code = compile(source, "<string>", "exec")
dis.dis(code)
```

> **Watch out!** Python is both compiled *and* interpreted: it compiles source to bytecode, then a virtual machine *interprets* that bytecode. When we say "interpreter" in this course, we mean the tree-walking variety that reads an AST directly.
