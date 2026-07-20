# 8-bit Arithmetic Logic Unit (ALU) using Verilog

## Student Information

- Name: Ashutosh Kumar Sah
- Roll No.:079BEI09



## Project Overview

This project implements an **8-bit Arithmetic Logic Unit (ALU)** in **Verilog HDL**. The ALU is one of the fundamental building blocks of digital systems and is responsible for performing arithmetic and logical operations on binary data. This design demonstrates the implementation, simulation, and verification of an ALU suitable for FPGA-based digital systems.

---

## Project Files

| File | Description |
|------|-------------|
| `ALU.v` | Main Verilog module implementing the 8-bit ALU |
| `alu_tb.v` | Testbench used to verify all ALU operations |
| `eight_bit_tb.vcd` | Simulation waveform file generated during testing |

---

## ALU Operations

The ALU supports the following operations based on the 3-bit selection input (`sel`).

| `sel` | Operation | Description |
|:----:|-----------|-------------|
| `000` | Addition | `a + b` |
| `001` | Subtraction | `a - b` |
| `010` | Bitwise AND | `a & b` |
| `011` | Bitwise OR | `a \| b` |
| `100` | Bitwise XOR | `a ^ b` |
| `101` | Bitwise NOT | `~a` |
| `110` | Left Shift | `a << 1` |
| `111` | Right Shift | `b >> 1` |

---

## Testbench

The `alu_tb.v` module verifies the functionality of the ALU by applying different input combinations and checking the generated outputs.

### Features

- Tests all 8 ALU operations
- Displays inputs and outputs during simulation
- Generates a **VCD (Value Change Dump)** waveform file
- Each test case runs for **100 ns**

---

## Test Cases

| Operation | Inputs |
|-----------|--------|
| Addition | `0xFF + 0xF0` |
| Subtraction | `0x0A - 0xF0` |
| AND | `0x8D & 0xF0` |
| OR | `0x3E \| 0xF0` |
| XOR | `0x3E ^ 0xF0` |
| NOT | `~0x3E` |
| Left Shift | `0x3E << 1` |
| Right Shift | `0xF0 >> 1` |

---

## Simulation

Compile and simulate using **Icarus Verilog**:

```bash
iverilog -o alu_sim ALU.v alu_tb.v
vvp alu_sim
```

Open the generated waveform using **GTKWave**:

```bash
gtkwave eight_bit_tb.vcd
```

---

## Expected Output

The simulation verifies that each arithmetic and logical operation produces the correct result. The generated VCD file can be viewed in GTKWave for waveform analysis and debugging.

---

## Applications

- FPGA Design
- Digital Logic Design
- Processor Datapath
- Embedded Systems
- Computer Architecture
- Verilog HDL Learning

---

## Conclusion

This project demonstrates the design and verification of an **8-bit Arithmetic Logic Unit (ALU)** using Verilog HDL. Through modular design, comprehensive testbench development, and simulation-based verification, the project provides a practical understanding of fundamental digital design concepts used in FPGA and processor development.



**Bishesh Paudel**  
**Roll No.:** 079BEI016
