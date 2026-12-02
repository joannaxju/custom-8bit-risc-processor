# Custom 8-Bit RISC Processor

A single-cycle 8-bit RISC processor designed from the instruction set architecture (ISA) through SystemVerilog RTL, assembly programming, and machine-code generation. The processor uses a **9-bit fixed-length instruction format** and an **8-bit datapath**, and runs three workloads that operate on 16-bit and 32-bit data.

The project covers the full hardware/software flow: ISA design, a custom C++ assembler, three assembly programs, and the SystemVerilog processor that executes them.

---

## Goal and Scope

The goal was a processor that correctly runs three required programs. It is a single-cycle design, and performance optimization was not a goal, so the design effort went into the ISA and the hardware/software tradeoffs that make the programs fit.

---

## Design Constraints

The three required programs work on 16-bit and 32-bit values, but the datapath is only 8 bits wide. Each constraint led to the next:

1. **8-bit datapath, 16-bit and larger data.** Every 16-bit or 32-bit operation has to be built from byte-sized steps, which makes the assembly algorithms long and elaborate.
2. **Multi-byte algorithms need more instruction variety.** Adds with carry, shifts, and rotates are needed to propagate data across bytes.
3. **Only 9 bits per instruction.** That limits how many instructions can exist, how many registers each instruction can name, and how large a branch offset can be. All 8 opcodes are in use.
4. **Branch reach.** The programs contain large loops and nested loops, but the offset field is small, so jump distance became the hardest tradeoff.

---

## Design Decisions

### A small, functionally complete instruction set

`and` and `xor` together with constants give a complete logic set, so `or` and `not` were removed. XOR with an all-ones value is NOT, and OR can be built from the two (`a OR b = (a XOR b) XOR (a AND b)`).

Constants come from the ISA itself. `and RL, RM` produces zero (RL and RM share no set bits), and `addi` builds any other value from there. For example, program 2 builds 255 with seventeen `addi R1, 15` instructions.

### Reduced register encodings and constant registers

Arithmetic and logic (A-type) instructions name only four registers, R1, R2, RL, and RM, because the ALU did not need access to all eight and the instruction word had no room for it. RL (`0x01`) and RM (`0x80`) are read-only constants. They supply zero without spending a dedicated register, and they also serve as bit masks. In program 3, RL tests the low bit and RM isolates and flips the sign bit.

### R3 as an implicit accumulator

A-type instructions always write to R3. An explicit destination field would not fit in 9 bits (3-bit opcode, two 2-bit sources, and a 2-bit function field already use all of them), so the implicit destination saves a register field. The cost is extra `mov` instructions to copy results out of R3.

### Carry-aware arithmetic

Programs 1 to 3 work on 16-bit and 32-bit data, so `adc` and the rotate-through-carry instructions (`rlc`, `rrc`) let a multi-byte add or shift propagate carry from one byte to the next. `add` and the shift instructions update the carry flag for the same purpose.

### Unsigned hardware, signed software

`cmp` and `addi` are unsigned on purpose. Signed arithmetic is handled in the assembly algorithms instead of in hardware, which keeps the datapath and control logic simple. The cost is more instructions in the programs.

### Control flow: `ju` and `bge`

The branch group was reduced to `ju` (backward jump) and `bge` (forward conditional branch), with `done` encoded as a `ju` with offset 0.

- `ju` exists to support loops. The programs require large loops and nested loops, so a backward jump was essential.
- `bge` also doubles as a forward jump. If it follows a compare that always evaluates greater-or-equal, such as comparing a register with itself, the branch is always taken. This removed the need for a dedicated jump-down instruction.

### Trading instructions for branch reach

The original design had six branch types: `ju`, `jd`, `be`, `bge`, `ble`, and `done`. Six types need a 3-bit type field, which left only 3 bits for the offset (a reach of 7 instructions). That was far too short for loops that span tens to hundreds of instructions.

Removing `be`, `ble`, `jd`, `or`, and `not` shrank the branch group to two types, so the type field dropped from 3 bits to 1 and the offset grew from 3 bits to 5 (a reach of 31). The offset was changed partway through the design, before the programs were fully chained with 3-bit offsets.

| | 3-bit offset (estimated) | 5-bit offset (final) |
|---|---|---|
| Program 1 | ~30 `ju` instructions | 8 `ju` instructions |
| Program 2 | 50+ `ju` instructions; ~300 lines projected to grow past 1,000 | 23 `ju` instructions; 343 instructions |

The 3-bit figures are estimates, since that version was never completed. A chain is one `ju` in the sequence that carries a loop's end back to its start, because the short reach forces each long jump to be split into several.

### Costs of these choices

- **Constants are expensive.** `addi` is 29% to 38% of each program because its immediate is only 4 bits wide.
- **Chaining adds code and runtime.** Long backward jumps run through chains of `ju` instructions. In program 3 the main loop is a 42-jump chain, and about 31% of the program is spent on `ju` instructions and always-true compare-and-branch pairs.
- **`addi` reaches only R1 to R4.** Incrementing a higher register takes three instructions: `mov` it into R1, `addi`, and `mov` it back.
- **The accumulator adds moves.** Program 3 spends 64 `mov` instructions copying results out of R3.

---

## Target Programs

Each program is written in the custom assembly language and converted into 9-bit machine code by the [custom assembler](assembler/). The machine code is loaded into the instruction ROM.

| Program | Instructions | `addi` share | `ju` instructions |
|---|---|---|---|
| 1. Closest and farthest Hamming pairs | 102 | 29% | 8 |
| 2. Closest and farthest arithmetic pairs | 343 | 38% | 23 |
| 3. 16 × 16-bit multiplication | 979 | 36% | 74 |

### 1. Closest and Farthest Hamming Pairs

Finds the minimum and maximum Hamming distances among pairs of signed 16-bit values.

- Input: Array of 32 half-words stored in data memory
- Assembly: [`program1.txt`](assembly_code/program1.txt)
- Machine code: [`machine_code_p1.txt`](machine_code/machine_code_p1.txt)

### 2. Closest and Farthest Arithmetic Pairs

Finds the minimum and maximum absolute arithmetic differences among pairs of signed 16-bit values.

- Input: Array of 32 half-words stored in data memory
- Output: Minimum and maximum differences stored in data memory
- Assembly: [`program2.txt`](assembly_code/program2.txt)
- Machine code: [`machine_code_p2.txt`](machine_code/machine_code_p2.txt)

### 3. 16 × 16-bit Multiplication

Performs signed 16-bit × 16-bit multiplication to produce a 32-bit result, using shift-and-add arithmetic rather than a multiply instruction.

- Input: Two signed 16-bit values
- Output: 32-bit signed product
- Assembly: [`program3.txt`](assembly_code/program3.txt)
- Machine code: [`machine_code_p3.txt`](machine_code/machine_code_p3.txt)

---

## Processor Architecture

![Processor Architecture](images/processor-architecture.png)

| **Component**         | **Specification**                             |
| --------------------- | --------------------------------------------- |
| **Datapath**          | 8-bit, single-cycle                           |
| **Instruction Width** | 9-bit                                         |
| **Data Memory**       | `2^8` bytes (256 bytes)                       |
| **Instruction ROM**   | `2^10` instructions (1024 instructions)       |
| **Register File**     | `2^3` registers (8 general-purpose registers) |

---

## Instruction Set Summary

The processor uses **9-bit fixed-length instructions** in five formats. The full specification, encodings, and worked examples are in [`ISA.md`](ISA.md).

| Type | Format                                               | Instructions               |
| ---- | ---------------------------------------------------- | -------------------------- |
| A    | `opcode[8:6] register[5:4] register[3:2] funct[1:0]` | `and`, `xor`, `add`, `adc` |
| B    | `opcode[8:6] register[5:3] register[2:0]`            | `mov`, `lb`, `sb`, `cmp`   |
| C    | `opcode[8:6] register[5:4] immediate[3:0]`           | `addi`                     |
| D    | `opcode[8:6] funct[5:4] unused[3] register[2:0]`     | `shl`, `rlc`, `shr`, `rrc` |
| E    | `opcode[8:6] type[5] offset[4:0]`                    | `ju`, `bge`, `done`        |

---

## Toolchain

### Assembler

A [custom assembler](assembler/) written in C++ converts assembly source files into 9-bit machine-code files for the instruction ROM. It works in two passes: the first pass records the address of every label, and the second encodes each instruction into its 9-bit machine code.

For `ju` and `bge`, the assembler computes the PC-relative offset from the resolved label addresses (`pc - target` for `ju`, `target - pc` for `bge`). The offset must fit in the 5-bit field (0 to 31). The assembler stops with an error if an offset is out of range, a label is unknown, an instruction is not part of the ISA, or a branch is missing its label. Mnemonics and register names are case-insensitive.

Chains of jumps for long-distance control flow are written manually in the assembly programs. The offset check is what makes the branch-reach limit concrete, since any jump that is too long is rejected.

### Build and Run

Build the assembler with `make`, then assemble a program by giving it a source file and a destination file:

```
cd assembler
make
./assembler ../assembly_code/program1.txt ../machine_code/machine_code_p1.txt
```

The output file contains one 9-bit binary instruction per line, ready to load into the instruction ROM. The assembler prints `DONE` on success. `make clean` removes the built files.

### Simulation

To run a program on the processor in ModelSim/Questa:

1. Assemble the program you want to test (see above).
2. Place the generated machine-code file in the same directory as the SystemVerilog files and the testbench, along with `test0.txt` to `test9.txt`, so ModelSim can see them. All of the `.sv` files must be present.
3. In `ir.sv`, uncomment the `$readmemb` line for that program's machine-code file (`machine_code_p1.txt`, `machine_code_p2.txt`, or `machine_code_p3.txt`) and comment out the other two. The file name is resolved relative to the simulation's working directory, which is why the machine code must sit with the other files.
4. Compile all of the files in `processor_files/` and the testbench for that program, then run the simulation. The testbench loads `test0.txt` to `test9.txt` automatically as the program inputs.

The machine code and the testbench must be for the same program:

| Program | Machine code | Testbench |
|---|---|---|
| 1. Hamming pairs | `machine_code_p1.txt` | `test_bench_program1.sv` |
| 2. Arithmetic pairs | `machine_code_p2.txt` | `test_bench_program2.sv` |
| 3. Multiplication | `machine_code_p3.txt` | `test_bench_program3.sv` |

---

## Hardware Implementation

The processor is implemented in **SystemVerilog** using modular RTL components. `top_level.sv` integrates the datapath, control logic, register file, memory, and program-control components.

| **Module**                                             | **Description**                                                             |
| ------------------------------------------------------ | --------------------------------------------------------------------------- |
| [`top_level.sv`](processor_files/top_level.sv)         | Top-level processor module integrating all datapath and control components  |
| [`alu.sv`](processor_files/alu.sv)                     | Arithmetic and logic operations                                             |
| [`shifter.sv`](processor_files/shifter.sv)             | Shift and rotate operations                                                 |
| [`compare.sv`](processor_files/compare.sv)             | Compares register operands and generates comparison flags                   |
| [`flags.sv`](processor_files/flags.sv)                 | Stores and manages processor status flags                                   |
| [`reg_file.sv`](processor_files/reg_file.sv)           | General-purpose register file                                               |
| [`reg_lut.sv`](processor_files/reg_lut.sv)             | Register lookup / constant register mapping                                 |
| [`pc.sv`](processor_files/pc.sv)                       | Program counter                                                             |
| [`ir.sv`](processor_files/ir.sv)                       | Instruction ROM: 1024 x 9-bit, loaded from a machine-code file with `$readmemb`  |
| [`control.sv`](processor_files/control.sv)             | Instruction decoding and processor control signals                          |
| [`branch_jump.sv`](processor_files/branch_jump.sv)     | Branch and jump address/control logic                                       |
| [`data_memory.sv`](processor_files/data_memory.sv)     | Data memory interface and storage                                           |
| [`alu_src_mux.sv`](processor_files/alu_src_mux.sv)     | Selects ALU input sources                                                   |
| [`c_src_mux.sv`](processor_files/c_src_mux.sv)         | Selects carry/input source                                                  |
| [`data_src_mux.sv`](processor_files/data_src_mux.sv)   | Selects data source for the datapath                                        |
| [`reg_w_src_mux.sv`](processor_files/reg_w_src_mux.sv) | Selects the value written back to the register file                         |

---

## Repository Layout

```
.
├── assembler/        C++ assembler (assembly -> 9-bit machine code)
├── assembly_code/    Assembly source for the three target programs
├── machine_code/     Assembled machine code loaded into instruction ROM
├── processor_files/  SystemVerilog RTL for the processor
├── testbenches/      Processor-level testbenches and program input data (test0-test9)
├── images/           Diagrams and screenshots
├── ISA.md            Full instruction set specification
└── README.md
```

---

## Tools

SystemVerilog, C++, Questa/ModelSim, Intel Quartus, Cyclone IV FPGA.
