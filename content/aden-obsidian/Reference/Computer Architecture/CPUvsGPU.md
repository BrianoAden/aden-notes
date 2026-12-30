---
title: CPU vs GPU
type: concept
status: wip
lectures:
  - "[[Advanced VLSI Lecture 3]]"
publish: false
---
CPUs are latency oriented and best for sequential operations. GPUs are throughput oriented and good for parallel operations.

| | CPU | GPU |
|---|---|---|
| ALUs | Powerful, with reduced latency | Many, energy efficient, long latency, heavily pipelined |
| Caches | Large, to avoid long memory accesses | Small, to boost memory throughput |
| Control | [[BranchPrediction\|Branch prediction]] and data forwarding | Neither |
| Threads | | Needs a massive number to tolerate latency |

## Background
GPUs began as helpers that offloaded display tasks from the CPU. They gained computing capability as images became more complex, which led to CUDA, NVIDIA's Compute Unified Device Architecture.

See also: [[Parallelism]]

# References
