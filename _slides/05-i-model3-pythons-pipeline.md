---
transition: zoom
---

## Model 3: Python's Own Pipeline

> **Intuition:** You've been using Python as a black box — type code in, get output out. In this model you'll open the lid and watch Python process its own source code step by step, the same way a mechanic puts a car on a lift to show you what's happening beneath the hood. Seeing Python's actual tokens, AST, and bytecode demystifies the interpreter and previews exactly what you'll build in your own project.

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

# Stage 2: AST
print("\n=== AST ===")
tree = ast.parse(source)
print(ast.dump(tree, indent=2))

# Stage 3: Bytecode (compiled)
print("\n=== BYTECODE ===")
code = compile(source, "<string>", "exec")
dis.dis(code)
```

### Critical Thinking Questions

8. How many tokens does Python produce for `total = 3 + 2 * 5`? Which token is the operator precedence information *not* encoded in (it appears in the AST instead)?
9. The AST shows a `BinOp` with `Mult` nested inside `Add`. How does the tree *encode* precedence without any explicit precedence rules?
10. The bytecode shows `BINARY_OP` instructions. These are the *output* of Python's compiler. What is the input to an interpreter, by contrast?

> **Watch out!** Python is both compiled *and* interpreted: it compiles your source to bytecode (the `.pyc` files), then a virtual machine *interprets* that bytecode. When we say "interpreter" in this course, we mean the tree-walking variety that reads an AST directly — not CPython's bytecode VM. Both are interpreters in spirit; just be clear which level you're describing.
