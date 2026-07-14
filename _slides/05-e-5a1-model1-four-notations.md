---
transition: zoom
---

## Model 1: One Idea, Four Notations (cont.)

**All four approaches — same answer, different mental models:**

```python
nums = list(range(1, 11))

# Imperative: explicit state
total_imp = 0
for x in nums:
    if x % 2 == 0:
        total_imp += x * x
```
