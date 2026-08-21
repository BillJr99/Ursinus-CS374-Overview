---
transition: zoom
---

## Model 3: Python's Own Pipeline

> **Intuition:** You've been using Python as a black box — type code in, get output out. Here we open the lid and watch Python process its own source code stage by stage, the way a mechanic puts a car on a lift. Python uses the very same pipeline you just traced by hand, and you can inspect every stage of it.

```python
import ast, dis, tokenize, io

source = "total = 3 + 2 * 5"
```
