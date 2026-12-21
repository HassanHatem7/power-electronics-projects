[← Back to All Projects](../README.md)

# 🎛️ Phase-Controlled Half-Wave Rectifier (SCR)

<img src="https://img.shields.io/badge/Software-LTspice%20%7C%20Proteus%20%7C%20EasyEDA-blue" alt="Software"> <img src="https://img.shields.io/badge/SCR-MCR100--6%20(400V)-orange" alt="SCR"> <img src="https://img.shields.io/badge/Firing%20Angle-0%20to%20180%20deg-green" alt="Firing Angle"> <img src="https://img.shields.io/badge/Load-10%20Ohm%20Resistive-brightgreen" alt="Load">

> **Topology:** SCR Phase-Controlled Half-Wave Rectification · **Core Device:** `MCR100-6` SCR ($V_{\text{DRM}} = 400\,\text{V}$) · **Tools:** LTspice, Proteus, EasyEDA

## 📌 Project Overview

This project presents the analytical modeling, multi-platform simulation (**LTspice** and **Proteus**), breadboard troubleshooting, and custom PCB implementation of an **Advanced Phase-Controlled Half-Wave Rectification System**. Using an **`MCR100-6` Silicon Controlled Rectifier (SCR)** and an adjustable RC phase-shift triggering network, the circuit delivers variable regulated DC power across a **$10\,\Omega$** resistive load over nearly the entire $0^\circ\text{–}180^\circ$ positive half-cycle of a $50\,\text{Hz}$ sinusoidal input.

- **Course:** `E2E350` Power Electronics — Karabük University

---

## Theoretical Analysis & Key Parameters

For a sinusoidal input with peak voltage $V_m = 12\,\text{V}_{\text{peak}}$ ($50\,\text{Hz}$) and firing angle $\alpha$:

$$V_{\text{dc}} = \frac{V_m}{2\pi}(1 + \cos\alpha), \qquad V_{\text{dc,max}}(\alpha = 0^\circ) \approx 3.82\,\text{V}$$

| Parameter / Component | Specification | Engineering Notes |
| :--- | :--- | :--- |
| Input AC Source | $12\,\text{V}_{\text{peak}}$, $50\,\text{Hz}$ | Synchronized half-wave input |
| Power Switch (SCR) | `MCR100-6` ($V_{\text{DRM}} = 400\,\text{V}$) | Upgraded from `MCR100-3` for higher voltage margin |
| Steering / Protection Diode | `1N4007` | Prevents negative gate breakdown & syncs capacitor discharge |
| Phase-Shift Potentiometer | $100\,\text{k}\Omega$ | Replaced $20\,\text{k}\Omega$ fixed resistor for full $0^\circ\text{–}180^\circ$ range |
| Resistive Load | $10\,\Omega$ | Wide high-current PCB power traces |

---

## Multi-Platform Simulation (LTspice & Proteus)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/ltspice_schematic.jpg" alt="LTspice Schematic" width="100%"/><br/>
      <sub>LTspice Circuit Schematic</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/proteus_simulation_oscilloscope.jpg" alt="Proteus Virtual Oscilloscope" width="100%"/><br/>
      <sub>Proteus Simulation — Truncated Phase-Controlled Waveform</sub>
    </td>
  </tr>
</table>

---

## PCB Engineering & Layout

The PCB layout was engineered with power electronics best practices: widened copper traces for the $10\,\Omega$ power path to reduce resistance and heating, physical isolation between the RC triggering network and power traces to prevent EMI false triggering, and terminal blocks for safe bench interfacing.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/easyeda_pcb_schematic.png" alt="EasyEDA PCB Schematic" width="100%"/><br/>
      <sub>EasyEDA PCB Schematic</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/pcb_2d_layout_bottom.png" alt="2D Bottom Layout" width="100%"/><br/>
      <sub>2D PCB Layout (Bottom Layer)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./media/pcb_3d_top_view.png" alt="3D Top View" width="100%"/><br/>
      <sub>3D Top View</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/pcb_3d_bottom_view.png" alt="3D Bottom View" width="100%"/><br/>
      <sub>3D Bottom View</sub>
    </td>
  </tr>
</table>

---

## Hardware Prototype & Oscilloscope Verification

To overcome lab function-generator voltage sag under load, a compensation diode was added to the synchronization path to maintain a crisp gate trigger pulse. Oscilloscope captures confirmed strong agreement with both LTspice and Proteus simulations.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/fabricated_pcb_prototype.jpg" alt="Fabricated SCR PCB Prototype" width="100%"/><br/>
      <sub>Fabricated SCR Rectifier PCB Prototype</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/oscilloscope_bench_test_setup.jpg" alt="Bench Test Setup" width="100%"/><br/>
      <sub>Laboratory Bench Test Setup</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./media/oscilloscope_single_cycle_waveform.jpg" alt="Single-Cycle Waveform" width="100%"/><br/>
      <sub>Oscilloscope — Single-Cycle Phase-Controlled Output</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/oscilloscope_multi_cycle_waveform.jpg" alt="Multi-Cycle Waveform" width="100%"/><br/>
      <sub>Oscilloscope — Multi-Cycle Stable Operation</sub>
    </td>
  </tr>
</table>

---

## Documentation

- 📄 [Phase-Controlled Half-Wave Rectifier Technical Report (PDF)](./files/phase_controlled_half_wave_rectifier_report.pdf)
