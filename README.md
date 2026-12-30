# Solar PV System with P&O-Based MPPT and DC–DC Boost Converter

<p align="left">
  <img src="https://img.shields.io/badge/Simulation-MATLAB%20%7C%20Simulink-orange?style=flat-square" alt="MATLAB and Simulink">
  <img src="https://img.shields.io/badge/MPPT-Perturb%20%26%20Observe-blue?style=flat-square" alt="Perturb and Observe MPPT">
  <img src="https://img.shields.io/badge/Converter-DC--DC%20Boost-green?style=flat-square" alt="DC–DC boost converter">
  <img src="https://img.shields.io/badge/Domain-Power%20Electronics-informational?style=flat-square" alt="Power electronics">
</p>

A MATLAB/Simulink simulation of a photovoltaic (PV) system using a **Perturb and Observe (P&O) maximum power point tracking controller** and a **PWM-controlled DC–DC boost converter**. The P&O algorithm updates the PV voltage reference, while a PI controller and PWM generator regulate the converter switch to transfer power to a DC load.

---

## Simulation Model

<p align="center">
  <img src="docs/images/model.png" alt="Complete Solar MPPT Simulink model" width="900">
</p>

*Fig. 1. Complete MATLAB/Simulink model of the P&O MPPT-based solar PV system.*

---

## Overview

The electrical power produced by a PV array depends on solar irradiance, temperature and its operating point. Since the PV array has a nonlinear voltage–current characteristic, it must be operated near its **maximum power point (MPP)** to extract the available power effectively.

This project implements the P&O algorithm to track the MPP. The generated PV voltage reference is compared with the measured PV voltage; a PI controller processes the error and a PWM generator provides the switching signal for the boost converter.

### Key Features

- SunPower SPR-445J-WHT-D PV module model.
- P&O-based maximum power point tracking.
- PI-based PV voltage regulation.
- PWM-controlled DC–DC boost converter.
- PV-side voltage, current and power monitoring.
- Converter-output voltage, current and power monitoring.
- MATLAB Live Script for boost-converter design calculations.

---

## System Flowchart

<p align="center">
  <img src="docs/images/system_flowchart.png" alt="System-level flowchart of the P&O MPPT solar PV system" width="900">
</p>

*Fig. 2. System-level flowchart showing the PV power path and the MPPT-based converter control path.*

---

## Working Principle

The PV array voltage and current are measured and used to calculate instantaneous PV power:

\[
P_{PV}(k)=V_{PV}(k)\,I_{PV}(k)
\]

The P&O controller compares the present measurements with the previous sample:

\[
\Delta P=P_{PV}(k)-P_{PV}(k-1)
\]

\[
\Delta V=V_{PV}(k)-V_{PV}(k-1)
\]

Based on the signs of \(\Delta P\) and \(\Delta V\), the algorithm decides whether to increase or decrease the PV voltage reference. This iterative perturbation moves the operating point towards the MPP. The updated reference is compared with the measured PV voltage, and the PI controller generates the control signal for the PWM block. The PWM pulses drive the boost-converter switch.

The boost converter raises the PV-side DC voltage to the required output level and supplies the connected DC load. Output voltage, current and power are monitored independently.

---

## System Parameters

### PV Array and Simulation Settings

| Parameter | Value |
|---|---:|
| PV module | SunPower SPR-445J-WHT-D |
| Module maximum power, \(P_m\) | 444.86 W |
| Module voltage at MPP, \(V_m\) | 76.7 V |
| Module current at MPP, \(I_m\) | 5.8 A |
| Modules connected in series, \(N_s\) | 5 |
| Parallel strings, \(N_p\) | 1,349 |
| Irradiance | 1,000 W/m² |
| Temperature | 25 °C |
| Nominal array MPP voltage from module data | 383.5 V |
| P&O perturbation signal | 0.01 |
| PV voltage-reference limits | 350–400 V |
| PI proportional gain, \(K_p\) | 0 |
| PI integral gain, \(K_i\) | 0.1428736 |
| Simulation stop time | 5 s |

### Boost Converter Design Specifications

| Parameter | Value |
|---|---:|
| Design input voltage, \(V_{in}\) | 383.5 V |
| Target output voltage, \(V_{out}\) | 600 V |
| Design output power, \(P\) | 3,001,000 W |
| Switching frequency, \(f_s\) | 10 kHz |
| Assumed output-voltage ripple | 1% |
| Calculated duty ratio, \(D\) | 0.36083 (36.08%) |
| Calculated output current, \(I_{out}\) | 5,001.67 A |
| Calculated load resistance, \(R_{load}\) | 0.11996 Ω |
| Calculated inductor-current ripple, \(\Delta I_L\) | 78.25 A |
| Calculated inductance, \(L\) | 176.84 µH |
| Calculated capacitance, \(C\) | 30.079 mF |

*The values above are taken from the supplied model settings and `BoostConverterDesign.mlx`. The 3.001 MW value is a simulation design input, not a measured or hardware-validated rating. The configured PV module data give approximately 3.00058 MW at the module MPP for 5 series modules and 1,349 parallel strings; the converter script uses 3.001 MW as its design power.*

---

## Boost Converter Design Equations

For an ideal boost converter operating in continuous-conduction mode, the voltage conversion ratio is:

\[
V_{out}=\frac{V_{in}}{1-D}
\qquad\Rightarrow\qquad
D=1-\frac{V_{in}}{V_{out}}
\]

The output current and equivalent load resistance are:

\[
I_{out}=\frac{P}{V_{out}}
\qquad
R_{load}=\frac{V_{out}^{2}}{P}
\]

The design script specifies the inductor-current ripple as:

\[
\Delta I_L=0.01\,I_{out}\left(\frac{V_{out}}{V_{in}}\right)
\]

The inductance and output capacitance are calculated using:

\[
L=\frac{V_{in}(V_{out}-V_{in})}{\Delta I_L\,f_s\,V_{out}}
\]

\[
C=\frac{I_{out}D}{f_s\,\Delta V_{out}}
\]

where \(D\) is the duty ratio, \(f_s\) is the switching frequency and \(\Delta V_{out}\) is the permitted output-voltage ripple.

---

## Simulation Results

### PV Waveforms

<p align="center">
  <img src="docs/images/pv_waveforms.png" alt="PV voltage, current and power waveforms" width="900">
</p>

*Fig. 3. Simulated PV voltage, current and power waveforms.*

### Converter Output Waveforms

<p align="center">
  <img src="docs/images/output_waveforms.png" alt="Boost converter output voltage, current and power waveforms" width="900">
</p>

*Fig. 4. Simulated boost-converter output voltage, current and power waveforms.*

> Replace the image placeholders with exported simulation figures. Add numerical observations such as settling time, steady-state ripple and tracked power only after verifying them from the simulation data.

---

## Running the Simulation

1. Open MATLAB and set the repository directory as the current working folder.
2. Run `BoostConverterDesign.mlx` to calculate the boost-converter design variables.
3. Open `SolarMPPT.slx` in Simulink.
4. Run the simulation and inspect the PV-side and converter-output scopes.
5. Export the model screenshot and waveform figures into `docs/images/`.

If the model or associated workflow requires `PIControllerTuner.mat`, place the file in the project directory and include it in the repository.

---

## Repository Structure

```text
SolarMPPT/
├── README.md
├── .gitignore
├── .gitattributes
├── SolarMPPT.slx
├── BoostConverterDesign.mlx
├── PIControllerTuner.mat       # Include if required by the model
├── docs/
│   └── images/
│       ├── model.png
│       ├── system_flowchart.png
│       ├── pv_waveforms.png
│       └── output_waveforms.png
└── results/                    # Optional exported simulation data
```

---

## Future Scope

- Evaluate MPPT performance under changing irradiance and temperature.
- Tune the P&O perturbation step and PI controller gains.
- Compare P&O with alternative MPPT algorithms.
- Quantify tracking efficiency, settling time and steady-state oscillation.
- Validate the converter design at a practical power level and progress towards hardware implementation.

---

## Tools Used

- MATLAB
- Simulink
- MATLAB Live Editor
- Power Electronics and Solar PV Modelling

---

## Author

### Harshak V P

Electrical and Electronics Engineering Undergraduate  
Vellore Institute of Technology (VIT), Vellore

#### Areas of Interest

- Embedded Systems
- Power Electronics
- Electric Drives
- PCB Design
- Internet of Things (IoT)
- Machine Learning Applications in Engineering

#### Connect

- **GitHub:** [harshakvp](https://github.com/harshakvp)
- **LinkedIn:** [Harshak V P](https://www.linkedin.com/in/harshakvp/)
- **Portfolio:** [harshakvp.dev](https://chain-science-5eb.notion.site/HARSHAK-V-P-4f4889ae8ebf4c05a5790637c39213ba)
- **Email:** [harshakvp.contact@gmail.com](mailto:harshakvp.contact@gmail.com)

Feel free to open an issue, suggest improvements, or reach out with questions or feedback regarding this project.

---

This repository is maintained as part of my learning journey in power electronics, renewable energy systems and simulation-based engineering. Feel free to explore the project and use it as a reference for related solar PV and MPPT studies.
