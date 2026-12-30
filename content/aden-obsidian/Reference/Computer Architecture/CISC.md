---
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 1]]"
  - "[[ELEC428_Lec1]]"
  - "[[ELEC428_Lec2]]"
title: CISC
publish: "true"
---
File Created: 2026-01-13 11:44  
Last Modified: 2026-01-13 11:44

A Complex Instruction Set Computer provides instructions that each perform a more complex task, such as a string compare. It was the main school of thought before [[RISC]].

## Why CISC?
- **Reduce the semantic gap:** instructions closer to language constructs reduce the burden on compilers, in theory.
- **Reduce instruction memory size:** this mattered when main memory was expensive and small.
- **Avoid repeated work:** fewer fetch and decode cycles per task.

## Drawbacks
- The complex instructions were hardly ever used.
- Decoding them slowed down the entire system.
- Variable instruction lengths make [[Pipelining|pipelining]] much more difficult. Modern processors get around this by converting instructions into micro-operations internally.

# References
