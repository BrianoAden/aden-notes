---
title: Single-Cycle Processor
type: concept
status: wip
lectures:
  - "[[High Performance Computer Architecture Lecture 2]]"
  - "[[ELEC428_Lec2]]"
publish: false
---
In a single-cycle design, every instruction completes in one clock cycle. These notes use [[DLX]] as the example.

## Functional Modules
- **Program counter:** tracks the current place in the program.
- **Instruction memory:** returns the instruction at an address.
- **Decoder:** generates control signals from the instruction.
- **Register file:** an array of registers, typically 32, with two source reads and one destination write.
- **ALU:** performs the operation selected by ALUop on two operands.
- **Data memory:** read by loads and written by stores.

## During the Clock Cycle
1. Read the instruction from instruction memory.
2. Decode it and generate control signals.
3. Read the source registers.
4. Generate the ALU output.
5. Read data memory, for a load.
6. Compute the new PC.

## At the Next Clock Edge
- Update the PC.
- Update the destination register, if there is one.
- Update data memory, for a store.

![[Pasted image 20250828100647.png]]

## Choosing a Path
Muxes select the correct path for each instruction, using control signals from the decoder. PCSel chooses between PC + 4 and a branch target, based on a condition determined by the ALU.

![[Pasted image 20250828101402.png]]

## Limitation
The clock period must cover the longest datapath. LW is the longest instruction, so it sets the clock period. [[Pipelining]] addresses this.

# References
