---
transition: zoom
---

## 2. From Text to Behavior: The Pipeline

**Every implementation answers the same question: how does this string of characters become behavior?** The classical pipeline, which is also the skeleton of this course and of your project, proceeds in stages:

$$
\text{characters} \xrightarrow{\text{lexer}} \text{tokens} \xrightarrow{\text{parser}} \text{syntax tree} \xrightarrow{\text{interpreter}} \text{value}
$$
