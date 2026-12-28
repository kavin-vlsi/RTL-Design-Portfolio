# RTL-Design-Portfolio
A collection of Verilog HDL-based digital design projects focusing on RTL design, combinational logic, sequential circuits, and functional verification using industry-standard design practices.

## Project 1: Half Adder Using Verilog HDL

### Description
A basic digital circuit for adding two 1-bit binary inputs.

### Inputs
- A: 1-bit input
- B: 1-bit input

### Outputs
- Sum = A XOR B
- Carry = A AND B

### Project Files
- half_adder.v
- tb_half_adder.v

### Tools
- Verilog HDL
- Xilinx Vivado (simulation pending)

### Status
Source code and testbench prepared.
Vivado simulation pending.

### Half Adder Truth Table

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

Logic Equations

- Sum = A XOR B
- Carry = A AND B

Learning Outcomes

- Understanding combinational logic.
- Implementing XOR and AND operations.
- Writing Verilog HDL modules.
- Preparing a basic Verilog testbench.

## Logic Diagram

The Half Adder uses:
- XOR gate for Sum.
- AND gate for Carry.

## Expected Simulation Output

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

All four input combinations are covered by the testbench.

Verification Status: Expected outputs documented. Vivado simulation is pending.