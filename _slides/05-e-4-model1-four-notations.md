---
transition: zoom
---

## Model 1: One Idea, Four Notations (cont.)

**Scheme-style functional (Python simulation):**
```python
from functools import reduce

nums = list(range(1, 11))
even = list(filter(lambda x: x % 2 == 0, nums))
squared = list(map(lambda x: x * x, even))
total = reduce(lambda a, b: a + b, squared, 0)
print(total)  # 220
```
