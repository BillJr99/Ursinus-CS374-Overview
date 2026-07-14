---
transition: zoom
---

## Critical Thinking Questions

1. For each version, identify what the *programmer* must keep track of (loop counters, intermediate state, nothing?). Which version says *what* to compute and which says *how*?
2. Rank the four for readability by a newcomer, and separately for your own confidence that each is correct. Did the rankings differ? Why might they?
3. The Scheme-style version is built from three reusable pieces (`filter`, `map`, `reduce`). Identify the analogous pieces hiding inside the Python comprehension.
4. Propose one computation that would be awkward to express declaratively but easy imperatively. What does that suggest about general-purpose versus domain-specific languages?

> **Watch out!** "Declarative" does not mean "shorter." A SQL query can be more verbose than an equivalent Python loop. Declarative means you describe *what result you want*, not *the steps to produce it*. Don't confuse conciseness with paradigm.
