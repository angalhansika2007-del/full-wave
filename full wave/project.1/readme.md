 1-to-4 Demultiplexer in Verilog

Description
A 1-to-4 Demultiplexer routes one input signal to one of four outputs based on a 2-bit select line.

 Truth Table

| SEL | Active Output |
|-----|---------------|
| 00  | DOUT[0]       |
| 01  | DOUT[1]       |
| 10  | DOUT[2]       |
| 11  | DOUT[3]       |

Files

- `demux1to4.v` – Verilog design
- `demux1to4_tb.v` – Testbench
 Simulation

Compile and simulate using Icarus Verilog:

```bash
iverilog -o demux demux1to4.v demux1to4_tb.v
vvp demux
```
Author
S.Akshitha