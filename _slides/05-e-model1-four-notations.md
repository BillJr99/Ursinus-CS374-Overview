---
transition: zoom
---

## Model 1: One Idea, Four Notations

> **Intuition:** Think of the same recipe written in four different styles — a traditional French cookbook, a quick-reference cheat sheet, a flowchart, and a voice command to a smart speaker. The dish comes out the same, but each style reflects different assumptions about who's cooking and what they already know. The four code snippets below do the same arithmetic, but each reveals a different programming *paradigm* — a different mental model for organizing computation.

The same computation — summing the squares of the even numbers in a list — in four notations:

**Python (imperative/functional blend):**
```python
nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
total = sum(x*x for x in nums if x % 2 == 0)
print(total)  # 220
```

**Python OO style:**
```python
nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

class VowelCounter:  # reusing class structure for illustration
    def __init__(self, data): self.data = data
    def sum_even_squares(self):
        return sum(x*x for x in self.data if x % 2 == 0)

vc = VowelCounter(nums)
print(vc.sum_even_squares())  # 220
```

**Scheme-style functional (Python simulation):**
```python
from functools import reduce

nums = list(range(1, 11))
even = list(filter(lambda x: x % 2 == 0, nums))
squared = list(map(lambda x: x * x, even))
total = reduce(lambda a, b: a + b, squared, 0)
print(total)  # 220
```

**All four approaches — same answer, different mental models:**
```python
nums = list(range(1, 11))

# Imperative: explicit state
total_imp = 0
for x in nums:
    if x % 2 == 0:
        total_imp += x * x

# Functional: composition
from functools import reduce
total_func = reduce(lambda a,b: a+b, map(lambda x: x*x, filter(lambda x: x%2==0, nums)), 0)

# Comprehension: declarative
total_comp = sum(x*x for x in nums if x % 2 == 0)

print(f"Imperative: {total_imp}")
print(f"Functional: {total_func}")
print(f"Comprehension: {total_comp}")
print(f"All equal? {total_imp == total_func == total_comp}")
```
