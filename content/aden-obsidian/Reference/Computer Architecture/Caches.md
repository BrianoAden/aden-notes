---
title: Caches
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 1]]"
publish: false
---
A cache is a small amount of high-speed memory. Levels are ordered by size and speed: L1 is the smallest and fastest, and the last level is the largest and slowest.

## Inclusive and Exclusive
- **Inclusive:** everything in L1 is also in L2, and so on. Probing one level can tell you whether a value is cached.
- **Exclusive:** each level holds unique values.

## Lockup-Free Caches
**Hit under miss:** keep executing after a miss, and stop at the second miss.

## Multiple Processors
When processors have their own caches and share memory, copies of a variable must be kept coherent.

## To Fill In
- [ ] Miss under miss
- [ ] How coherence works

# References
