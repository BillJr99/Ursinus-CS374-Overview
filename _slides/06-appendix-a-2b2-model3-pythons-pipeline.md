---
transition: zoom
---

## Model 3: Python's Own Pipeline (cont.)

```python
# Stage 3: Bytecode (compiled)
print("\n=== BYTECODE ===")
code = compile(source, "<string>", "exec")
dis.dis(code)
```
