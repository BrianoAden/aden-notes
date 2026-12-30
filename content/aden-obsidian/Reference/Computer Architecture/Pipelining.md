---
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 2]]"
  - "[[ELEC428_Lec1]]"
title: Pipelining
publish: "true"
---
File Created: 2026-01-13 11:48  
Last Modified: 2026-01-13 11:48

Pipelining is the concept of breaking up a process or task into multiple stages, most of which can be operated within concurrently.

When a stage is freed up, the next instruction moves into it.

## Effect on Performance
For a 5-stage pipeline running *n* instructions:

$$CPI = 1 + \frac{4}{n}$$

CPI approaches 1 as the number of instructions grows. See [[ProcessorPerformance|Processor Performance]].

## RISC and CISC
Pipelining is much harder for [[CISC]] than for [[RISC]], because variable instruction lengths introduce hazards.

In hardware design, pipelining is also an [[High-Level Synthesis|HLS]] optimization.

# References
