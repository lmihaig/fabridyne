# Fabridyne: A Cycle-Accurate Out-of-Order Processor Simulator

Fabridyne is a cycle-accurate simulator for a custom out-of-order processor that executes a subset of the RISC-V instruction set. Written in Rust, it models the processor's microarchitecture, including its data structures and pipeline, on a cycle-by-cycle basis.

The simulator's primary output is a JSON log detailing the complete state of all microarchitectural structures at the end of each cycle. This log can be analyzed or visualized using the provided HTML/JavaScript tool.

The simulator implements a superscalar processor capable of fetching, renaming, dispatching, issuing, and committing up to four instructions per cycle. Its design is inspired by the MIPS R10000 and features a robust pipeline for handling data hazards and precise exceptions.

Example input:

```asm
  "addi x0, x0, 1",
  "addi x0, x0, 2",
  "add x0, x0, x0",
  "add x0, x0, x0",

  "sub x0, x0, x0",
  "addi x0, x0, 2",
  "mulu x0, x0, x0",
  "mulu x0, x0, x0",

  "add x0, x0, x0",
  "add x0, x0, x0",
  "divu x0, x0, x0",
  "remu x0, x0, x0"
```
