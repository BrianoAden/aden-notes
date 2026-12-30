---
title: Sequential Logic
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 2]]"
  - "[[ELEC428_Lec1]]"
  - "[[ELEC428_Lec2]]"
publish: false
---
Sequential logic stores state and is evaluated only at a relevant clock edge or level. In Verilog, non-blocking assignment is used for sequential logic.

## Registers
An n-bit register is built from n edge-triggered [[Flip-Flops|flip-flops]], each storing 1 bit.
- **Read:** the current contents are always available at the output.
- **Write:** the value updates on the positive clock edge when write enable is asserted.
- A flip-flop can change every clock cycle. A register's enable signal controls when changes happen.

## Timing
- **Setup time:** data must be stable for a short time before the clock edge.
- **Hold time:** data must stay stable for a short time after the clock edge.

Compare with [[CombinationalLogic|combinational logic]].

# References
