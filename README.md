# ⚙️ VLSI Full Adder Optimization & 4-Bit Multiplier

A **transistor-level VLSI design and optimization project** developed using **Cadence Virtuoso** for the **BECE303P – VLSI Systems Design** course at VIT Chennai.

The project compares **six different full-adder architectures**, analyzing their propagation delay before and after transistor sizing. The best-performing architecture is then selected and used as the core building block for a **4-bit binary multiplier**, demonstrating how transistor-level optimization can improve the performance of larger digital circuits.

<p align="center">

<img src="https://img.shields.io/badge/Domain-VLSI-blue" alt="VLSI">
<img src="https://img.shields.io/badge/Tool-Cadence%20Virtuoso-orange" alt="Cadence Virtuoso">
<img src="https://img.shields.io/badge/Design-Transistor%20Level-green" alt="Transistor Level">
<img src="https://img.shields.io/badge/Circuit-Full%20Adder-purple" alt="Full Adder">
<img src="https://img.shields.io/badge/Application-4--Bit%20Multiplier-red" alt="4-Bit Multiplier">

</p>

> 📄 Full project documentation: [`CADENCE_HACK.pdf`](CADENCE_HACK.pdf)

---

## Why

Full adders are fundamental building blocks in digital VLSI systems and are widely used in arithmetic circuits such as multipliers, ALUs, and processors.

Although different full-adder architectures implement the same logical function, their transistor-level implementations can have significantly different **propagation delay and power characteristics**.

Transistor sizing can further optimize circuit performance by modifying the **width-to-length (W/L) ratios** of individual transistors.

This project therefore:

- **Compares six transistor-level full-adder architectures**
- Evaluates their propagation delay before transistor sizing
- Optimizes transistor dimensions for improved performance
- Compares the designs again after sizing
- Identifies the best-performing architecture
- Uses the optimized full adder to design a **4-bit binary multiplier**

## Features

- 🔧 Six transistor-level full-adder architectures
- 📐 Manual transistor sizing and `W/L` optimization
- ⏱️ Propagation-delay comparison
- ⚡ Before-and-after sizing analysis
- 📊 Power and delay comparison
- 🏆 Selection of the best-performing full adder
- ✖️ Transistor-level 4-bit binary multiplier
- 🔬 Cadence Virtuoso schematic design and simulation
- 🐧 Linux-based EDA workflow
- 📈 Circuit-level VLSI performance optimization

## System Architecture

```text
                 Six Full Adder Designs
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
       Circuit 1      Circuit 2      Circuit 3
          │              │              │
          └──────────────┼──────────────┘
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
       Circuit 4      Circuit 5      Circuit 6
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                Delay Comparison
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
       Without Sizing          With Sizing
              │                     │
              └──────────┬──────────┘
                         ▼
                Best Full Adder
                         │
                         ▼
                  4-Bit Multiplier
