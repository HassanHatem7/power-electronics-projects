[← Back to All Projects](../README.md)

# 🔋 Boost (Step-Up) DC–DC Converter (5V → 12V)

<img src="https://img.shields.io/badge/Software-LTspice%20%7C%20EasyEDA-blue" alt="Software"> <img src="https://img.shields.io/badge/Conversion-5V%20to%2012V%20DC-orange" alt="Conversion"> <img src="https://img.shields.io/badge/Frequency-25%20kHz-green" alt="Frequency"> <img src="https://img.shields.io/badge/Duty%20Cycle-58.33%25-brightgreen" alt="Duty Cycle">

> **Topology:** Non-Isolated DC–DC Boost · **Conversion:** $5\,\text{V} \rightarrow 12\,\text{V}$ ($0.5\,\text{A}$) · **Frequency:** $25\,\text{kHz}$ · **Tools:** LTspice, EasyEDA

## 📌 Project Overview

This project implements a non-isolated **DC–DC Boost (Step-Up) Converter** designed to step up a **$5\,\text{V}_{\text{DC}}$** input to **$12\,\text{V}_{\text{DC}}$** at **$0.5\,\text{A}$** load current ($R_L = 24\,\Omega$). The workflow covers analytical sizing for Continuous Conduction Mode (CCM), LTspice transient simulation, breadboard testing with MCU-generated PWM, and custom PCB fabrication and verification.

- **Course:** `E2E350` Power Electronics — Karabük University
- **Instructor:** Doç. Dr. Batıkan Erdem Demir

---

## Design Parameters & Operating Point

| Parameter | Symbol | Designed Value |
| :--- | :---: | :--- |
| Input Voltage | $V_s$ | $5\,\text{V}$ |
| Target Output Voltage | $V_o$ | $12\,\text{V}$ |
| Duty Cycle | $D = 1 - \frac{V_s}{V_o}$ | $58.33\%$ |
| Switching Frequency | $f_s$ | $25\,\text{kHz}$ |
| Load Resistance | $R_L$ | $24\,\Omega$ |
| Output Load Current | $I_{\text{load}}$ | $0.5\,\text{A}$ |
| Average Inductor Current | $I_L$ | $1.2\,\text{A}$ |
| Half Peak-to-Peak Ripple | $\Delta I / 2$ | $0.858\,\text{A}$ |
| Minimum / Chosen Inductance | $L_{\min} / L$ | $48\,\mu\text{H}$ / **$68\,\mu\text{H}$** |
| Minimum / Chosen Capacitance (1% ripple) | $C_{\min} / C$ | $97\,\mu\text{F}$ / **$100\,\mu\text{F}$** |

---

## Bill of Materials

| Designator | Component / Part Number | Specification |
| :---: | :--- | :--- |
| `Q1` | `IRLZ44N` | Logic-level N-Channel Power MOSFET |
| Driver | `TC4420` | High-speed MOSFET gate driver |
| `D1` | `SB340` | Schottky barrier rectifier diode |
| `L1` | Toroidal Power Inductor | $68\,\mu\text{H}$ |
| `C1` | Electrolytic Output Capacitor | $100\text{–}220\,\mu\text{F}$ |
| `R_L` | Power Load Resistor | $24\,\Omega$ |

---

## LTspice Simulation

<p align="center">
  <img src="./media/ltspice_simulation_schematic_waveform.jpg" alt="LTspice Simulation" width="85%"/><br/>
  <sub>LTspice Boost Converter Schematic & Transient Output Voltage Waveform</sub>
</p>

---

## PCB Design & Fabrication

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./media/pcb_2d_layout.jpg" alt="2D PCB Layout" width="100%"/><br/>
      <sub>2D PCB Layout</sub>
    </td>
    <td align="center" width="33%">
      <img src="./media/pcb_3d_top_view.jpg" alt="3D Top View" width="100%"/><br/>
      <sub>3D Top View</sub>
    </td>
    <td align="center" width="33%">
      <img src="./media/pcb_3d_bottom_view.jpg" alt="3D Bottom View" width="100%"/><br/>
      <sub>3D Bottom Traces</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/etched_pcb_bottom_traces_comparison.jpeg" alt="Etched PCB vs Layout" width="100%"/><br/>
      <sub>Etched Copper PCB Compared Against EasyEDA Bottom Layout</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/fabricated_pcb_prototype.jpg" alt="Fabricated Boost PCB" width="100%"/><br/>
      <sub>Assembled Boost Converter PCB Prototype</sub>
    </td>
  </tr>
</table>

---

## Experimental Bench Results

- **Breadboard Prototype:** Stepped up $5.0\,\text{V}$ input to **$11.397\,\text{V}$** under load (slight drop from ideal $12\,\text{V}$ due to parasitic switch/diode/breadboard losses).
- **Fabricated PCB:** Reduced parasitic resistance and switching noise, achieving a stable **$12.068\,\text{V}$** output from a $5.0\,\text{V}$ ($0.43\,\text{A}$) supply.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/breadboard_bench_test_5v_to_11v.jpeg" alt="Breadboard Bench Test 11.397V" width="100%"/><br/>
      <sub>Breadboard Test — 5.0 V Input → 11.397 V Output</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/pcb_bench_test_5v_to_12v.jpeg" alt="PCB Bench Test 12.068V" width="100%"/><br/>
      <sub>Final PCB Test — 5.0 V Input → 12.068 V Output</sub>
    </td>
  </tr>
</table>

---

## Documentation

- 📄 [Boost Converter Technical Report (PDF)](./files/boost_converter_report.pdf)
