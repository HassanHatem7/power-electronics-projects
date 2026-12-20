[← Back to All Projects](../README.md)

# ⚡ AC–AC Converter with Automatic Gain Control (AGC)

<img src="https://img.shields.io/badge/Software-Proteus%20%7C%20EasyEDA%20Pro-blue" alt="Software"> <img src="https://img.shields.io/badge/Input%20Range-1V%20to%2048V%20AC-orange" alt="Input Range"> <img src="https://img.shields.io/badge/Target%20Output-3V%20to%203.3V%20AC-green" alt="Target Output"> <img src="https://img.shields.io/badge/Topology-Analog%20AGC-brightgreen" alt="Topology">

## 📌 Project Overview


## Overview

This project presents the design, simulation, and PCB implementation of a **wide-range AC–AC converter with Automatic Gain Control (AGC)** intended for safe microcontroller signal conditioning. Rather than applying a fluctuating $1\,\text{V}\text{–}48\,\text{V}_{\text{AC}}$ signal directly to an MCU input, the analog closed-loop feedback system automatically regulates the gain to maintain a constant, safe **$3\,\text{V}\text{–}3.3\,\text{V}_{\text{AC}}$** output without software intervention.

- **Institution:** Karabük University — Department of Electrical & Electronics Engineering
- **Supervisor:** Doç. Dr. Ahmet Hayrettin Yüzer
- **Team:** Ola Shakir Mohamed Dirar, Hassan Hatem Mohamedelamin Hassan, Mohamed Sidahmedeltayeb Elhaj, Teya Alwidad Chahed

---

## Key Specifications

| Parameter | Value |
| :--- | :--- |
| Input Voltage Range ($V_{\text{in}}$) | $1\,\text{V}\text{–}48\,\text{V}_{\text{AC}}$ |
| Target Regulated Output ($V_{\text{out}}$) | Constant $3\,\text{V}\text{–}3.3\,\text{V}_{\text{AC}}$ |
| Control Architecture | Purely analog negative-feedback AGC loop |
| Gain Control Element | MOSFET operating in the linear (ohmic) region |
| Simulation & PCB Tools | Proteus, EasyEDA Pro |

---

## System Architecture

The closed-loop AGC system consists of **four functional stages**:

1. **Non-Inverting Amplifier Stage** — Buffers and provides controllable initial gain via feedback resistor $R_f$ and calibration potentiometer:
   $$A_v = 1 + \frac{R_f}{R_{\text{in}}}$$
2. **Peak Detector Stage** — Uses a diode, capacitor, and discharge resistor to extract the AC output amplitude and convert it into a proportional DC voltage ($V_{\text{detected}}$).
3. **Reference & Error Amplifier Stage** — Compares $V_{\text{detected}}$ against a fixed reference voltage ($V_{\text{ref}} \approx 3\,\text{V}$) to generate the control error signal:
   $$V_{\text{error}} = V_{\text{ref}} - V_{\text{detected}}$$
4. **MOSFET Variable Voltage Divider** — The error signal modulates the MOSFET gate voltage, dynamically varying its drain-to-source resistance $R_{DS}$ to attenuate large inputs or boost weak inputs until the output stabilizes.

---

## Simulation & Schematic Design

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/proteus_circuit_schematic.png" alt="Proteus Circuit Schematic" width="100%"/><br/>
      <sub>Proteus Analog AGC Circuit Schematic</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/proteus_simulation_oscilloscope_waveform.png" alt="Proteus Oscilloscope Simulation" width="100%"/><br/>
      <sub>Proteus Virtual Oscilloscope — Stabilized AC Output</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./media/easyeda_circuit_schematic.png" alt="EasyEDA Circuit Schematic" width="85%"/><br/>
  <sub>EasyEDA Pro Complete Schematic</sub>
</p>

---

## PCB Layout & 3D Views

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./media/easyeda_pcb_2d_layout.png" alt="EasyEDA 2D PCB Layout" width="100%"/><br/>
      <sub>2D PCB Layout (EasyEDA Pro)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/easyeda_pcb_3d_isometric_view.png" alt="3D Isometric View" width="100%"/><br/>
      <sub>3D Isometric View</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./media/easyeda_pcb_3d_top_view_final.png" alt="3D Top View Final" width="100%"/><br/>
      <sub>3D Top View (Final Revision)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./media/easyeda_pcb_3d_bottom_view_final.png" alt="3D Bottom View Final" width="100%"/><br/>
      <sub>3D Bottom Copper Traces (Final Revision)</sub>
    </td>
  </tr>
</table>

---

## Practical Challenges & Solutions

| Challenge | Engineering Solution |
| :--- | :--- |
| Signal noise on breadboard | Improved star grounding, shortened wire paths, and migrated to PCB |
| Output amplitude fluctuation | Re-calibrated amplifier feedback gain via potentiometer |
| Component value tolerances | Tuned resistor values experimentally during bench testing |
| Slow AGC transient response | Optimized peak-detector capacitor value |

---

## Documentation & Design Files

- 📄 [Full Technical Report (PDF — 18 pages)](./files/ac_ac_converter_agc_full_report.pdf)
- 📄 [Project Summary Report (PDF — 2 pages)](./files/ac_ac_converter_agc_summary.pdf)
- 🧩 [EasyEDA Project File (`.eprj`)](./files/ac_ac_converter_agc_easyeda.eprj)
