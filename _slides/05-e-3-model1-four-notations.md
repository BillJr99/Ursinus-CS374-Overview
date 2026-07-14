---
transition: zoom
---

## Model 1: One Idea, Four Notations (cont.)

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
