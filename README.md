# ED2 Design Project — CMOS Op-Amp (Miller & Lead Compensation)

This repository contains our **Electronics Design 02 (ED2)** analog IC design exercise: a CMOS operational amplifier designed and verified in **Cadence Virtuoso / Spectre**, with two compensation approaches:
- **Miller compensation**
- **Lead compensation**

The goal was to connect **hand calculations** with **simulation results** and verify key op-amp performance metrics (gain, stability, speed, and common-mode ranges) using the provided testbenches.

---

## Why this project is useful
- Shows a complete **end-to-end analog IC workflow**: design → biasing → compensation → verification.
- Includes repeatable **simulation procedures** (DC, AC/Bode, step response, ICMR/OCMR).
- Useful as a reference for learning **stability (phase margin), GBW, slew rate, and settling time** in practical op-amp design.

---

## What’s included in this repo
### Report
- `ED2_Project_Submission_Arafat_Miah_2512200.pdf`  
  Final submission report with schematics, hand calculations, and measured simulation results.

### Simulation instruction PDFs (provided by the course)
- `dc_eng_2025_V1.pdf` — DC operating point setup
- `boode_eng_2025_V1.pdf` — open-loop Bode/AC testbench (LC feedback) and PM/GBW extraction
- `step_resp_2025_V1.pdf` — step response, settling time, slew rate (with 5 pF load)
- `cm_in_eng_2025_V1.pdf` — input common-mode range (ICMR) testbench
- `cm_out_eng_2025_V1.pdf` — output common-mode range (OCMR) testbench (inverting gain ≈ −10)

---

## Key results (from the report)
### Miller-compensated op-amp (simulation)
- Open-loop gain: **65.7 dB**
- Phase margin: **64°**
- GBW (unity gain frequency): **7.26 MHz**
- Dominant pole (f−3dB): **3.98 kHz**
- Slew rate: **4.9 V/µs**
- Settling time: **316.59 ns**
- Input CM range: **0.217 – 2.2 V**
- Output CM range: **0.4 – 2.7 V**

### Lead-compensated op-amp (simulation)
- Open-loop gain: **65.6488 dB**
- Phase margin: **90°**
- GBW (unity gain frequency): **8.7 MHz**
- Dominant pole (f−3dB): **3.97 kHz**
- Slew rate: **5.07 V/µs**
- Settling time: **261.8 ns**

> Full hand-calculation vs simulation comparison tables are in the report.

---

## Getting started (how to reproduce the sims)
**Requirements**
- Cadence Virtuoso + ADE (Assembler/Explorer/XL)
- Spectre simulator
- `analogLib` components (vdd/gnd, sources, R/C/L, etc.)

**Important setup notes (as used in the course handouts)**
- Use **3 V supply**
- Use the same **vdd/gnd symbols** as your op-amp schematic
- Use the provided testbench styles (voltage follower, LC-feedback, inverting amp)

### 1) DC operating point
Follow: `dc_eng_2025_V1.pdf`  
Run a DC operating point simulation and verify node voltages and device regions.

### 2) Open-loop AC (Bode): gain, f−3dB, GBW, phase margin
Follow: `boode_eng_2025_V1.pdf`  
Use the **LC-feedback** testbench:
- DC behaves like a follower (bias is correct)
- High frequency behaves like open-loop
Measure: **A0, f−3dB, GBW, PM**

### 3) Step response: slew rate & settling time
Follow: `step_resp_2025_V1.pdf`  
Voltage follower with a fast input step and **5 pF load**. Measure:
- **Slew rate** from the linear ramp region (ΔV/Δt)
- **Settling time** (time to stay within target error band)

### 4) Input common-mode range (ICMR)
Follow: `cm_in_eng_2025_V1.pdf`  
Sweep input DC from 0–3 V in follower configuration and observe where:
- output deviates from input, and/or
- bias current conditions indicate transistors leaving saturation

### 5) Output common-mode range (OCMR)
Follow: `cm_out_eng_2025_V1.pdf`  
Use inverting amplifier (gain ≈ −10) to sweep output while keeping input stage valid.

---

## Team & acknowledgements
This was completed as a **team submission** (group work), which reflects typical professional engineering workflow.

- **Arafat Miah** (2512200)
- **Mohammad Ammar Abdur Rahman Khan** (2509732)

Course staff:
- Supervisor: Ilkka Nissinen
- Assistant: Ara Assim

---

## Academic integrity note
This repository is shared for documentation and learning. If you are currently taking ED2 (or a similar course), follow your course rules and do not copy designs or reports for graded submissions.
