---
transition: zoom
---

## Model 2: Be the Pipeline

> **Intuition:** Imagine a customs officer at an airport breaking your passport down into individual fields — name, date of birth, nationality — before any decision gets made. The lexer does exactly that: it reads a raw stream of characters and groups them into labeled chunks ("this is a number," "this is a variable name") so the later stages never have to squint at raw text again. In this model you'll write a tiny version of that officer.

Consider the source text: `total = 3 + price * 2`
