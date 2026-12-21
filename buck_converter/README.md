[← Back to All Projects](../README.md)

# 🔌 Buck (Step-Down) DC–DC Converter (12V → 5V)

<img src="https://img.shields.io/badge/Software-LTspice%20%7C%20EasyEDA-blue" alt="Software"> <img src="https://img.shields.io/badge/Conversion-12V%20to%205V%20DC-orange" alt="Conversion"> <img src="https://img.shields.io/badge/Frequency-100%20kHz-green" alt="Frequency"> <img src="https://img.shields.io/badge/Duty%20Cycle-41.7%25-brightgreen" alt="Duty Cycle">

> **Topology:** Non-Isolated DC–DC Buck · **Conversion:** $12\,\text{V} \rightarrow 5\,\text{V}$ ($10\,\Omega$ load) · **Frequency:** $100\,\text{kHz}$ · **Tools:** LTspice, EasyEDA

## 📌 Project Overview

This project designs, simulates, and fabricates a non-isolated **DC–DC Buck (Step-Down) Converter** that efficiently converts a **$12\,\text{V}_{\text{DC}}$** supply down to a regulated **$5\,\text{V}_{\text{DC}}$** output across a **$10\,\Omega$** resistive load. Operating in Continuous Conduction Mode (CCM) at **$100\,\text{kHz}$**, the converter replaces inefficient resistive voltage division with high-frequency MOSFET switching and LC filtering.

- **Course:** `E2E350` Power Electronics — Karabük University
- **Instructor:** Doç. Dr. Batıkan Erdem Demir

---

## Design Parameters & Operating Point

| Parameter | Symbol | Designed Value |
| :--- | :---: | :--- |
| Input Voltage | $V_{\text{in}}$ | $12\,\text{V}$ |
| Target Output Voltage | $V_{\text{out}}$ | $5\,\text{V}$ |
| Duty Cycle | $D = \frac{V_{\text{out}}}{V_{\text{in}}}$ | $41.7\%$ |
| Switching Frequency | $f$ | $100\,\text{kHz}$ |
| Load Resistance | $R$ | $10\,\Omega$ |
| Minimum Inductor Current (CCM Boundary) | $I_{\min}$ | $0.31\,\text{A}$ ($R_{\max} = 16.2\,\Omega$) |
| Peak Inductor Current | $I_{\max}$ | $0.81\,\text{A}$ |
| Minimum / Chosen Inductance | $L_{\min} / L$ | $14.3\,\mu\text{H}$ / **$47\,\mu\text{H}$** |
| Minimum / Chosen Capacitance (20% ripple limit) | $C_{\min} / C$ | $0.77\,\mu\text{F}$ / **$1\,\mu\text{F}$** |

### Key Sizing Equations

$$L_{\min} = \frac{(1 - D) R}{2 f}, \qquad C = \frac{1 - D}{8 L (\Delta V_{\text{out}} / V_{\text{out}}) f^2}, \qquad \Delta i_L = \frac{V_{\text{out}}(1 - D)}{L f}$$

---

## Bill of Materials

| Designator | Component / Part Number | Value / Notes |
| :---: | :--- | :--- |
| `Q1` | `IRFZ44N` | N-Channel Power MOSFET |
| `L1` | Toroidal Power Inductor | $47\,\mu\text{H}$ |
| `C1` | Output Filter Capacitor | $1\,\mu\text{F}$ |
| `R1` | Load Resistor | $10\,\Omega$ |
| `CN1`, `CN2` | Terminal Blocks | Input & Output Connectors |

---

## LTspice Simulation

<p align="center">
  <img src="./media/ltspice_simulation_schematic_waveform.jpg" alt="LTspice Buck Converter Simulation" width="85%"/><br/>
  <sub>LTspice Buck Converter Schematic & Output Voltage Waveform</sub>
</p>

---

## PCB Design & Bench Verification

- **Measured Bench Result:** With **$12.0\,\text{V}$** ($0.57\,\text{A}$) supplied from the DC bench power supply and PWM driven by a function generator, the fabricated PCB delivered a steady **$5.04\,\text{V}$** output on the digital multimeter.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/pcb_2d_layout.jpg" alt="2D PCB Layout" width="100%"/><br/>
      <sub>2D PCB Layout (EasyEDA)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/pcb_3d_top_view.jpg" alt="3D Top View" width="100%"/><br/>
      <sub>3D Top View</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./media/pcb_bench_test_12v_to_5v.jpg" alt="Buck Converter Bench Test" width="75%"/><br/>
  <sub>Bench Test — 12.0 V Input → 5.04 V Measured Output</sub>
</p>

---

## Documentation

- 📄 [Buck Converter Technical Report (PDF)](./files/buck_converter_report.pdf)
