# Single-Cycle RISC-V Processor (RV32I) Using Digital Logic Simulator

## Overview

This project presents the design, implementation, and simulation of a **32-bit Single-Cycle RISC-V Processor** using the [Digital Logic Simulator](https://github.com/hneemann/Digital).

The processor is based on the **RISC-V RV32I instruction set architecture (ISA)** and implements the fundamental components of a single-cycle processor, including the Control Unit, ALU, Register File, Instruction Memory, Data Memory, and Program Counter (PC).

Each instruction is executed within a single clock cycle through the processor's datapath and control logic.

The design was tested using various assembly programs to verify instruction execution and processor functionality.

## Architecture

The processor follows a single-cycle RISC-V architecture consisting of the following major components:

- **Program Counter (PC):** Maintains the address of the current instruction.
- **Instruction Memory:** Stores the instructions to be executed.
- **Control Unit:** Generates control signals based on the instruction opcode and function fields.
- **Register File:** Provides 32 general-purpose 32-bit registers.
- **Arithmetic Logic Unit (ALU):** Performs arithmetic, logical, comparison, and shift operations.
- **Immediate Generator:** Extracts and sign-extends immediate values from instructions.
- **Data Memory:** Handles memory read and write operations.
- **Next PC Logic:** Determines the next instruction address based on sequential execution, branching, and jump operations.

### Processor Architecture

![Single-Cycle RISC-V Processor Architecture](https://github.com/user-attachments/assets/5759f1d1-4b0b-46fd-95f2-586a722ba84f)

## RISC-V Instruction Formats

The processor supports the standard RISC-V instruction formats:

- **R-Type:** Register-to-register operations.
- **I-Type:** Immediate arithmetic, logical, load, and indirect jump operations.
- **S-Type:** Store operations.
- **B-Type:** Conditional branch operations.
- **J-Type:** Unconditional jump operations.

![RISC-V Instruction Formats](https://github.com/user-attachments/assets/3016bb93-3bf9-4e93-b371-1e19e48669f2)

## Supported Instructions

The processor implements the following instruction operations:

| Instruction Type | Supported Instructions |
|---|---|
| R-Type | `add`, `sub`, `and`, `or`, `slt`, `sll`, `sltu`, `xor`, `sra`, `srl` |
| I-Type | `addi`, `andi`, `ori`, `slti`, `sltiu`, `xori`, `srai`, `srli`, `lw`, `jalr` |
| S-Type | `sw` |
| B-Type | `beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu` |
| J-Type | `jal` |
| M Extension | `mul`, `div`, `rem` |

**Note:** The M-extension instructions are additional to the base RV32I instruction set.

## Simulation and Development Tools

The processor was designed and simulated using the following tools:

| Tool | Purpose |
|---|---|
| Digital Logic Simulator | Processor architecture design and simulation |
| Verilog HDL | Hardware description and RTL implementation |
| Python | Custom assembler development |
| EDA Playground | Online Verilog simulation and code access |

### Project Resources

- **Verilog Implementation:** [View on EDA Playground](https://edaplayground.com/x/XeZr)
- **Digital Logic Simulator:** [GitHub Repository](https://github.com/hneemann/Digital)

## Testing and Verification

The processor was tested using multiple assembly programs to evaluate instruction execution, arithmetic operations, memory access, branching, and control-flow functionality.

The following programs were used for testing:

1. **Factorial Calculation** – Tests arithmetic operations and conditional branching.
2. **Sum of N Natural Numbers** – Tests arithmetic instructions, loops, and branching.
3. **Bubble Sort** – Tests memory operations, comparisons, and conditional branching.
4. **Fibonacci Series Generation** – Tests arithmetic operations and sequential program execution.

### Custom Assembler

A custom assembler was developed using Python to convert assembly programs into machine-code hexadecimal instructions.

The generated hexadecimal instructions are loaded into the processor's instruction memory for simulation.

## How to Run the Project

Follow these steps to execute an assembly program using the processor:

**Step 1: Write the Assembly Program**

Create an assembly program using the instructions supported by the processor.

Ensure that the program uses valid instructions and does not contain unsupported pseudo-instructions or directives.

**Step 2: Configure the Assembler**

Open `Assembler.py` and configure the input and output file paths according to your system.

**Step 3: Generate Machine Code**

Run the Python assembler.

The assembler generates an `Output.v` file containing the hexadecimal machine-code instructions.

**Step 4: Load Instructions into Instruction Memory**

Copy the generated hexadecimal instructions into `test.hex`.

The processor's ROM automatically reads the hexadecimal file when a simulation starts.

**Step 5: Run the Simulation**

Open the processor's top module in the Digital Logic Simulator and execute the simulation.

Observe the processor's outputs and verify the execution of the assembly program.

## Repository Contents

| File | Description |
|---|---|
| `Assembler.py` | Custom Python-based assembler |
| `test.hex` | Sample hexadecimal machine-code program |
| `Output.v` | Generated Verilog file containing machine-code instructions |
| `.asm` files | Assembly test programs |

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding the RISC-V Instruction Set Architecture (ISA).
- Designing a 32-bit single-cycle processor datapath.
- Understanding instruction decoding and control signal generation.
- Implementing ALU operations and register-file functionality.
- Understanding instruction execution, branching, and jump mechanisms.
- Developing a custom Python-based assembler.
- Testing processor functionality using assembly-level programs.
- Understanding the interaction between hardware components in a processor architecture.

## Project Objective

The primary objective of this project was to understand the internal working of a RISC-V processor, from instruction decoding to execution, by designing and simulating a complete single-cycle processor architecture.