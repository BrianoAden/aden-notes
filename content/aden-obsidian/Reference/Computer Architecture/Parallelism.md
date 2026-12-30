---
title: Parallelism
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 1]]"
  - "[[Advanced VLSI Lecture 3]]"
publish: false
---
## Types
- **Instruction-level:** runs many instructions in parallel. Examples: pipelined, superscalar and VLIW processors.
- **Data-level:** performs identical operations on elements of large arrays. Examples: SIMD, vector and stream processors, and GPUs. An array might be split into four chunks, each added by a different adder.
- **Thread-level:** the most general. Multiprocessors support it as long as their software is compatible.

## Heterogeneous Computing
Use the best-matched device for each operation, such as DSP cores or throughput cores.

See also: [[CPUvsGPU|CPU vs GPU]], [[Pipelining]]

# References
