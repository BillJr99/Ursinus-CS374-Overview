---
transition: zoom
---

## What this Course is About

<div style="display:flex; gap:32px; align-items:flex-start; font-size:1.3em;" markdown="1">

<div style="flex:1;" markdown="1">
**x86-64**

```
movl	$5, -4(%rbp)
movl	-4(%rbp), %eax
imull	%eax, %eax
movl	%eax, -8(%rbp)
movl	$0, %eax
```
</div>

<div style="flex:1;" markdown="1">
**MIPS**

```
li	$2,5
sw	$2,0($fp)
lw	$2,0($fp)
mul	$2,$2,$2
sw	$2,4($fp)
```
</div>

</div>

- Same program, two assembly dialects. What is the same? What is different?
