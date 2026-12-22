# 28-bit custom CPU in Logisim

A 28-bit microprogrammed processor built from gates, registers and multiplexers in [Logisim](http://www.cburch.com/logisim/) 2.7.1. It has fourteen instructions, its own ALU, and a hardware Booth multiplier that returns the full 56-bit signed product.

![Logisim](https://img.shields.io/badge/Logisim-2.7.1-2e7d32)
![Word size](https://img.shields.io/badge/word-28--bit-1565c0)
![Instructions](https://img.shields.io/badge/instructions-14-6a1b9a)
![Control unit](https://img.shields.io/badge/control-microprogrammed-ef6c00)
[![License: MIT](https://img.shields.io/badge/license-MIT-455a64)](LICENSE)

![CPU datapath in Logisim](docs/images/cpu-datapath.png)

We built this as our computer architecture project for CSE 2114 at Khulna University of Engineering & Technology (KUET). You can step the clock one tick at a time and watch every register, bus and control signal change, which is most of the fun.

## Contents

- [Features](#features)
- [Specifications](#specifications)
- [How it fits together](#how-it-fits-together)
- [Instruction set](#instruction-set)
- [Control unit](#control-unit)
- [ALU](#alu)
- [Booth multiplier](#booth-multiplier)
- [Running it](#running-it)
- [Test programs](#test-programs)
- [Repository layout](#repository-layout)
- [Limitations and ideas](#limitations-and-ideas)
- [Team](#team)
- [License](#license)

## Features

- 28-bit datapath with a single accumulator, and one memory shared by program and data
- Microprogrammed control: every instruction is a short run of bytes in a 64 x 8-bit ROM, so its steps can be changed by editing the ROM
- Three-clock fetch shared by all instructions
- ALU with AND, OR, ADD, SUB, XOR, shift right, rotate right and two's complement
- Carry, Overflow, Zero and Negative outputs on the ALU
- Signed 28 x 28-bit Booth multiplier with its own small microprogrammed controller
- A stall signal that holds the CPU while a multiplication is running
- Adder built from 28 full adders, down to the XOR, AND and OR gates

## Specifications

| | |
|---|---|
| Word and instruction length | 28 bits |
| Memory | 32 words x 28 bits |
| Registers | Ac and MBR (28-bit), PC and MAR (5-bit), IR (4-bit) |
| Opcode / address field | 4 bits / 5 bits |
| Instructions | 14 of 16 opcodes used |
| Control store | 64 x 8-bit ROM, 6-bit micro-counter |
| Multiplier | Booth's algorithm, 28 iterations, 56-bit product |
| Clocks per instruction | 4 to 6, except multiply |

## How it fits together

The top level is just a clock, a reset button, the RAM and the CPU block.

![Top-level circuit](docs/images/top-level.png)

Inside the CPU, multiplexers pick the source of each register, so there are no tri-state buses to fight over.

The animation below follows one instruction, `XOR 8`, through its six clocks. Green marks whatever is active in that clock.

![Animated datapath running XOR 8](docs/diagrams/datapath.svg)

## Instruction set

The opcode is in bits 19 to 16 and the operand address is in bits 4 to 0. Everything else stays zero.

![Instruction word layout](docs/diagrams/instruction-word.svg)

A word is exactly seven hex digits, which makes programs easy to write by hand. `LDA 5` is `0060005`, and `ADD 11` is `003000B`.

| Opcode | Instruction | Operation | Clocks |
|:---:|---|---|:---:|
| 0 | `AND addr` | Ac ← Ac AND M[addr] | 6 |
| 1 | `OR addr` | Ac ← Ac OR M[addr] | 6 |
| 2 | `STO addr` | M[addr] ← Ac | 6 |
| 3 | `ADD addr` | Ac ← Ac + M[addr] | 6 |
| 4 | `SUB addr` | Ac ← Ac - M[addr] | 6 |
| 5 | `BUN addr` | PC ← addr | 4 |
| 6 | `LDA addr` | Ac ← M[addr] | 6 |
| 7 | `HLT` | Stop | 4 |
| 8 | `XOR addr` | Ac ← Ac XOR M[addr] | 6 |
| 9 | `SHR` | Ac shifted right by one, 0 goes into the top bit | 4 |
| A | `ROR` | Ac rotated right by one | 4 |
| B | `2's COMP` | Ac ← -Ac | 4 |
| C | `BOOTH HIGH` | Ac ← upper 28 bits of the last product | 4 |
| D | `BOOTH MUL addr` | Ac ← lower 28 bits of Ac x M[addr] | 8 + stall |

Run `D` first, store the low half, then use `C` to get the high half.

## Control unit

![Control unit](docs/images/control-unit.png)

A 6-bit counter walks through the control ROM. In each byte, the top five bits go to a decoder that switches on one control signal, and the bottom three tell the counter what to do next:

| Flag | Counter does |
|:---:|---|
| `001` | counts up |
| `100` | jumps to the routine for the current opcode |
| `010` | clears, so the next fetch starts |
| `000` | halts |

The jump address is the opcode followed by two 1 bits, `{IR, 1, 1}`, or `4 x opcode + 3`. That gives each routine a fixed entry point without a lookup table. The multiply routine needs more than four locations, so it runs on into the space after it. In total the microprogram takes 61 of the 64 ROM locations.

```mermaid
stateDiagram-v2
    state "Fetch 1: d1, MAR ← PC" as F1
    state "Fetch 2: R, MBR ← M[MAR]" as F2
    state "Decode: c1, IR ← opcode, PC + 1" as F3
    state "Memory operand: d2, then R" as M
    state "STO: d2, b1, W" as S
    state "BUN: c2, PC ← address" as B
    state "ALU step or LdAfrB, Ac ← result" as X
    state "Multiply: bth, wait on STALL, load low half" as D
    state "Booth high: Ac ← upper half" as C
    state "Halted" as H
    [*] --> F1: Reset
    F1 --> F2
    F2 --> F3
    F3 --> M: opcodes 0, 1, 3, 4, 6, 8, D
    F3 --> S: opcode 2
    F3 --> B: opcode 5
    F3 --> X: opcodes 9, A, B
    F3 --> C: opcode C
    F3 --> H: opcode 7
    M --> X: ALU or LDA
    M --> D: opcode D
    X --> F1: clear
    S --> F1: clear
    B --> F1: clear
    C --> F1: clear
    D --> F1: clear
```

Here is `XOR 8`, with 5 in the accumulator and 2 at address 8:

| Clock | ROM address | Byte | Signal | What happens |
|:---:|:---:|:---:|:---:|---|
| 1 | `00` | `09` | d1 | MAR ← PC |
| 2 | `01` | `19` | R | MBR ← `0080008` |
| 3 | `02` | `14` | c1 | PC + 1, IR ← 8, counter jumps to `23` |
| 4 | `23` | `29` | d2 | MAR ← 8 |
| 5 | `24` | `19` | R | MBR ← 2 |
| 6 | `25` | `81` | XOR | Ac ← 5 XOR 2 = 7 |

The byte `02` that follows clears the counter immediately and doesn't use up a clock.

## ALU

![28-bit ALU](docs/images/alu.png)

All the operations are computed side by side, and a multiplexer tree picks one using a 3-bit control code. Addition and subtraction share one ripple-carry adder: for SUB, the bits of B are inverted and the carry-in is set to 1.

| Control | Operation | Control | Operation |
|:---:|---|:---:|---|
| `000` | AND | `100` | XOR |
| `001` | OR | `101` | Shift right |
| `010` | ADD | `110` | Rotate right |
| `011` | SUB | `111` | Two's complement |

## Booth multiplier

![Booth multiplier](docs/images/booth-multiplier.png)

The multiplier has shift registers for M, A, Q and Q₋₁, an iteration counter, and its own instance of the 28-bit ALU. On every iteration it looks at Q₀ and Q₋₁ and decides whether to add M, subtract it, or just shift:

```mermaid
flowchart TD
    A([Start]) --> B[Clear A and Q₋₁<br/>load M, Q and the counter]
    B --> C{Q₀ Q₋₁}
    C -->|10| D[A ← A - M]
    C -->|01| E[A ← A + M]
    C -->|00 or 11| F
    D --> F[Arithmetic shift right A, Q, Q₋₁<br/>decrement the counter]
    E --> F
    F --> G{28 rounds done?}
    G -->|no| C
    G -->|yes| H([Raise halt, product in A and Q])
```

After 28 rounds, A has the upper half of the product and Q has the lower half. A second control ROM (8 words of 12 bits) runs the sequence, while the main control unit waits on `STALL`. The wait was about 85 clocks for the products we tried, and it varies a little with the operands.

This is what the CPU does for opcode D:

```mermaid
sequenceDiagram
    participant CU as Control unit
    participant DP as MAR, MBR and Ac
    participant RAM
    participant BM as Booth multiplier
    CU->>DP: d2
    DP->>RAM: operand address
    CU->>RAM: R
    RAM-->>DP: operand into MBR
    CU->>BM: bth
    DP->>BM: Ac and MBR
    activate BM
    BM-->>CU: STALL
    loop 28 rounds
        BM->>BM: add or subtract, then shift
    end
    BM-->>CU: STALL released
    deactivate BM
    CU->>DP: lower-bths
    BM-->>DP: lower 28 bits into Ac
    Note over CU,BM: Opcode C loads the upper 28 bits the same way
```

<details>
<summary>Booth controller circuit</summary>

![Booth controller](docs/images/booth-controller.png)

</details>

## Running it

You need [Logisim 2.7.1](https://sourceforge.net/projects/circuit/) and Java.

1. Clone the repo:

   ```bash
   git clone https://github.com/RHMahi/28-bit-custom-cpu.git
   ```

2. The CPU file loads the other two circuits by name, without the ` (2)`. Rename these before opening anything:

   | From | To |
   |---|---|
   | `28bit_Booths_multiplication_fixed (2).circ` | `28bit_Booths_multiplication_fixed.circ` |
   | `28_bit_ALU_updated_fixed (2).circ` | `28_bit_ALU_updated_fixed.circ` |

3. Open `101_to_105_cpu (2).circ`. Logisim will say it can't find `28_bit_ALU_updated .circ`, because the multiplier still has the path from the computer it was drawn on. Pick `28_bit_ALU_updated.circ` from this folder.
4. In the `main` circuit, right-click the RAM and choose *Edit Contents* to type in a program, or *Load Image* to load one from a file.
5. Click Reset with the poke tool, then tick the clock with `Ctrl+T`, or let it run with `Ctrl+K`.

Double-click the CPU block to see inside it while it runs. Avoid `Ctrl+R`: it resets the whole simulation and clears the RAM.

To try the XOR example, save this as a text file and load it into the RAM:

```text
v2.0 raw
0060007 0080008 0020009 0070000 0 0 0 5 2
```

It loads 5, XORs it with 2, stores the result and halts. Address 9 ends up holding 7:

![RAM after the XOR program](docs/images/xor-demo-memory.png)

## Test programs

All of these give the expected result on the circuits in this repo, run in Logisim 2.7.1. Program words start at address 0.

| Covers | Program | Data | Result |
|---|---|---|---|
| Load, store | `006000A 002000B 0070000` | [10] = 3 | [11] = 3 |
| ADD, SUB | `006000A 003000B 004000C 002000D 0070000` | [10] = 5, [11] = 3, [12] = 2 | [13] = 6 |
| AND, OR, XOR | `006000A 000000B 001000C 008000D 002000E 0070000` | [10] = F, [11] = 5, [12] = A, [13] = F | [14] = 0 |
| SHR, ROR, 2's comp | `006000A 0090000 00A0000 00B0000 002000B 0070000` | [10] = 8 | [11] = FFFFFFE |
| Branch | `0050003 006000A 0070000 006000B 002000C 0070000` | [10] = 1, [11] = 2 | [12] = 2 |
| 6 x (-7) | `006000A 00D000B 002000C 00C0000 002000D 0070000` | [10] = 6, [11] = FFFFFF9 | [12] = FFFFFD6, [13] = FFFFFFF |

Addresses are in decimal, while program words and data are in hex. The last result is -42 spread over two words.

## Repository layout

| File | What's in it |
|---|---|
| `101_to_105_cpu (2).circ` | The complete processor: RAM, CPU and control unit. Start here. |
| `28_bit_ALU_updated_fixed (2).circ` | The ALU used by the CPU |
| `28bit_Booths_multiplication_fixed (2).circ` | The Booth multiplier and its controller |
| `28_bit_ALU_updated.circ` | An earlier ALU version, still used inside the multiplier |
| `docs/images/` | Circuit screenshots used on this page |
| `docs/diagrams/` | SVG diagrams used on this page |

## Limitations and ideas

Memory stops at 32 words because the address field is only 5 bits. The ALU flags are generated but nothing reads them yet, so the only branch is unconditional. There's also no I/O, stack or interrupt support.

Next on the list would be:

- conditional branches that use the flags (opcodes E and F are still free)
- a wider address field, since most of the instruction word is empty
- a carry-lookahead adder in place of the ripple-carry one
- an FPGA version

## Team

<!-- Contributor names go here -->

_To be added._

## License

Released under the [MIT License](LICENSE).
