---
transition: zoom
---

## 2. From Text to Behavior: The Pipeline

**Every implementation answers the same question: how does this string of characters become behavior?** The classical pipeline, which is also the skeleton of this course and of your project, proceeds in stages:

$$
\text{characters} \xrightarrow{\text{lexer}} \text{tokens} \xrightarrow{\text{parser}} \text{syntax tree} \xrightarrow{\text{interpreter}} \text{value}
$$

The **lexer** (scanner) groups characters into meaningful units called tokens, using the machinery of regular expressions and finite automata. The **parser** assembles tokens into a tree according to a grammar.
