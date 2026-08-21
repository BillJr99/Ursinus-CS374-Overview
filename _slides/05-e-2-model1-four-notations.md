---
transition: zoom
---

## Model 1: One Idea, Four Notations

The same computation — summing the squares of the even numbers in a list — in four notations:

**Comprehension (declarative):**
```python
nums = list(range(1, 11))
total = sum(x*x for x in nums if x % 2 == 0)
print(total)  # 220
```

**Imperative (explicit state):**
```python
total = 0
for x in nums:
    if x % 2 == 0:
        total += x * x
print(total)  # 220
```
