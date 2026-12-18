# 4-bit arithmetic logic unit

**[Launch live demo ↗](https://ravishankarjha1.github.io/Digital-Logic-ALU/)** — Flip eight switches and trace each bit through the adder, logic gates and output multiplexers.

We built a 4-bit ALU on a digital trainer using adder ICs, XOR gates and 2:1 multiplexers. Eight input switches set two four-bit operands. One shared mode switch selects which bank of results reaches the four output lines.

![Digital logic trainer with the wired ALU and seven-segment displays](docs/images/alu.jpg)

## Follow the signal

![Two four-bit inputs feed arithmetic and logic paths. A shared switch selects the output through four 2:1 multiplexers.](docs/architecture.svg)

The arithmetic and logic paths evaluate the same inputs in parallel. Each output bit has a 2:1 selector. All four selectors share the mode switch, so the output changes as one word. The mode switch selects a path. The operation within that path is a separate choice.

## Try the same switch settings

Set A to `1001` and B to `0011`, reading the most significant bit first. Keep the eight inputs fixed and compare the outputs.

![Nine plus three yields twelve, nine minus three yields six, AND yields one and OR yields eleven.](docs/examples.svg)

## Subtraction with the same adder

Each bit of B passes through XOR with the subtraction control. With SUB low, B passes through unchanged and the first carry input is zero. With SUB high, the gates invert B and the first carry input supplies the extra one for two’s complement.

![Four adder stages computing 1001 plus 1100 plus one. The low four output bits are 0110.](docs/subtract.svg)

Read the example from right to left. At bit 0, 1 + 0 + 1 produces a zero and carries one into bit 1. At bit 3, the final carry falls outside the four-bit result. The output is `0110` (6).

## Bench test vectors

| A | B | Operation | Four-bit output | What it checks |
| --- | --- | --- | --- | --- |
| 1111 | 0001 | ADD | 0000 | Carry propagates across all four bits |
| 0000 | 0001 | SUB | 1111 | Negative one in two’s complement |
| 0101 | 0101 | SUB | 0000 | Equal operands |
| 1010 | 0101 | AND | 0000 | No shared set bits |
| 1010 | 0101 | OR | 1111 | Every position has one set bit |

These are expected outputs. The diagrams reconstruct the logic from the project description. The carry chain illustrates the arithmetic without specifying the internal design of the adder ICs. Exact part numbers, switch polarities and pin-level wiring are not recorded.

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

Team hardware project · November 2025
