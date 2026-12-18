

# Day 1 – Introduction to RISC-V Architecture and Implementation

## 1. Introduction to RISC-V

RISC-V is an open-standard Instruction Set Architecture (ISA) based on Reduced Instruction Set Computer (RISC) principles. It defines the set of instructions that a processor can understand and execute.

RISC-V was developed to provide a simple, modular, and extensible instruction set architecture that can be used in different types of computing systems, ranging from embedded devices to high-performance processors.

Unlike proprietary architectures, RISC-V is open and allows researchers, students, and hardware designers to study, modify, and implement processor designs.

### Key Features of RISC-V

- **Open Standard:** RISC-V is freely available for implementation and development.
- **Modular Architecture:** It consists of a base instruction set and optional extensions.
- **Simple Instruction Set:** It follows RISC principles to simplify processor design.
- **Extensibility:** Additional instruction extensions can be incorporated according to application requirements.
- **Multiple Implementations:** It supports different processor designs and applications.
- **VLSI Applications:** It can be used for processor design, RTL development, synthesis, and physical implementation.

## 2. Understanding Software and Hardware Architecture

A computer system consists of two major components: software and hardware. Both components work together to execute a program.

### Software

Software refers to the programs and instructions that control the operation of a computer system.

The software development flow generally includes:

- **Application Program:** The program written by the user, usually in a high-level language such as C.
- **Compiler:** Converts the high-level program into instructions suitable for the target architecture.
- **Assembler:** Converts assembly instructions into machine code.
- **Linker:** Combines object files and libraries to generate an executable program.

### Hardware

Hardware refers to the physical components of a computer system.

The major hardware components include:

- **Processor:** Executes instructions.
- **Registers:** Store temporary data and intermediate results.
- **Memory:** Stores program instructions and data.
- **Input/Output Devices:** Enable communication between the computer and external devices.

### Software-Hardware Interaction

The software communicates with the hardware through machine instructions. The processor fetches instructions from memory, decodes them, and executes the required operations.

The general execution flow is:

1. The programmer writes a program in a high-level language.
2. The compiler translates the program into target instructions.
3. The assembler and linker generate an executable file.
4. The processor fetches instructions from memory.
5. The instructions are decoded and executed.
6. The results are stored in registers or memory.

![Software and Hardware Architecture](riscv-2.png)

## 3. RISC-V Instruction Set Architecture

An Instruction Set Architecture defines the instructions, registers, data types, and operations supported by a processor.

RISC-V follows a modular approach in which a base instruction set can be extended with additional instruction sets.

### Important RISC-V Extensions

| Extension | Description |
|---|---|
| RV64I | 64-bit base integer instruction set |
| RV64M | Integer multiplication and division instructions |
| RV64F | Single-precision floating-point instructions |
| RV64D | Double-precision floating-point instructions |

### Base Instruction Set

The RV64I base instruction set provides fundamental operations such as:

- Arithmetic operations.
- Logical operations.
- Data transfer instructions.
- Branch instructions.
- Jump instructions.
- Memory access instructions.

### Pseudo-Instructions

Pseudo-instructions are simplified assembly instructions provided by the assembler to make programming easier.

They are not necessarily separate hardware instructions. Instead, the assembler translates them into one or more actual RISC-V instructions.

Understanding the instruction set is important because it helps in understanding how high-level programs are converted into processor-executable instructions.

## 4. Binary Representation and Data Types

Computers represent information using the binary number system, which consists of only two digits: 0 and 1.

Each binary digit is called a bit. Multiple bits are grouped together to represent numbers, characters, and other types of data.

### Common Data Sizes

| Data Type | Size |
|---|---:|
| Bit | 1 bit |
| Byte | 8 bits |
| Halfword | 16 bits |
| Word | 32 bits |
| Doubleword | 64 bits |

In a 64-bit RISC-V architecture, general-purpose registers are 64 bits wide.

### Most Significant Bit (MSB)

The Most Significant Bit is the leftmost bit in a binary representation. It has the highest positional value.

### Least Significant Bit (LSB)

The Least Significant Bit is the rightmost bit in a binary representation. It has the lowest positional value.

### Two's Complement Representation

Two's complement is commonly used to represent signed integers in digital systems.

The negative representation of a binary number is obtained by:

1. Inverting all the bits.
2. Adding 1 to the resulting binary number.

This representation allows processors to perform signed addition and subtraction using common arithmetic hardware.

![Binary Representation](riscv-3.png)

## 5. Application Binary Interface (ABI)

The Application Binary Interface (ABI) defines the rules that allow compiled programs and different software components to interact with one another.

It specifies how data is exchanged between functions and how processor resources are used.

### Main Components of ABI

- **Register Usage:** Defines the purpose and usage of processor registers.
- **Calling Convention:** Specifies how functions are called.
- **Argument Passing:** Defines how function arguments are passed.
- **Return Values:** Specifies how function results are returned.
- **Stack Management:** Defines how the stack is used during function execution.
- **Data Representation:** Specifies the layout and representation of data.

### Importance of ABI

The ABI ensures compatibility between compiled programs, libraries, and the target processor architecture.

For example, the `lp64` ABI used in a typical RV64 Linux-style environment specifies 64-bit long integers and pointers, with 32-bit integers.

## 6. C Program – Sum of First N Natural Numbers

A C program was used to calculate the sum of the first N natural numbers.

This practical exercise helped understand how a high-level C program can be compiled for a RISC-V target architecture.

### C Program

```c
#include <stdio.h>

int main()
{
    int n = 5;
    int sum = 0;

    for (int i = 1; i <= n; i++)
    {
        sum = sum + i;
    }

    printf("Sum = %d\n", sum);

    return 0;
}
```

### Program Explanation

- `#include <stdio.h>` includes the standard input/output library.
- `int n = 5;` initializes the number of natural numbers.
- `int sum = 0;` initializes the sum variable.
- The `for` loop iterates from 1 to 5.
- In each iteration, the current value of `i` is added to `sum`.
- `printf()` displays the calculated result.
- `return 0;` indicates successful program termination.

### Expected Output

For `n = 5`:

1 + 2 + 3 + 4 + 5 = 15

Therefore, the output is:

```text
Sum = 15
```

![C Program Output](output_of_sum1ton.png)

## 7. RISC-V Cross Compilation

Cross compilation is the process of compiling a program on one computer system to generate executable code for a different target architecture.

In this session, the RISC-V GCC cross-compiler was used to compile the C program for a RISC-V target.

### RISC-V Cross-Compiler

The compiler used was:

`riscv64-unknown-elf-gcc`

It is a GCC-based cross-compiler that generates code for the RISC-V architecture.

### Compilation Command Using -O1

```bash
riscv64-unknown-elf-gcc -march=rv64i -mabi=lp64 -O1 sum1ton.c -o sum1ton_O1.elf
```

### Explanation of Compiler Options

| Option | Description |
|---|---|
| `riscv64-unknown-elf-gcc` | RISC-V GCC cross-compiler |
| `-march=rv64i` | Specifies the target instruction set architecture |
| `-mabi=lp64` | Specifies the LP64 application binary interface |
| `-O1` | Enables basic compiler optimizations |
| `sum1ton.c` | Input C source file |
| `-o` | Specifies the output file name |
| `sum1ton_O1.elf` | Generated executable file |

### Compilation Using -O1

The `-O1` optimization level enables basic compiler optimizations to improve program performance and reduce unnecessary operations.

It attempts to improve the generated code without applying the more aggressive optimizations used at higher optimization levels.

The compiler generates a RISC-V executable file after successful compilation.

![RISC-V Compiler O1 Output](main1.png)

### Compilation Using -Ofast

The `-Ofast` optimization level enables more aggressive optimizations than `-O1`.

It enables optimizations that can go beyond strict standard language-compliance requirements, particularly for floating-point operations.

The compilation command is:

```bash
riscv64-unknown-elf-gcc -march=rv64i -mabi=lp64 -Ofast sum1ton.c -o sum1ton_Ofast.elf
```

The generated executable file is:

`sum1ton_Ofast.elf`

![RISC-V Compiler Ofast Output](main2.png)

### Comparison of Optimization Levels

| Optimization Level | Description |
|---|---|
| `-O1` | Performs basic optimizations to improve code efficiency. |
| `-Ofast` | Enables more aggressive optimizations, including options that may relax strict standards compliance. |

Both optimization levels help demonstrate how compiler settings can influence the generated machine code.

The actual differences in the generated code depend on the source program, target architecture, and compiler version.

## 8. Inspecting Generated Machine Code Using Objdump

After compilation, the generated executable can be inspected to understand the machine instructions produced by the compiler.

GNU Objdump is a utility used to examine executable and object files.

### Command for -O1 Executable

```bash
riscv64-unknown-elf-objdump -d sum1ton_O1.elf
```

### Command for -Ofast Executable

```bash
riscv64-unknown-elf-objdump -d sum1ton_Ofast.elf
```

The `-d` option disassembles executable sections and displays the corresponding assembly instructions.

This helps in understanding how high-level C statements are translated into RISC-V instructions.

## 9. RISC-V Program Execution Using Spike

Spike is an instruction set simulator for RISC-V. It allows developers to execute and test RISC-V programs in a simulated environment.

It helps understand processor instruction execution without requiring a physical RISC-V processor.

### Execution Command

For a compatible executable and Spike environment, the program can be executed using:

```bash
spike pk sum1ton_O1.elf
```

Here:

- `spike` starts the RISC-V instruction set simulator.
- `pk` refers to the proxy kernel used in supported simulation setups.
- `sum1ton_O1.elf` is the executable being run.

The execution environment must support the target architecture and ABI used during compilation.

## 10. RISC-V Hardware Implementation

In addition to software compilation and simulation, the session introduced the hardware implementation of a RISC-V processor.

Processor implementation involves converting a hardware design description into a physical layout that can be used for chip fabrication.

### General Hardware Implementation Flow

**1. RTL Design**

Register Transfer Level (RTL) describes the functionality and behavior of digital hardware using a hardware description language such as Verilog or VHDL.

**2. Synthesis**

Synthesis converts the RTL description into a gate-level netlist using logic gates and standard cells.

**3. Netlist Generation**

The netlist represents the logical connections between the cells in the synthesized design.

**4. Physical Design**

Physical design involves preparing the synthesized netlist for implementation. The major stages include:

- Floorplanning.
- Power planning.
- Placement.
- Clock Tree Synthesis (CTS).
- Routing.

**5. Layout Generation**

The final physical layout represents the geometrical arrangement and interconnections of the design.

### PICORV32 RISC-V Processor

PICORV32 is an open-source RISC-V processor core that can be used to study processor architecture and hardware implementation.

Studying its RTL and implementation flow provides an introduction to how a RISC-V processor can progress from a logical hardware description towards physical layout generation.

![RISC-V Implementation and Layout](riscv-1.png)

## 11. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| RISC-V GCC | Cross-compilation of C programs |
| Spike | RISC-V instruction set simulation |
| GNU Objdump | Disassembly of executable files |
| PICORV32 | Open-source RISC-V processor core |
| RTL | Hardware design description |
| Synthesis Tools | Conversion of RTL into a gate-level netlist |
| Qflow | Open-source digital design and physical implementation flow |

## 12. Practical Work Performed

The following activities were covered during the Day 1 training session:

1. Studied the fundamentals and features of the RISC-V Instruction Set Architecture.
2. Understood the interaction between software and hardware.
3. Learned about RISC-V instruction extensions.
4. Studied binary representation, data sizes, MSB, and LSB.
5. Understood the role of the Application Binary Interface.
6. Wrote a C program to calculate the sum of the first N natural numbers.
7. Used the RISC-V GCC cross-compiler to compile the program.
8. Explored different compiler optimization levels, including `-O1` and `-Ofast`.
9. Studied the generated executable and assembly instructions using GNU Objdump.
10. Learned about RISC-V program execution using the Spike simulator.
11. Explored the basic hardware implementation flow of a RISC-V processor.

## 13. Learning Outcomes

After completing Day 1, I gained an understanding of the following concepts:

- Fundamentals of RISC-V architecture and its modular instruction set.
- Differences between software and hardware components.
- Binary data representation in digital systems.
- The significance of MSB, LSB, and two's complement representation.
- The purpose of the Application Binary Interface.
- Compilation of C programs for a RISC-V target architecture.
- The role of cross-compilers in processor development.
- The effect of compiler optimization levels on generated code.
- Inspection of machine instructions using GNU Objdump.
- Execution of RISC-V programs using the Spike simulator.
- The basic stages involved in RTL synthesis and physical implementation.

## 14. Conclusion

Day 1 provided a foundation in RISC-V architecture, instruction sets, binary representation, and software-hardware interaction.

The practical exercises involving C programming and RISC-V cross-compilation helped demonstrate how high-level programs are translated into machine instructions for a target processor architecture.

Exploring different compiler optimization levels, examining generated executable files, and understanding instruction set simulation provided further insight into the software execution flow.

The introduction to PICORV32 and the hardware implementation process also established a foundation for understanding how processor designs progress from RTL descriptions through synthesis and physical design.

---

**End of Day 1 – RISC-V Training**

