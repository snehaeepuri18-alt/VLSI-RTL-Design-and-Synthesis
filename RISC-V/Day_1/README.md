
# RISC-V Training – Day 1
## Introduction to RISC-V Instruction Set Architecture (ISA)

## 1. Introduction

RISC-V (Reduced Instruction Set Computer – Five) is an open-standard Instruction Set Architecture (ISA) based on the Reduced Instruction Set Computer (RISC) design philosophy.

An Instruction Set Architecture defines the set of instructions that a processor can understand and execute. It acts as an interface between software and hardware.

RISC-V provides a flexible architecture that can be used in processor design, embedded systems and hardware development.

## 2. Understanding Computer Architecture

A computer system can be understood through three major layers:

### 2.1 Application Software

Application software consists of programs designed to perform specific tasks for users.

Examples:
- Web browsers
- Microsoft Word
- Microsoft Excel
- Other user applications

### 2.2 System Software

System software acts as an interface between application software and computer hardware.

It includes:

- Operating System (OS)
- Compiler
- Assembler

**Functions of an Operating System:**
- Handles input and output operations.
- Allocates and manages memory.
- Provides low-level system functions.
- Manages hardware resources.

### 2.3 Hardware

Hardware refers to the physical components of a computer system, such as the processor, memory and other electronic components.

### Software-Hardware Interaction

Application programs are translated into machine instructions using system software. These instructions are then executed by the processor.

![Software and Hardware Architecture](06_software_hardware_architecture_screenshot.jpg)

## 3. Program Execution Flow

A program written in a high-level language such as C or C++ cannot be directly understood by the processor. It must be translated into machine instructions.

The conversion process involves the following stages:

1. **C Program:** The programmer writes the application using a high-level programming language.
2. **Compiler:** The compiler translates the source code into assembly language or another intermediate representation.
3. **Assembler:** The assembler converts assembly instructions into machine code.
4. **Machine Language:** The output consists of binary instructions that the processor can understand.
5. **Hardware Execution:** The processor fetches, decodes and executes the instructions.

**Execution Flow:**

C Program → Compiler → Assembly Language → Assembler → Machine Code → Processor

### Role of ISA

The ISA defines the instructions supported by the processor and provides the interface between the software and hardware.

The same application logic may require different machine instructions depending on the target processor architecture, such as ARM or RISC-V.

## 4. RISC-V Instruction Set Architecture

RISC-V consists of a base instruction set along with optional extensions.

The training introduced the following instruction categories:

### 4.1 RV64I – Base Integer Instruction Set

RV64I is the 64-bit base integer instruction set.

It supports:
- Integer arithmetic operations.
- Logical operations.
- Load and store operations.
- Branch instructions.
- Jump instructions.

### 4.2 RV64M – Multiplication Extension

The M extension provides multiplication and division instructions.

Examples:
- MUL – Multiplication.
- DIV – Signed division.
- DIVU – Unsigned division.

### 4.3 RV64F – Single-Precision Floating-Point Extension

This extension supports single-precision floating-point operations.

It is used for calculations involving floating-point numbers.

### 4.4 RV64D – Double-Precision Floating-Point Extension

This extension supports double-precision floating-point operations.

It provides higher precision for floating-point calculations.

### 4.5 Pseudo Instructions

Pseudo instructions are convenient assembly-language instructions that are translated by the assembler into actual RISC-V instructions.

Examples:
- `mv`
- `li`
- `ret`

## 5. Data Representation in RISC-V

Computers represent information using binary digits, which have two possible values: 0 and 1.

### 5.1 Data Sizes

| Data Size | Representation |
|---|---|
| 8 bits | Byte |
| 32 bits | Word |
| 64 bits | Doubleword |

A 64-bit value consists of 64 binary digits.

### 5.2 Most Significant Bit and Least Significant Bit

- **MSB (Most Significant Bit):** The bit with the highest positional value.
- **LSB (Least Significant Bit):** The bit with the lowest positional value.

### 5.3 Integer Representation

For a 64-bit unsigned integer, the representable range is:

0 to (2^64 - 1)

Signed integers commonly use two's complement representation.

In two's complement representation:
- Positive numbers have a sign bit of 0.
- Negative numbers have a sign bit of 1.

### 5.4 Arithmetic Operations

The training covered the basic arithmetic operation categories:

**Integer Operations**
- Integer addition.
- Integer multiplication.
- Integer division.

**Floating-Point Operations**
- Floating-point addition.
- Floating-point multiplication.
- Floating-point division.

![Binary Data Representation](07_data_representation_screenshot.jpg)

## 6. Application Binary Interface (ABI)

The Application Binary Interface (ABI) defines the conventions used by compiled programs to interact with each other and with the execution environment.

It specifies:

- Register usage.
- Function calling conventions.
- Function arguments and return values.
- Memory organization.
- Stack pointer usage.

### Registers and Stack Pointer

Registers are small, high-speed storage locations inside the processor used to hold data and intermediate results.

The stack is a memory region used during function calls and local data storage.

The stack pointer (SP) is a register that keeps track of the current stack position.

The ABI ensures that different software components follow compatible conventions.

## 7. Practical Implementation – Sum of Numbers

A C program was written to calculate the sum of natural numbers from 1 to N.

### 7.1 C Program

```c
#include <stdio.h>

int main()
{
    int i, sum = 0, n = 5;

    for (i = 1; i <= n; ++i)
    {
        sum += i;
    }

    printf("Sum of numbers from 1 to %d is %d", n, sum);

    return 0;
}
```

### 7.2 Explanation

- `#include <stdio.h>` includes the standard input/output library.
- `sum = 0` initializes the sum variable.
- `n = 5` specifies the upper limit.
- The `for` loop iterates from 1 to 5.
- `sum += i` adds each number to the accumulated sum.
- `printf()` displays the final result.

### 7.3 Expected Output

```text
Sum of numbers from 1 to 5 is 15
```

The program demonstrates a basic integer addition operation using a loop.

## 8. RISC-V Cross-Compilation

A cross-compiler is a compiler that runs on one system but generates executable code for a different target architecture.

In this training, the RISC-V GCC cross-compiler was used to compile the C program for a RISC-V target.

### 8.1 Target Architecture

The compilation used the following architecture options:

- Architecture: RV64I
- ABI: LP64

The `-march` option specifies the target instruction-set architecture.

The `-mabi` option specifies the application binary interface.

### 8.2 Compilation Using -O1

The `-O1` optimization option enables basic compiler optimizations.

Example command:

```bash
riscv64-unknown-elf-gcc -O1 -march=rv64i -mabi=lp64 -o sum1ton_O1.elf sum1ton.c
```

### 8.3 Compilation Using -Ofast

The `-Ofast` option enables more aggressive optimizations than the standard optimization levels. It may also relax certain strict language-standard requirements.

Example command:

```bash
riscv64-unknown-elf-gcc -Ofast -march=rv64i -mabi=lp64 -o sum1ton_Ofast.elf sum1ton.c
```

### 8.4 Comparison of Optimization Levels

| Feature | -O1 | -Ofast |
|---|---|---|
| Optimization | Basic | Aggressive |
| Main purpose | Improve performance | Apply more aggressive optimizations |
| Code generation | Optimized | More aggressively optimized |

The generated instructions may differ depending on the optimization level and compiler implementation.

## 9. Examining Assembly Instructions Using objdump

After compilation, the generated executable can be examined to understand how the C program is translated into RISC-V assembly instructions.

GNU `objdump` is a utility used to inspect object files and executable files.

### Command for -O1

```bash
riscv64-unknown-elf-objdump -d sum1ton_O1.elf
```

### Command for -Ofast

```bash
riscv64-unknown-elf-objdump -d sum1ton_Ofast.elf
```

The `-d` option disassembles executable sections and displays the corresponding assembly instructions.

This practical exercise helps understand the relationship between high-level C statements and low-level processor instructions.

## 10. Execution Using Spike Simulator

Spike is a RISC-V instruction set simulator used to execute RISC-V programs in a simulated environment.

Example command:

```bash
spike pk sum1ton_O1.elf
```

Here:
- `spike` starts the RISC-V simulator.
- `pk` refers to the proxy kernel.
- `sum1ton_O1.elf` is the compiled executable.

The expected program output is:

```text
Sum of numbers from 1 to 5 is 15
```

The same approach can be used to test another compatible compiled executable.

## 11. RISC-V Processor Hardware Implementation

The training also introduced the relationship between the RISC-V architecture and its hardware implementation.

The general hardware implementation flow consists of:

1. **Instruction Set Architecture (ISA):** Defines the instructions supported by the processor.
2. **RTL Design:** Describes the digital hardware using a Hardware Description Language.
3. **RTL Synthesis:** Converts the RTL description into a gate-level netlist.
4. **Gate-Level Netlist:** Represents the synthesized digital circuit using logic cells.
5. **Physical Design:** Implements the circuit using placement and routing.
6. **Final Layout:** Represents the physical implementation of the chip.

### PICORV32 Processor

PICORV32 was introduced as an example of a RISC-V processor core.

The training material illustrated:
- RISC-V architecture.
- RTL implementation.
- Synthesized netlist.
- Physical design layout using Qflow.

![RISC-V RTL and Physical Design Illustration](05_riscv_compilation_and_layout_screenshot.jpg)

## 12. Tools and Technologies Covered

| Tool / Technology | Purpose |
|---|---|
| RISC-V ISA | Defines processor instructions |
| C Programming | Writing application programs |
| RISC-V GCC | Cross-compilation |
| Assembly Language | Understanding processor instructions |
| GNU objdump | Disassembling compiled programs |
| Spike | RISC-V instruction set simulation |
| PICORV32 | Example RISC-V processor core |
| RTL | Hardware description |
| Qflow | Digital physical design flow |

## 13. Learning Outcomes

After completing Day 1, the following concepts were covered:

1. Understanding the fundamentals of RISC-V Instruction Set Architecture.
2. Understanding the relationship between application software, system software and hardware.
3. Learning the program compilation and execution flow.
4. Understanding RV64I, RV64M, RV64F and RV64D extensions.
5. Understanding pseudo instructions.
6. Learning binary data representation, including byte, word and doubleword.
7. Understanding MSB, LSB and two's complement representation.
8. Understanding ABI, registers and stack pointer.
9. Writing a C program to calculate the sum of numbers from 1 to N.
10. Compiling a C program using the RISC-V GCC cross-compiler.
11. Comparing compiler optimization options such as -O1 and -Ofast.
12. Examining generated assembly instructions using objdump.
13. Understanding the basic RISC-V hardware implementation flow.

## Conclusion

Day 1 introduced the fundamentals of RISC-V architecture, instruction sets, data representation and software-hardware interaction.

The practical implementation of a C program demonstrated the process of cross-compilation, compiler optimization and assembly-code inspection.

The session also provided an introduction to RISC-V processor hardware implementation through RTL design, synthesis and physical design concepts.

These topics establish the foundation for further exploration of RISC-V architecture and processor design.
