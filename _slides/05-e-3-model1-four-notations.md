---
transition: zoom
---

## Model 1: One Idea, Four Notations

Continuing with the same `nums`:

**Object-oriented:**
```python
class EvenSquares:
    def __init__(self, data): self.data = data
    def total(self):
        return sum(x*x for x in self.data if x % 2 == 0)

print(EvenSquares(nums).total())  # 220
```

**Scheme-style functional:**
```python
from functools import reduce
even = filter(lambda x: x % 2 == 0, nums)
squared = map(lambda x: x * x, even)
print(reduce(lambda a, b: a + b, squared, 0))  # 220
```
