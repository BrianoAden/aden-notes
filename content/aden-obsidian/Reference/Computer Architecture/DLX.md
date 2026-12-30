---
title: DLX
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 1]]"
  - "[[ELEC428_Lec2]]"
publish: false
---
DLX is an idealized [[RISC]] processor, similar to [[MIPS]] and [[RISCV|RISC-V]].

## Simplified DLX ISA
- All operands are 32-bit.
- 32 integer general-purpose registers and 32 floating-point registers, each 32-bit.
- Memory is accessed using **base + offset**.
- **Load/store architecture:** only LW and SW access memory. LW reads a word into a register, and SW writes a register to memory.
- **Branch target:** PC + 4 + sign-extended(d), where d is a 16-bit displacement.

## No Condition Codes
A condition code is a flag set as a side effect of another instruction, such as a carry or overflow. DLX leaves them out because they create extra state that may not be needed.

See also: [[SingleCycleProcessor|Single-Cycle Processor]]

# References
