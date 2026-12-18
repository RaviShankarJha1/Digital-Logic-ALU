# Digital logic ALU

We built an arithmetic logic unit on a digital trainer using full adders, logic gates and multiplexers. Switches select the operation, and the multiplexers route the selected result to the output.

![The wired digital logic trainer with seven-segment displays](docs/images/alu.jpg)

## How the circuit works

```mermaid
flowchart LR
    A[Operand A] --> ADD[Full adders]
    B[Operand B] --> XOR[XOR gates]
    XOR --> ADD
    A --> LOG[AND, OR, NOT]
    B --> LOG
    ADD --> MUX[Multiplexers]
    LOG --> MUX
    SW[Switches] --> MUX
    SW --> XOR
    MUX --> OUT[Selected result]
```

The arithmetic path reuses the adder for subtraction. XOR gates pass B unchanged for addition and invert it for subtraction. In two’s complement arithmetic, adding one to the inverted operand gives the negative of B. The logic path computes bitwise results independently of the adder.

## Truth-table checks

We tested the circuit against truth tables. The tables below give expected values for checking an individual bit. They describe the operations independently of the physical switch positions.

| A | B | AND | OR | NOT A |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 |

| A | B at adder input | Carry in | Sum | Carry out |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

This was a team hardware project completed in November 2025. The diagram shows functional blocks. It does not specify the IC pinout or bus width.
