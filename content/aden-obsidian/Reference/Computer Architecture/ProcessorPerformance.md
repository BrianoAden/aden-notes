---
title: Processor Performance
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 2]]"
  - "[[ELEC428_Lec1]]"
publish: false
---
## Metrics
- **IPC:** instructions per cycle, equal to 1/CPI.
- **CPI:** cycles per instruction. For a [[SingleCycleProcessor|single-cycle processor]], CPI = 1.
- **MIPS rating:** millions of instructions per second.

$$MIPS = f_{clk} \times IPC \times 10^{-6}$$

## Improving Performance
- **Raise the clock frequency:** the main focus in the early days. The clock period is bounded by register-to-register delay, so breaking up combinational logic with registers helps.
- **Raise IPC:** the focus of more modern techniques.
- **Variable-cycle execution:** let some instructions take more cycles than others, which can allow a faster clock.
- **[[Pipelining]]**

"Optimize the common case" is a corollary of **Amdahl's Law**.

# References
