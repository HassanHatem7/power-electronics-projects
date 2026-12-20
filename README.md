# ⚡ Power Electronics Hardware Projects — Karabük University (E2E350)

<img src="https://img.shields.io/badge/Software-LTspice%20%7C%20Proteus%20%7C%20EasyEDA-blue" alt="Software"> <img src="https://img.shields.io/badge/Course-E2E350%20Power%20Electronics-orange" alt="Course"> <img src="https://img.shields.io/badge/University-Karabuk%20University-green" alt="University"> <img src="https://img.shields.io/badge/Projects-7%20Hardware%20Prototypes-brightgreen" alt="Projects">


## 📌 Project Overview


> **Karabük University** · Faculty of Engineering and Natural Sciences · Department of Electrical & Electronics Engineering  
> **Course:** `E2E350` — Power Electronics · **Tools:** LTspice, Proteus 8 Professional, EasyEDA, PCB Fabrication

A curated portfolio of **7 Power Electronics hardware projects** designed, simulated, prototyped on breadboards, fabricated on custom PCBs, and experimentally verified in the laboratory.
---

## 📋 Projects Directory

| # | Project | Topology / Core Device | Key Specifications | Tools | Report |
| :-: | :--- | :--- | :--- | :--- | :---: |
| 1 | [**AC–AC Converter with AGC**](./ac_ac_converter_agc/) | Closed-Loop Analog AGC (Op-Amp + MOSFET Attenuator) | $V_{\text{in}} = 1\text{–}48\,\text{V}_{\text{AC}} \rightarrow V_{\text{out}} = 3\text{–}3.3\,\text{V}_{\text{AC}}$ | Proteus, EasyEDA | [Full Report](./ac_ac_converter_agc/files/ac_ac_converter_agc_full_report.pdf) |
| 2 | [**AC Dimmer Circuit**](./ac_dimmer_circuit/) | TRIAC (`BTB24-600B`) & DIAC (`DB3`) Phase Control | $12\,\text{V}_{\text{AC}}$ sine input, $500\,\text{k}\Omega$ RC phase-shift | Proteus, EasyEDA | [Report](./ac_dimmer_circuit/files/ac_dimmer_circuit_report.pdf) |
| 3 | [**Boost (Step-Up) Converter**](./boost_converter/) | Non-Isolated DC–DC Boost (`IRLZ44N`, `TC4420`, `SB340`) | $5\,\text{V} \rightarrow 12\,\text{V}$, $f = 25\,\text{kHz}$, $D = 58.33\%$, $0.5\,\text{A}$ | LTspice, EasyEDA | [Report](./boost_converter/files/boost_converter_report.pdf) |
| 4 | [**Buck (Step-Down) Converter**](./buck_converter/) | Non-Isolated DC–DC Buck (`IRFZ44N`) | $12\,\text{V} \rightarrow 5\,\text{V}$, $f = 100\,\text{kHz}$, $D = 41.7\%$, $10\,\Omega$ | LTspice, EasyEDA | [Report](./buck_converter/files/buck_converter_report.pdf) |
| 5 | [**Full-Wave Bridge Rectifier**](./full_wave_rectifier/) | 4-Diode Bridge (`1N4007`) | $11\,\text{V}_{\text{peak}}$, $50\,\text{Hz} \rightarrow 100\,\text{Hz}$ pulsating DC | LTspice, EasyEDA | [Report](./full_wave_rectifier/files/full_wave_rectifier_report.pdf) |
| 6 | [**MOSFET LED Driver**](./mosfet_led_driver/) | `NE555` Astable Oscillator + `IRFZ44N` Low-Side Switch | $12\,\text{V}_{\text{DC}}$, adjustable frequency (~1 Hz blink) | Proteus, EasyEDA | [Report](./mosfet_led_driver/files/mosfet_led_driver_report.pdf) |
| 7 | [**Phase-Controlled Half-Wave Rectifier**](./phase_controlled_half_wave_rectifier/) | SCR (`MCR100-6`) + RC Triggering Network | $12\,\text{V}_{\text{peak}}$, $50\,\text{Hz}$, $0^\circ\text{–}180^\circ$ firing angle, $10\,\Omega$ load | LTspice, Proteus, EasyEDA | [Report](./phase_controlled_half_wave_rectifier/files/phase_controlled_half_wave_rectifier_report.pdf) |

---

## 🛠️ Engineering Workflow

Every project in this repository follows an end-to-end hardware engineering cycle:

1. **Theoretical Analysis** — Analytical sizing of inductors, capacitors, switching duty cycles, firing angles, and safe operating areas.
2. **Circuit Simulation** — Transient waveform and stability verification using **LTspice** and **Proteus 8 Professional**.
3. **Breadboard Prototyping** — Initial bench assembly and component tuning under real-world non-idealities.
4. **Custom PCB Design & Fabrication** — Schematic capture, 2D trace routing (with power/control isolation), 3D visualization in **EasyEDA**, and physical etching & soldering.
5. **Laboratory Verification** — Quantitative testing using DC bench power supplies, function generators, digital multimeters, and digital storage oscilloscopes.

---

## 📸 Hardware Highlights

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./boost_converter/media/pcb_bench_test_5v_to_12v.jpeg" alt="Boost Converter Bench Test" width="100%"/><br/>
      <sub><b>Boost Converter</b> — 5.0 V to 12.07 V PCB Bench Verification</sub>
    </td>
    <td align="center" width="50%">
      <img src="./buck_converter/media/pcb_bench_test_12v_to_5v.jpg" alt="Buck Converter Bench Test" width="100%"/><br/>
      <sub><b>Buck Converter</b> — 12.0 V to 5.04 V Bench Measurement</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./ac_dimmer_circuit/media/fabricated_pcb_bulb_illuminated.jpeg" alt="AC Dimmer PCB" width="100%"/><br/>
      <sub><b>AC Dimmer Circuit</b> — TRIAC/DIAC Fabricated PCB Under Load</sub>
    </td>
    <td align="center" width="50%">
      <img src="./phase_controlled_half_wave_rectifier/media/oscilloscope_bench_test_setup.jpg" alt="Phase-Controlled Half-Wave Rectifier" width="100%"/><br/>
      <sub><b>Phase-Controlled Half-Wave Rectifier</b> — SCR Oscilloscope Test</sub>
    </td>
  </tr>
</table>

---

## 📂 Repository Structure

Each project folder is self-contained and follows a uniform layout:

```text
power-electronics-projects/
├── README.md
├── ac_ac_converter_agc/
│   ├── README.md
│   ├── files/          # Technical PDF report(s) & EasyEDA project files
│   └── media/          # Schematics, simulations, PCB views & lab photos
├── ac_dimmer_circuit/
├── boost_converter/
├── buck_converter/
├── full_wave_rectifier/
├── mosfet_led_driver/
└── phase_controlled_half_wave_rectifier/
```

---

## 🎓 Academic Context

- **Institution:** Karabük University, Faculty of Engineering and Natural Sciences
- **Department:** Electrical and Electronics Engineering
- **Course:** `E2E350` — Power Electronics
- **Author:** Hassan Hatem Mohamedelamin Hassan (`@HassanHatem7`)
