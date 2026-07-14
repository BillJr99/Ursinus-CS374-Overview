---
transition: zoom
---

## Model 1: One Idea, Four Notations (cont.)

```python
# Functional: composition
from functools import reduce
total_func = reduce(lambda a,b: a+b, map(lambda x: x*x, filter(lambda x: x%2==0, nums)), 0)

# Comprehension: declarative
total_comp = sum(x*x for x in nums if x % 2 == 0)
```
