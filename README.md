# Half Adder using Verilog

## Aim
To design and simulate a Half Adder using Verilog HDL.

## Theory
A Half Adder is a combinational circuit that adds two single-bit binary numbers.

### Inputs
- A
- B

### Outputs
- Sum (S)
- Carry (C)

### Boolean Equations
Sum = A ^ B
Carry = A & B

## Truth Table

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 |  0  |   0   |
| 0 | 1 |  1  |   0   |
| 1 | 0 |  1  |   0   |
| 1 | 1 |  0  |   1   |

## Files
- half_adder.v
- half_adder_tb.v
- simulation_output.txt

## Software Used
- Xilinx Vivado / ModelSim / Icarus Verilog

## Result
The Half Adder was successfully designed and verified through simulation.