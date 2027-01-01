# TL-Verilog Practice Repository

## Introduction

This repository contains my practice programs implemented using **TL-Verilog (Transaction-Level Verilog)** in the Makerchip platform. These experiments cover basic digital logic, combinational circuits, sequential circuits, and pipelining concepts.

---

## Experiment 1: Basic Logic Gates – NOT Gate

### Objective
To understand the basic syntax of TL-Verilog and implement a NOT gate using a simple inverter circuit.

### TL-Verilog Code

```verilog
\m5_TLV_version 1d: tl-x.org
\m5

\SV
   m5_makerchip_module
\TLV
   /inv_mine
   $in = 1;
   $out = !$in;
   // /inv
   //    $out = !$in;
   // /and
   //    $out = $a && $b;
   // /nand
   //    $out = !($a && $b);
   // /or
   //    $out = $a || $b;
   // /nor
   //    $out = !($a || $b);
   // /xor
   //    $out = $a ^ $b;
   // /xnor
   //    $out = !($a ^ $b);
   *passed = *cyc_cnt > 10;
   *failed = 1'b0;
\SV
   endmodule
```

### Simulation Screenshot

![Logic Gates](Screenshot(128).png)

---

## Experiment 2: Binary Addition

### Objective
To implement binary addition using TL-Verilog and observe the addition of two input values.

### TL-Verilog Code

```verilog
\m5_TLV_version 1d: tl-x.org
\m5
\SV
   m5_makerchip_module
\TLV
   $in1[2:0] = *cyc_cnt[2:0];
   $in2[2:0] = 5;
   $out[4:0] = $in1 + $in2;
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

### Simulation Screenshot

![Binary Addition](Screenshot(130).png)

---

## Experiment 3: Combinational Logic Circuits

### Objective
To implement and understand different combinational logic circuits, including half adders, full adders, multiplexers, and constant assignments using TL-Verilog.

### TL-Verilog Code

```verilog
\m5_TLV_version 1d: tl-x.org
\m5
\SV
   m5_makerchip_module
\TLV
   /halfadder
      $sum = $a ^ $b;
      $carry = $a & $b;

   /fulladder
      $sum = $a ^ $b ^ $c;
      $carry = ($a & $b) || ($b & $c) || ($c & $a);

   /mux
      $out = $sel ? $b : $a;

   /side_mux
      $out[7:0] =
         $sel[0]
            ? $a[7:0] :
         $sel[1]
            ? $b[7:0] :
               $default[7:0];

   /constants
      $eight[15:0] = 16'd0;
      $five[7:0] = 7'b101;
      $nine[31:0] = 9;
      $one[7:0] = '1;

   *passed = *cyc_cnt > 10;
   *failed = 1'b0;
\SV
   endmodule
```

### Simulation Screenshot

![Combinational Logic Circuits](Screenshot(140).png)

---

## Experiment 4: Sequential Circuits and Pipelining

### Objective
To understand sequential logic and pipelining concepts in TL-Verilog using previous-cycle references, D flip-flops, counters, and Fibonacci sequence generation.

### TL-Verilog Code

```verilog
\m5_TLV_version 1d: tl-x.org
\m5
\SV
   m5_makerchip_module
\TLV
   $a = 5;
   $out = >>1$a;

   /dff
      $reset = *reset;
      $q = $reset ? 1'b0 : >>1$d;

   /counter
      $b = 1;
      $sum[2:0] = ($sel == 1) ? (>>1$sum + >>1$b) : ($sel == 0) ? (>>1$sum - >>1$b) : 0;

   /fib
      $num[31:0] = $reset ? 32'd1 : (>>1$num + >>2$num);

   *passed = *cyc_cnt > 40;
   *failed = 1'b0;
\SV
   endmodule
```

### Simulation Screenshot

![Sequential Circuits and Pipelining](Screenshot(133).png)

---
---

## Experiment 5: Pipelined Binary Addition

### Objective

To understand pipelining in TL-Verilog by implementing binary addition using multiple pipeline stages and observing the results with and without a valid signal.

### TL-Verilog Code

```verilog
|stage1
   @1
      $a[7:0] = 1;
      $b[7:0] = 2;

   @2
      $sum[8:0] = $a + $b;

|pipe
   @1
      $a[7:0] = 1;
      $b[7:0] = 2;
      $valid = 1;

   ?$valid
      @2
         $sum[8:0] = $a + $b;

// Assert these to end simulation.
*passed = *cyc_cnt > 40;
*failed = 1'b0;
```

### Simulation Screenshot

![Pipelined Binary Addition](Screenshot(135).png)

# Assignment 1: Student-ID-Based Pipelined Arithmetic Using TL-Verilog

## Objective

To design and simulate a personalized pipelined arithmetic circuit using TL-Verilog (Makerchip), based on the rules determined by the student ID.

## 1. Student ID and Operand Calculation

**Student ID: 10431**

The five-digit student ID determines the operands, arithmetic operation, pipeline depth, and valid-control condition.

| Parameter | Calculation | Value |
|---|---|---|
| A | First two digits | 10 |
| B | Middle digit | 4 |
| C | Last two digits | 31 |
| D | Sum of all digits | 9 |

Therefore:

- A = 10
- B = 4
- C = 31
- D = 9

## 2. Arithmetic Operation

The last digit of the student ID is 1.

According to the assignment rules, digits 0 and 1 correspond to:

**Y = (A + B) × C**

Substituting the values:

Y = (10 + 4) × 31

Y = 14 × 31

**Y = 434**

## 3. Pipeline Depth

The second-last digit of the student ID is 3.

According to the assignment rules, digits 3, 4, and 5 correspond to a three-stage pipeline.

Therefore, the design uses **3 pipeline stages**.

| Stage | Operation |
|---|---|
| Stage 1 | Load input operands A, B, and C |
| Stage 2 | Calculate A + B |
| Stage 3 | Multiply the sum by C and produce Y |

## 4. Valid-Control Condition

The first digit of the student ID is 1.

According to the assignment rules, digits 0, 1, and 2 correspond to accepting inputs every clock cycle.

Therefore, the design accepts a new input every clock cycle, and the valid signal must propagate through all three pipeline stages.

## 5. TL-Verilog Implementation

```verilog
\m5_TLV_version 1d: tl-x.org
\m5

\SV
   m5_makerchip_module
\TLV

|pipe
   @1
      $a[7:0] = 8'd10;
      $b[7:0] = 8'd4;
      $c[7:0] = 8'd31;
      $valid1 = 1'b1;

   @2
      $sum[8:0] = $a + $b;
      $valid2 = $valid1;

   @3
      $y[13:0] = $sum * $c;
      $valid_out = $valid2;

*passed = *cyc_cnt > 40;
*failed = 1'b0;

\SV
   endmodule
```

## 6. Expected Output Calculation

The assigned arithmetic operation is:

Y = (A + B) × C

Substituting the operand values:

Y = (10 + 4) × 31

Y = 14 × 31

**Y = 434**

Therefore, the expected output is **434**.

## 7. Simulation Screenshot

The following screenshot shows the TL-Verilog implementation and simulation result in Makerchip.

![Assignment 1 - Student-ID-Based Pipelined Arithmetic](images/assignment-1.png)

## 8. Conclusion

The student-ID-based pipelined arithmetic circuit was designed using TL-Verilog. The design uses three pipeline stages to perform addition followed by multiplication. The valid-control condition allows new inputs to be accepted every clock cycle. The expected arithmetic output is 434.

## Conclusion

Through these experiments, I gained practical experience with TL-Verilog and Makerchip. I explored basic logic operations, binary addition, combinational circuits, sequential logic, and pipelining concepts.
