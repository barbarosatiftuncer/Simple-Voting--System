# Simple Voting System

A four-input voting circuit built from two 3-to-8 decoders and logic gates. It is purely combinational: no memory elements and no microcontroller.

*EEE205 Logic Design Laboratory project, Izmir Katip Celebi University, January 2025.*

| Win (3–4 votes) | Tie (2 votes) | Loss (0–1 votes) |
|:---:|:---:|:---:|
| ![Green LED lit on the breadboard](docs/images/breadboard-win.jpg) | ![Yellow LED lit on the breadboard](docs/images/breadboard-tie.jpg) | ![Red LED lit on the breadboard](docs/images/breadboard-loss.jpg) |

## How it works

Each participant's vote is one binary input (A, B, C, D). Exactly one LED lights for every input combination:

| Votes | Result | Boolean expression |
|:---:|:---:|---|
| 3 or 4 | **Win** | `BCD + ABD + ABC + ACD` |
| 2 | **Tie** | `A'B'CD + A'BC'D + A'BCD' + ABC'D' + AB'C'D + AB'CD'` |
| 0 or 1 | **Loss** | `A'B'D' + A'B'C' + B'C'D' + A'C'D'` |

1. A, B and C drive the select inputs of both 74HC138 decoders.
2. D enables one decoder and, through an inverter, disables the other. Together they act as a 4-to-16 decoder.
3. The decoder outputs are active-low, so each one is inverted.
4. OR gates combine the outputs that belong to Win, Tie and Loss.

![Proteus schematic](docs/images/proteus-schematic.jpg)

## Hardware

- 2 × 74HC138 3-to-8 decoder
- 7404 inverters
- 7432 OR gates
- LEDs with series resistors, switches, breadboard and jumper wires

## Testing

The circuit was simulated in Proteus, then built on a breadboard and checked against the full 16-row truth table.

## Repository structure

```
docs/
├── Simple_Voting_System_Report.pdf   Lab report: truth table, K-maps, photos
└── images/                           Photos and schematic used in this README
```

## Team

Barbaros Atıf Tunçer, Kemal Karabaş, Yahya Orçun Bilsel, Bekir Koç
