
# Day 2 – Introduction to ABI and Basic Verification Flow

## 1. Introduction

Day 2 focused on understanding the Application Binary Interface (ABI), RISC-V register organization, memory representation, and instruction formats.

The session explored how a C program interacts with an assembly-language function through the RISC-V calling convention. It also covered how function arguments are passed through registers, how return values are handled, and how assembly instructions perform arithmetic operations.

The major topics covered were:

- Application Programming Interface (API) and Application Binary Interface (ABI).
- Software and hardware interaction.
- RISC-V register organization and XLEN.
- ABI register names and calling conventions.
- Caller-saved and callee-saved registers.
- Little-endian memory organization.
- Load and store instructions.
- RISC-V instruction formats.
- C and assembly language integration.
- Basic program execution and output verification.

## 2. Understanding Interfaces

An interface provides a standard way for two components or systems to communicate with each other.

In computer architecture, interfaces define how different software and hardware components interact.

### 2.1 Application Programming Interface (API)

API stands for Application Programming Interface.

It defines how application programs interact with software libraries and services.

It provides predefined functions and methods that programmers can use without knowing their internal implementation.

### 2.2 Application Binary Interface (ABI)

ABI stands for Application Binary Interface.

It defines the low-level rules that allow compiled programs and system components to interact.

It specifies details such as:

- Register usage.
- Function calling conventions.
- Argument passing.
- Return value handling.
- Data representation.
- Stack management.

### 2.3 Software and Hardware Interface

A computer system can be understood through different layers:

1. Application Program
2. Standard Libraries
3. Operating System
4. Instruction Set Architecture (ISA)
5. Hardware

The API provides an interface between application programs and software libraries.

The ABI defines binary-level conventions used by compiled programs and system components.

The Instruction Set Architecture defines the instructions supported by the processor, while the hardware executes those instructions.

![ABI and Software Hardware Interface](day2_01_abi_interface.png)

## 3. RISC-V Register Organization

RISC-V is a load-store architecture that uses registers for arithmetic and logical operations.

The RISC-V integer register file contains 32 general-purpose registers, numbered from `x0` to `x31`.

### 3.1 Number of Registers

A 5-bit field is used to identify a register.

The total number of possible register combinations is:

2^5 = 32 registers

Therefore, five bits are sufficient to represent all 32 integer registers.

### 3.2 XLEN

XLEN represents the width of the integer registers in a RISC-V architecture.

| Architecture | XLEN | Register Width |
|---|---:|---:|
| RV32 | 32 bits | 32 bits |
| RV64 | 64 bits | 64 bits |

For an RV64 processor, each general-purpose integer register is 64 bits wide.

### 3.3 Register Organization

The 32 integer registers are identified using the names `x0` to `x31`.

Each register has a specific role or convention in the RISC-V architecture.

![RISC-V Register Organization](day2_02_register_organization.png)

## 4. ABI Register Names and Calling Convention

The RISC-V ABI assigns standard names and purposes to the 32 integer registers.

These names make assembly programming easier and establish a common convention for communication between functions.

### 4.1 RISC-V Integer Register Table

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x3 | gp | Global pointer |
| x4 | tp | Thread pointer |
| x5–x7 | t0–t2 | Temporary registers |
| x8 | s0/fp | Saved register / frame pointer |
| x9 | s1 | Saved register |
| x10–x11 | a0–a1 | Function arguments and return values |
| x12–x17 | a2–a7 | Function arguments |
| x18–x27 | s2–s11 | Saved registers |
| x28–x31 | t3–t6 | Temporary registers |

### 4.2 Caller-Saved Registers

Caller-saved registers may be modified by a called function.

If the calling function needs to preserve their original values, it must save them before making the function call.

Examples:

- `ra`
- `t0`–`t6`
- `a0`–`a7`

### 4.3 Callee-Saved Registers

Callee-saved registers must retain their original values after a function returns.

If the called function modifies these registers, it must restore their original values before returning.

Examples:

- `s0`–`s11`

The stack pointer (`sp`) must also be restored to its original value when a function returns.

### 4.4 Important ABI Registers

- `a0`–`a7`: Used for passing function arguments.
- `a0` and `a1`: Also used for returning values.
- `ra`: Stores the return address.
- `sp`: Points to the current stack location.
- `t0`–`t6`: Used as temporary registers.
- `s0`–`s11`: Used for values that must be preserved across function calls.

![RISC-V ABI Register Names and Usage](day2_03_abi_registers.png)

## 5. Data Representation and Memory Organization

In an RV64 architecture, a 64-bit data value can be stored in a general-purpose register.

Since one byte contains 8 bits:

64 bits = 8 bytes

Therefore, a 64-bit value occupies eight consecutive memory locations when stored in memory.

### 5.1 Little-Endian Memory Organization

In little-endian representation, the least significant byte (LSB) of a multi-byte value is stored at the lowest memory address.

The most significant byte (MSB) is stored at the highest memory address.

For example, consider a 64-bit value divided into eight bytes.

- The lowest-addressed memory location stores the least significant byte.
- The following locations store the remaining bytes in increasing significance.
- The highest-addressed location stores the most significant byte.

### 5.2 Loading Data from Memory

A load instruction transfers data from memory into a processor register.

### 5.3 Storing Data into Memory

A store instruction transfers data from a processor register into memory.

## 6. RISC-V Load and Store Instructions

RISC-V follows a load-store architecture.

Arithmetic and logical operations are generally performed using registers, while memory is accessed through dedicated load and store instructions.

### 6.1 Load Doubleword – LD

The `LD` instruction loads a 64-bit value from memory into a destination register.

Example:

```asm
ld x8, 16(x23)
```

Explanation:

- `ld` – Load doubleword instruction.
- `x8` – Destination register.
- `16` – Offset or immediate value.
- `x23` – Base address register.

The effective memory address is calculated as:

Effective Address = Contents of x23 + 16

The 64-bit value stored at that address is loaded into register `x8`.

### 6.2 Store Doubleword – SD

The `SD` instruction stores a 64-bit value from a source register into memory.

Example:

```asm
sd x8, 8(x23)
```

Explanation:

- `sd` – Store doubleword instruction.
- `x8` – Source register containing the data.
- `8` – Offset or immediate value.
- `x23` – Base address register.

The effective address is calculated as:

Effective Address = Contents of x23 + 8

The 64-bit value in register `x8` is stored at the calculated memory address.

## 7. RISC-V Instruction Formats

RISC-V instructions are generally 32 bits wide in the base integer instruction set.

The instruction is divided into different fields that identify the operation, source registers, destination register, and immediate values.

A 5-bit register field can represent 32 registers because:

2^5 = 32

### 7.1 R-Type Instruction

R-type instructions perform register-to-register operations.

Example:

```asm
add x8, x24, x8
```

This instruction adds the contents of registers `x24` and `x8`, and stores the result in `x8`.

The R-type instruction format contains:

| Field | Description |
|---|---|
| funct7 | Additional operation information |
| rs2 | Second source register |
| rs1 | First source register |
| funct3 | Operation information |
| rd | Destination register |
| opcode | Identifies the instruction |

### 7.2 I-Type Instruction

I-type instructions use an immediate value as one of their operands. Load instructions also use the I-type format.

Example:

```asm
ld x8, 16(x23)
```

The instruction contains an immediate field, a source register, a destination register, a function field, and an opcode.

### 7.3 S-Type Instruction

S-type instructions are used for store operations.

Example:

```asm
sd x8, 8(x23)
```

The instruction stores data from a source register into memory.

The S-type format contains:

- Immediate field.
- Source register 1.
- Source register 2.
- Function field.
- Opcode.

The immediate value is divided into two portions in the instruction encoding.

### 7.4 Instruction Format Comparison

| Instruction Format | Main Purpose | Example |
|---|---|---|
| R-Type | Register-to-register operations | `add x8, x24, x8` |
| I-Type | Immediate and load operations | `ld x8, 16(x23)` |
| S-Type | Store operations | `sd x8, 8(x23)` |

## 8. Practical Exercise – C Program Calling an Assembly Function

A practical exercise was performed to understand how a C program can call a function implemented separately in RISC-V assembly language.

The C program calls an external function named `load()`.

The function is implemented in a separate assembly file called `load.s`.

### 8.1 Main C Program

```c
#include <stdio.h>

extern int load(int x, int y);

int main()
{
    int result = 0;
    int count = 9;

    result = load(0x0, count + 1);

    printf("Sum of number from 1 to %d is %d\n", count, result);

    return 0;
}
```

### 8.2 Program Explanation

- `#include <stdio.h>` includes the standard input/output library.
- `extern int load(int x, int y);` declares an external function.
- `result` stores the return value of the assembly function.
- `count` is initialized to 9.
- `load(0x0, count + 1)` calls the external assembly function with two arguments: 0 and 10.
- The returned result is stored in `result`.
- `printf()` displays the calculated sum.

The `extern` declaration informs the compiler that the function is defined separately. The assembly implementation must be linked with the C program to resolve the function call.

### 8.3 Understanding Function Arguments Through ABI

According to the standard RISC-V integer calling convention, the first eight integer arguments are passed using registers `a0` to `a7`.

For the function call:

```c
result = load(0x0, count + 1);
```

The argument values are:

| Argument | Value | ABI Register |
|---|---:|---|
| First argument (`x`) | 0 | a0 (x10) |
| Second argument (`y`) | 10 | a1 (x11) |

The assembly function receives these arguments through the corresponding registers.

After the assembly function completes execution, its return value is placed in `a0`.

The C program then receives the returned value and stores it in `result`.

### 8.4 Assembly Implementation – load.s

The assembly implementation is maintained separately in the file named `load.s`.

It performs the required calculation using RISC-V registers and returns the final result to the calling C program.

The assembly function uses the ABI register convention to receive arguments and return the result.

![RISC-V Assembly Implementation – load.s](day2_04_load_assembly.png)

### 8.5 Main Program After RISC-V Compilation

The main C program was compiled using the RISC-V compiler to generate target executable code.

This step helps understand how the C program is translated into RISC-V instructions and how the external assembly function is integrated during linking.

![RISC-V Compiled Main Program](day2_05_compiled_main.png)

## 9. C Algorithm and Assembly Program Flow

The practical exercise demonstrates how the C program calls an assembly function to calculate the sum of natural numbers.

The C program initializes the input values and calls `load()`. The assembly function performs the calculation and returns the result to the C program.

### 9.1 Algorithm

**Step 1:** Start.

**Step 2:** Initialize `result = 0`.

**Step 3:** Initialize `count = 9`.

**Step 4:** Call the assembly function:

`load(0, count + 1)`

**Step 5:** Pass the arguments through the ABI registers:

- `a0 = 0`
- `a1 = 10`

**Step 6:** In the assembly function, initialize the sum and loop counter.

**Step 7:** Add the current number to the sum.

**Step 8:** Increment the loop counter.

**Step 9:** Check whether all numbers from 0 to 9 have been processed.

**Step 10:** If numbers remain, repeat the addition.

**Step 11:** Store the final sum in `a0` and return to the C program.

**Step 12:** Store the returned value in `result`.

**Step 13:** Display the result using `printf()`.

**Step 14:** Stop.

### 9.2 Flowchart

The following flowchart represents the overall program logic, including the C function call and the assembly calculation.

```mermaid
flowchart TD
    A([Start]) --> B[Initialize result = 0]
    B --> C[Initialize count = 9]
    C --> D[Call load 0, count + 1]
    D --> E[Pass arguments through a0 and a1]
    E --> F[Initialize sum = 0 and counter = 0]
    F --> G[Add counter to sum]
    G --> H[Increment counter]
    H --> I{Counter less than 10?}
    I -->|Yes| G
    I -->|No| J[Place sum in a0]
    J --> K[Return to C program]
    K --> L[Store returned value in result]
    L --> M[Display sum using printf]
    M --> N([Stop])
```

### 9.3 Expected Calculation

The assembly function is intended to calculate the sum of natural numbers from 1 to 9.

The calculation is:

0 + 1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 = 45

Therefore, if the assembly implementation follows this algorithm, the expected output is:

```text
Sum of number from 1 to 9 is 45
```

The result is returned through the `a0` register and displayed by the C program.

## 10. Basic Verification and Execution Flow

The practical exercise demonstrates a basic software-level verification process for a C program interacting with an assembly function.

The main stages are:

1. **C Program Development:** Write the main C program and declare the external assembly function.
2. **Assembly Development:** Implement the required function in `load.s`.
3. **Compilation:** Compile the C and assembly source files for the RISC-V target.
4. **Linking:** Link the generated object files to resolve the external function reference.
5. **Execution:** Execute the generated program in a compatible RISC-V environment.
6. **Output Verification:** Compare the displayed result with the expected sum.

The expected result is 45. Comparing the actual program output with this value helps check whether the function performs the intended calculation.

## 11. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| C Programming | Writing the main application program |
| RISC-V Assembly | Implementing the external function |
| `load.s` | Assembly source file |
| RISC-V GCC | Cross-compilation |
| RISC-V ABI | Defining function calling conventions |
| RISC-V Registers | Storing arguments and intermediate results |
| RISC-V Simulator | Executing compiled RISC-V programs |

## 12. Practical Work and Topics Covered

The following concepts and activities were covered during Day 2:

1. Studied the meaning and importance of interfaces.
2. Understood the difference between API and ABI.
3. Explored the software and hardware interaction layers.
4. Studied RISC-V register organization and XLEN.
5. Learned ABI register names and their purposes.
6. Understood caller-saved and callee-saved registers.
7. Studied little-endian memory organization.
8. Explored load and store instructions.
9. Studied R-type, I-type, and S-type instruction formats.
10. Wrote a C program that calls an external assembly function.
11. Explored the use of `a0` and `a1` for passing function arguments.
12. Studied the algorithm used to calculate the sum of natural numbers.
13. Understood how the assembly function returns its result to the C program.

## 13. Learning Outcomes

After completing Day 2, I gained an understanding of:

- The role of interfaces in software and hardware communication.
- The difference between API and ABI.
- RISC-V register organization and register width.
- ABI register names and calling conventions.
- Caller-saved and callee-saved registers.
- Little-endian memory representation.
- Load and store operations in RISC-V.
- RISC-V instruction encoding and instruction formats.
- Communication between C programs and assembly functions.
- Function argument passing and return value handling.
- Basic program execution and output verification.

## 14. Conclusion

Day 2 provided a deeper understanding of the Application Binary Interface and its role in connecting software with processor architecture.

The study of RISC-V registers, XLEN, memory organization, and instruction formats helped develop an understanding of how data and instructions are represented and processed.

The practical exercise involving a C program and an external assembly function demonstrated how ABI calling conventions are used to pass arguments through registers and return calculated results.

Overall, the session established a foundation for understanding low-level software execution, RISC-V assembly programming, and basic program verification.

---

**End of Day 2 – RISC-V Training**
