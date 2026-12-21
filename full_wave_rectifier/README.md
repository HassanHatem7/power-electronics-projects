[← Back to All Projects](../README.md)

# 〰️ Full-Wave Bridge Rectifier (FWR)

<img src="https://img.shields.io/badge/Software-LTspice%20%7C%20EasyEDA-blue" alt="Software"> <img src="https://img.shields.io/badge/Topology-4--Diode%20Bridge-orange" alt="Topology"> <img src="https://img.shields.io/badge/Diodes-1N4007%20(x4)-green" alt="Diodes"> <img src="https://img.shields.io/badge/Output%20Freq-100%20Hz%20(2x%20Input)-brightgreen" alt="Output Frequency">

> **Topology:** 4-Diode Full-Wave Bridge · **Diodes:** `1N4007` ($\times 4$) · **Output Frequency:** $f_{\text{out}} = 2 f_{\text{in}}$ · **Tools:** LTspice, EasyEDA

## 📌 Project Overview

This project covers the theoretical analysis, LTspice transient simulation, PCB layout, fabrication, and oscilloscope testing of a **Full-Wave Bridge Rectifier (FWR)** using four `1N4007` diodes. By conducting through alternate diode pairs on both halves of the sinusoidal AC input, the circuit converts alternating current into pulsating DC at double the input frequency with higher efficiency than half-wave rectification.

- **Course:** `E2E350` Power Electronics — Karabük University
- **Instructor:** Doç. Dr. Batıkan Erdem Demir

---

## Operating Principle & Simulation Parameters

- **Positive Half-Cycle:** Diodes $D_1$ and $D_4$ conduct while $D_2$ and $D_3$ are reverse-biased; current flows through the load resistor in one direction.
- **Negative Half-Cycle:** Diodes $D_2$ and $D_3$ conduct while $D_1$ and $D_4$ are reverse-biased; current flows through the load resistor in the **same** direction.
- **Frequency Doubling:**
  $$f_{\text{out}} = 2 f_{\text{in}} \implies 2 \times 50\,\text{Hz} = 100\,\text{Hz}$$

| Parameter / Component | Value / Part Number |
| :--- | :--- |
| AC Voltage Source (LTspice) | `SINE(0 11 50)` — $11\,\text{V}_{\text{peak}}$, $50\,\text{Hz}$ |
| Bridge Diodes (`D1`–`D4`) | `1N4007` ($\times 4$) |
| Load Resistor (`R1`) | $1\,\text{k}\Omega$ (hardware) / $5\,\text{k}\Omega$ (simulation) |
| Simulation Window | $0.05\,\text{s}$ transient analysis |

---

## LTspice Simulation & PCB Design

<p align="center">
  <img src="./media/ltspice_simulation_schematic_waveform.jpg" alt="LTspice Full Wave Rectifier Simulation" width="85%"/><br/>
  <sub>LTspice Schematic & Full-Wave Rectified Output Waveform</sub>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/pcb_2d_layout.png" alt="2D PCB Layout" width="100%"/><br/>
      <sub>2D PCB Layout</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/pcb_3d_top_view.png" alt="3D Top View" width="100%"/><br/>
      <sub>3D Top View</sub>
    </td>
  </tr>
</table>

---

## Fabricated PCB & Oscilloscope Verification

During bench testing with the **UQ1641P Function Generator** ($\approx 60\,\text{Hz}$ input) and **AA Tech ADS-1022B Digital Storage Oscilloscope**, the PCB cleanly produced a full-wave rectified waveform with $V_{\text{pp}} = 8.80\,\text{V}$, $V_{\text{mean}} = 5.20\text{–}5.40\,\text{V}$, and doubled output frequency ($f_{\text{out}} \approx 118.8\,\text{Hz}$), confirming both diode bridge polarity and expected forward-voltage drops.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/fabricated_pcb_prototype.jpg" alt="Fabricated Bridge Rectifier PCB" width="100%"/><br/>
      <sub>Fabricated 4-Diode Bridge Rectifier PCB</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/oscilloscope_function_generator_bench_test.jpeg" alt="Bench Test Setup" width="100%"/><br/>
      <sub>Oscilloscope & Function Generator Bench Test Setup</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./media/oscilloscope_waveform_with_pcb.jpeg" alt="Oscilloscope Waveform with PCB" width="100%"/><br/>
      <sub>Live Full-Wave Rectified Output with Fabricated PCB</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/oscilloscope_rectified_waveform_closeup.jpeg" alt="Oscilloscope Waveform Closeup" width="100%"/><br/>
      <sub>Oscilloscope Close-Up (Vpp = 8.80 V, Mean = 5.20 V, Freq = 118.8 Hz)</sub>
    </td>
  </tr>
</table>

---

## Documentation

- 📄 [Full-Wave Rectifier Technical Report (PDF)](./files/full_wave_rectifier_report.pdf)
