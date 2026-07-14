---
transition: zoom
---

## Model 3: Python's Own Pipeline (cont.)

```python
# Stage 2: AST
print("\n=== AST ===")
tree = ast.parse(source)
print(ast.dump(tree, indent=2))
```
