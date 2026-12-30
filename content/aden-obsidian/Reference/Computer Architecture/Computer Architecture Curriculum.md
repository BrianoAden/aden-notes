---
type: study-plan
publish: "false"
---

Tags:  [[Reference.base|Computer Architecture]] [[High Performance Computer Architecture]]

# Computer Architecture Curriculum

A self-study path from logic gates to datacenter-scale systems, in nine stages. Each stage lists what to learn, what to read, and something to build. Week counts are rough estimates at about 8-10 hours a week; skim the stages you already covered in [[Computer Systems Architecture (ELEC 425) Course Outline|ELEC 425]] and [[High Performance Computer Architecture (ELEC 526) Course Outline|ELEC 526]] and spend the time on the builds instead.

# Table of Contents
1. [[#Roadmap]]
2. [[#Core Resources]]
3. [[#Stage 0 - Digital Logic Foundations]]
4. [[#Stage 1 - Instruction Set Architecture]]
5. [[#Stage 2 - Single-Cycle and Multi-Cycle Datapaths]]
6. [[#Stage 3 - Pipelining]]
7. [[#Stage 4 - Memory Hierarchy]]
8. [[#Stage 5 - Out-of-Order and Superscalar Execution]]
9. [[#Stage 6 - Multiprocessors and Coherence]]
10. [[#Stage 7 - Data Parallelism and Accelerators]]
11. [[#Stage 8 - I/O, Storage, and Datacenter Systems]]
12. [[#Capstone Projects]]
13. [[#Paper Reading List]]
14. [[#Self-Check Questions]]

# Roadmap

| Stage | Topic | Rough time | Build |
| --- | --- | --- | --- |
| 0 | Digital logic foundations | 2 weeks | ALU + register file in Verilog |
| 1 | Instruction set architecture | 2 weeks | Hand-assembled RISC-V programs |
| 2 | Single-cycle and multi-cycle datapaths | 2 weeks | Single-cycle RV32I core |
| 3 | Pipelining | 3 weeks | 5-stage pipeline with forwarding |
| 4 | Memory hierarchy | 3 weeks | Cache simulator |
| 5 | Out-of-order and superscalar | 4 weeks | Tomasulo / ROB simulator |
| 6 | Multiprocessors and coherence | 3 weeks | MSI/MESI protocol simulator |
| 7 | Data parallelism and accelerators | 2 weeks | SIMD kernel + GPU comparison |
| 8 | I/O, storage, datacenter | 2 weeks | Design write-up |

# Core Resources

**Textbooks**
- *Digital Design and Computer Architecture: RISC-V Edition* - Harris & Harris. Stages 0-3. Best bridge from gates to a working CPU.
- *Computer Organization and Design: RISC-V Edition* - Patterson & Hennessy. Stages 1-4. The standard undergraduate text.
- *Computer Architecture: A Quantitative Approach* (6th ed.) - Hennessy & Patterson. Stages 4-8. The standard graduate text.
- *Modern Processor Design* - Shen & Lipasti. Stage 5. Deepest treatment of superscalar design.
- *A Primer on Memory Consistency and Cache Coherence* - Sorin, Hill & Wood. Stage 6.

**Lecture series**
- Onur Mutlu - *Digital Design and Computer Architecture* (ETH Zurich) and *Computer Architecture* (CMU 18-447 / ETH). Full lectures on YouTube.
- MIT 6.004 *Computation Structures* - on MIT OpenCourseWare.
- Nand2Tetris - quick hands-on warm-up if Stage 0 feels rusty.

**Tools**
- Ripes - visual RISC-V pipeline and cache simulator.
- Verilator or Icarus Verilog + GTKWave - RTL simulation and waveforms.
- gem5 - full-system architecture simulator.
- ChampSim - trace-driven simulator used for branch predictor and prefetcher research.
- Compiler Explorer (godbolt.org) - see what the compiler emits for each ISA.

# Stage 0 - Digital Logic Foundations

**Goal:** build any combinational or sequential block from a spec and reason about its timing.

- [ ] Number systems, two's complement, fixed and floating point (IEEE 754)
- [ ] Boolean algebra, K-maps, combinational building blocks (mux, decoder, adder)
- [ ] Carry-lookahead and prefix adders; multipliers
- [ ] Latches, flip-flops, setup and hold time, clock skew
- [ ] Finite state machines (Moore vs Mealy)
- [ ] Critical path, max clock frequency, timing slack
- [ ] Verilog / SystemVerilog for synthesis

**Read:** Harris & Harris ch. 1-5.
**Build:** a 32-bit ALU and a 32x32 register file with testbenches.
**Related notes:** Digital Logic Design, [[Microprocessors]]

# Stage 1 - Instruction Set Architecture

**Goal:** understand the hardware/software contract and why ISAs look the way they do.

- [ ] What an ISA defines: registers, memory model, instruction encoding, privilege levels
- [ ] RISC-V RV32I: instruction formats (R, I, S, B, U, J)
- [ ] Addressing modes, calling conventions, the stack
- [ ] RISC vs CISC design philosophy; micro-ops in modern x86
- [ ] Performance: the iron law (time = instructions x CPI x cycle time)
- [ ] Amdahl's law, benchmarks, and how to report speedup honestly
- [ ] Exceptions, interrupts, and system calls

**Read:** Patterson & Hennessy ch. 1-2; H&P Appendix A.
**Build:** write sorting and recursion routines in RISC-V assembly; run them in Ripes.
**Related notes:** [[InstructionSetArchitecture]], [[RISC]], [[CISC]], [[RISCV]], [[MIPS]]

# Stage 2 - Single-Cycle and Multi-Cycle Datapaths

**Goal:** design a processor that correctly runs real programs.

- [ ] Datapath elements: PC, instruction memory, register file, ALU, data memory
- [ ] Control signal derivation from the opcode
- [ ] Single-cycle design and why its clock period is poor
- [ ] Multi-cycle design and FSM control
- [ ] Microprogrammed vs hardwired control

**Read:** Harris & Harris ch. 7; Patterson & Hennessy ch. 4 (first half).
**Build:** a single-cycle RV32I core in Verilog that passes the riscv-tests suite.
**Related notes:** [[Processor Microarchitecture]]

# Stage 3 - Pipelining

**Goal:** explain every hazard in a 5-stage pipeline and the hardware that resolves it.

- [ ] The classic IF / ID / EX / MEM / WB pipeline
- [ ] Data hazards: forwarding paths, load-use stalls
- [ ] Control hazards: flushing, branch resolution stage, delay slots
- [ ] Static and dynamic branch prediction: 1-bit, 2-bit, BTB, return address stack
- [ ] Correlating and tournament predictors: gshare, two-level, TAGE
- [ ] Precise exceptions in a pipeline
- [ ] Deeper pipelines: the frequency vs misprediction-penalty trade-off

**Read:** Patterson & Hennessy ch. 4 (second half); H&P Appendix C and section 3.3.
**Build:** extend the Stage 2 core to a 5-stage pipeline with forwarding and a 2-bit predictor. Measure CPI before and after each feature.
**Related notes:** [[Pipelining]], [[BranchPrediction]]

# Stage 4 - Memory Hierarchy

**Goal:** predict the cache and TLB behaviour of a program and design a hierarchy for a workload.

- [ ] Locality, and why hierarchies work
- [ ] Cache organisation: direct-mapped, set-associative, fully associative
- [ ] Address breakdown into tag / index / offset
- [ ] The 3 C's of misses: compulsory, capacity, conflict
- [ ] Replacement (LRU and approximations) and write policies (write-through, write-back, write buffers)
- [ ] Average memory access time and multi-level caches; inclusive vs exclusive
- [ ] Non-blocking (lockup-free) caches and miss status holding registers
- [ ] Hardware prefetching: next-line, stride, stream
- [ ] Virtual memory: page tables, multi-level page walks, demand paging
- [ ] TLBs; virtually-indexed physically-tagged caches and the aliasing problem
- [ ] DRAM organisation, refresh, and emerging memory (NVM, HBM)

**Read:** H&P ch. 2 and Appendix B.
**Build:** a trace-driven cache simulator in C with configurable size, associativity, and block size. Sweep the parameters and plot miss rate.

# Stage 5 - Out-of-Order and Superscalar Execution

**Goal:** trace an instruction through a modern out-of-order core, cycle by cycle.

- [ ] Instruction-level parallelism and its limits
- [ ] True, anti, and output dependencies
- [ ] Register renaming: RAT, physical register file, free list
- [ ] Tomasulo's algorithm and reservation stations
- [ ] Reorder buffer, in-order commit, precise state recovery
- [ ] Issue queue wakeup and select logic
- [ ] Load/store queues, store-to-load forwarding, memory disambiguation
- [ ] Speculation and misprediction recovery (checkpoints vs ROB walk)
- [ ] Superscalar fetch, decode, and rename width
- [ ] Simultaneous multithreading
- [ ] Speculative-execution side channels: Spectre and Meltdown
- [ ] VLIW and static scheduling as the alternative path

**Read:** H&P ch. 3; Shen & Lipasti ch. 4-5 and 9.
**Build:** a cycle-accurate Tomasulo simulator with a ROB in C. Then explore core parameters (ROB size, width) in gem5's O3 CPU.

# Stage 6 - Multiprocessors and Coherence

**Goal:** reason about correctness and performance when cores share memory.

- [ ] Shared-memory vs message-passing; SMP, NUMA, clusters
- [ ] The cache coherence problem
- [ ] Snooping protocols: MSI, MESI, MOESI, MESIF
- [ ] Directory-based protocols and scalability
- [ ] False sharing
- [ ] Memory consistency models: sequential consistency, TSO, relaxed models
- [ ] Synchronisation primitives: test-and-set, LL/SC, compare-and-swap
- [ ] Spin locks, sleep locks, lock-free data structures
- [ ] Transactional memory
- [ ] Interconnects: buses, meshes, and on-chip networks

**Read:** H&P ch. 5; Sorin, Hill & Wood (entire primer).
**Build:** a multi-core cache simulator implementing MSI then MESI; count bus transactions and invalidations on shared-memory traces.

# Stage 7 - Data Parallelism and Accelerators

**Goal:** know when general-purpose cores stop being the right answer.

- [ ] Flynn's taxonomy
- [ ] Vector architectures and SIMD extensions (SSE/AVX, NEON, RISC-V V)
- [ ] GPU architecture: SIMT execution, warps, memory hierarchy
- [ ] The end of Dennard scaling and the slowing of Moore's law
- [ ] Domain-specific accelerators: TPUs and other ML hardware
- [ ] FPGAs vs ASICs as accelerator platforms
- [ ] Processing-in-memory and compute-in-storage

**Read:** H&P ch. 4 and ch. 7.
**Build:** take one kernel (matrix multiply or a convolution), write scalar, SIMD-intrinsic, and GPU versions, and explain the measured speedups.
**Related notes:** [[Advanced VLSI]]

# Stage 8 - I/O, Storage, and Datacenter Systems

**Goal:** see the whole machine, from device to warehouse.

- [ ] I/O fundamentals: bandwidth, latency, interrupts vs polling, DMA
- [ ] PCIe, CXL, and RDMA (InfiniBand, RoCE)
- [ ] Storage: disks, SSDs, RAID levels, erasure codes
- [ ] Scalable network topologies: Clos, butterfly, fat tree
- [ ] Warehouse-scale computers: power, cooling, cost, tail latency
- [ ] Virtualisation: hypervisors, hardware support, sharing vs isolation
- [ ] Resource scheduling in shared infrastructure

**Read:** H&P ch. 6 and Appendix D.
**Build:** a short design write-up: size the compute, memory, storage, and network for a workload of your choice and justify each trade-off.

# Capstone Projects

Pick one once the stages are done.

- [ ] **Out-of-order RISC-V core in RTL** - rename, issue queue, ROB; run it on an FPGA.
- [ ] **Branch predictor study** - implement gshare, tournament, and TAGE in ChampSim and compare MPKI across traces.
- [ ] **Prefetcher design** - build a stride or stream prefetcher and measure coverage and accuracy.
- [ ] **gem5 design-space exploration** - sweep cache and core parameters for a benchmark suite; report performance per area.
- [ ] **Coherence protocol verification** - model MESI in a model checker and prove it never has two writers.

# Paper Reading List

Read these alongside the stage noted.

- [ ] Tomasulo, "An Efficient Algorithm for Exploiting Multiple Arithmetic Units" (1967) - Stage 5
- [ ] Smith, "A Study of Branch Prediction Strategies" (1981) - Stage 3
- [ ] Yeh & Patt, "Two-Level Adaptive Training Branch Prediction" (1991) - Stage 3
- [ ] McFarling, "Combining Branch Predictors" (1993) - Stage 3
- [ ] Seznec & Michaud, "A Case for (Partially) TAgged GEometric History Length Branch Prediction" (2006) - Stage 3
- [ ] Jouppi, "Improving Direct-Mapped Cache Performance by the Addition of a Small Fully-Associative Cache and Prefetch Buffers" (1990) - Stage 4
- [ ] Smith & Sohi, "The Microarchitecture of Superscalar Processors" (1995) - Stage 5
- [ ] Tullsen, Eggers & Levy, "Simultaneous Multithreading: Maximizing On-Chip Parallelism" (1995) - Stage 5
- [ ] Kocher et al., "Spectre Attacks: Exploiting Speculative Execution" (2018) - Stage 5
- [ ] Adve & Gharachorloo, "Shared Memory Consistency Models: A Tutorial" (1996) - Stage 6
- [ ] Herlihy & Moss, "Transactional Memory: Architectural Support for Lock-Free Data Structures" (1993) - Stage 6
- [ ] Hennessy & Patterson, "A New Golden Age for Computer Architecture" (2019) - Stage 7

# Self-Check Questions

If you can answer these without notes, the stage has stuck.

1. **Stage 1:** A change cuts instruction count by 10% but raises CPI by 15%. Is it a win?
2. **Stage 3:** Why can't forwarding alone fix a load followed immediately by a dependent instruction?
3. **Stage 3:** Why does a 2-bit counter beat a 1-bit predictor on loop branches?
4. **Stage 4:** For a 32 KB, 4-way cache with 64-byte blocks, how many index and offset bits are there?
5. **Stage 4:** What constraint must cache size and page size satisfy for a VIPT cache to avoid aliasing?
6. **Stage 5:** What does renaming remove that plain Tomasulo-style scheduling still needs to track?
7. **Stage 5:** Why must stores wait until commit to write memory, while loads can execute early?
8. **Stage 6:** What does the E state in MESI save compared with MSI?
9. **Stage 6:** Give a program whose result differs under TSO and sequential consistency.
10. **Stage 7:** Why does a branchy workload run poorly on a GPU?
