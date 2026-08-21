---
transition: zoom
---

## 2. From Text to Behavior: The Pipeline

The **interpreter** walks the tree, computing values within environments that give names their meanings. A **compiler** shares the front half and differs at the back, emitting code instead of computing values; we focus on interpretation, and the principles transfer.

What flows through the pipeline is built from each language's **primitives**: its *values* (numbers, strings, booleans), the *operators* that combine them (`+`, `<`, `and`), and the *forms* that structure behavior (assignment, selection, iteration, function application).

Every language is some choice of primitives plus rules for composing them; the *Type Systems* and *Control Flow* activities make those choices precise.
