# Moore FSM – 7-Segment Display

A digital electronics project implementing a **Moore Finite State Machine (FSM)** using JK flip-flops and combinational logic gates. The circuit follows a predefined state transition diagram and displays its corresponding output values on a 7-segment display.

The project was developed using TTL logic integrated circuits, with the objective of understanding finite state machines, sequential logic, Boolean algebra, and digital circuit implementation.

## Demonstration

![Circuit demonstration](images/demo.gif)

## Circuit Assembly

The circuit was assembled on a breadboard using discrete logic ICs, a clock signal generator, and a 7-segment display.

![Circuit assembly](images/circuit.png)

## State Transition Diagram

The FSM has four states, with transitions controlled by the input `X`.

![State transition diagram](images/state-diagram.png)

### State Encoding

Two JK flip-flops are used to represent the four possible states.

| State | Q1 | Q0 |
|---|---|---|
| E1 | 0 | 0 |
| E2 | 0 | 1 |
| E3 | 1 | 0 |
| E4 | 1 | 1 |

### State Transition Table

| Current State | X | Next State |
|---|---|---|
| E1 | 0 | E2 |
| E1 | 1 | E4 |
| E2 | 0 | E3 |
| E2 | 1 | E1 |
| E3 | 0 | E4 |
| E3 | 1 | E2 |
| E4 | 0 | E1 |
| E4 | 1 | E3 |

## Inputs

The circuit has two external control inputs:

### X – Transition Control

The input `X` determines which transition the FSM follows.

- `X = 0`: The machine follows the transitions labeled 0 in the state diagram.
- `X = 1`: The machine follows the transitions labeled 1 in the state diagram.

The transition occurs on the active clock edge.

### RESET – State Initialization

The `RESET` input initializes the state machine, returning it to its initial state:

- Initial state: E1
- State encoding: `Q1Q0 = 00`

This allows the FSM to restart its operation from a known state.

The reset implementation uses the reset functionality of the flip-flop circuit. Its active electrical level depends on the reset wiring.

## Boolean Equations

The circuit uses two JK flip-flops to implement the state transitions.

### JK Flip-Flop Input Equations

After analyzing the state transition table and simplifying the Boolean expressions, the following equations were obtained:

**Flip-flop 0:**

\[
J_0 = 1
\]

\[
K_0 = 1
\]

**Flip-flop 1:**

\[
J_1 = Q_0 \oplus X
\]

\[
K_1 = Q_0 \oplus X
\]

Where:
- `Q1` and `Q0` are the current state bits.
- `X` is the external transition control input.
- `J` and `K` are the inputs of the JK flip-flops.
- `⊕` represents the XOR operation.

### Output Equations – Group 2

The output values follow the assignment defined for Group 2.

| State | Decimal Output | Binary Output |
|---|---:|---|
| E1 | 2 | 010 |
| E2 | 3 | 011 |
| E3 | 5 | 101 |
| E4 | 6 | 110 |

The resulting Boolean equations are:

**Most Significant Bit (Y2):**

\[
Y_2 = Q_1
\]

**Middle Bit (Y1):**

\[
Y_1 = \overline{Q_1} + Q_0
\]

**Least Significant Bit (Y0):**

\[
Y_0 = Q_1 \oplus Q_0
\]

The outputs depend exclusively on the current state, which is the defining characteristic of a Moore machine.

## Output Truth Table

| Q1 | Q0 | Y2 | Y1 | Y0 | Decimal |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 | 2 |
| 0 | 1 | 0 | 1 | 1 | 3 |
| 1 | 0 | 1 | 0 | 1 | 5 |
| 1 | 1 | 1 | 1 | 0 | 6 |

![Output assignment table](docs/output-table.png)

## Hardware Components

The circuit was implemented using the following components:

| Component | Function |
|---|---|
| 74LS76 / 74LS76A | JK flip-flops |
| 74LS08 | AND logic gates |
| 74LS04 | NOT logic gates |
| 74LS32 | OR logic gates |
| 74LS47 | BCD-to-7-segment decoder |
| 7-segment display | Visual output |
| Clock generator | Clock signal generation |
| Breadboard | Circuit assembly |
| Jumper wires | Electrical connections |

## Integrated Circuit Datasheets

The following datasheets provide the technical specifications and pin configurations of the main integrated circuits.

- [SN74LS76A – Dual JK Flip-Flop (Texas Instruments)](https://www.ti.com/lit/ds/symlink/sn74ls76a.pdf)
- [SN74LS08 – Quadruple AND Gates (Texas Instruments)](https://www.ti.com/lit/ds/symlink/sn74ls08.pdf)
- [SN74LS04 – Hex Inverters (Texas Instruments)](https://www.ti.com/lit/ds/symlink/sn74ls04.pdf)
- [SN74LS32 – Quadruple OR Gates (Texas Instruments)](https://www.ti.com/lit/ds/symlink/sn74ls32.pdf)
- [SN74LS47 – BCD-to-7-Segment Decoder/Driver (Texas Instruments)](https://www.ti.com/lit/ds/symlink/sn74ls47.pdf)

## How It Works

The FSM operates continuously according to the clock signal.

1. The clock generator provides the timing signal.
2. The JK flip-flops store the current state.
3. The input `X` determines the next state.
4. Combinational logic calculates the JK input signals.
5. On the active clock edge, the flip-flops update their states.
6. The output logic generates the corresponding three-bit value.
7. The 7-segment display circuitry decodes and displays the resulting value.

The `RESET` input allows the entire sequence to be restarted from E1.

## Learning Objectives

This project explores several fundamental concepts of digital electronics:

- Moore finite state machines.
- State encoding and transition diagrams.
- JK flip-flop operation.
- Sequential and combinational logic.
- Boolean algebra and logic simplification.
- XOR, AND, OR and NOT gates.
- Clock synchronization and reset functionality.
- BCD-to-7-segment decoding.
- Practical implementation of digital logic circuits.

## Repository Structure

```text
moore-fsm-7segment-display/
│
├── images/
│   ├── circuit.png
│   ├── state-diagram.png
│   ├── output-table.png
│   └── demo.gif
│
└── README.md
```

## Author

**Pedro Bovolin D'Avila**

Electrical Engineering Student – State University of Londrina (UEL)

GitHub: [@pedrobovolindavila](https://github.com/pedrobovolindavila)
