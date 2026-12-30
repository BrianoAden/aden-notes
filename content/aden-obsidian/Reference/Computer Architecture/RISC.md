---
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 1]]"
  - "[[ELEC428_Lec1]]"
  - "[[ELEC428_Lec2]]"
title: RISC
publish: "true"
---
File Created: 2026-01-13 11:44  
Last Modified: 2026-01-13 11:44

A Reduced Instruction Set Computer uses a small set of simple instructions so that each can complete quickly.

## Why RISC?
- **Software:** compilers seldom used very complex instructions.
- **Hardware:** main memory got larger and cheaper, so the larger instruction memory RISC needs became affordable.
- **Decoding:** simpler instructions are easier to decode. A smaller decoder leaves chip area for more registers and caches.
- **Optimization:** techniques like [[Pipelining|pipelining]] are easier to apply.

## Characteristics
- **Load/store architecture:** only load and store instructions access memory. Other operations work on registers.
- Programs need more instructions than on [[CISC]], since each one does less.

Examples: [[DLX]], [[MIPS]], [[RISCV|RISC-V]]

# References
