# P&O MPPT-Based Solar PV System Using a DC–DC Boost Converter

<p align="left">
  <img src="https://img.shields.io/badge/Environment-MATLAB%20%7C%20Simulink-orange?style=flat-square" alt="MATLAB and Simulink">
  <img src="https://img.shields.io/badge/MPPT-Perturb%20%26%20Observe-blue?style=flat-square" alt="P&O MPPT">
  <img src="https://img.shields.io/badge/Converter-DC--DC%20Boost-green?style=flat-square" alt="DC-DC Boost Converter">
  <img src="https://img.shields.io/badge/Domain-Power%20Electronics-informational?style=flat-square" alt="Power Electronics">
</p>

A MATLAB/Simulink-based simulation of a solar photovoltaic (PV) system using a **Perturb and Observe (P&O) Maximum Power Point Tracking (MPPT) controller** and a **DC–DC boost converter**. The P&O algorithm adjusts the PV voltage reference, while a PI controller and PWM generator regulate the converter switching.

---

## Project Overview

The project models a PV array connected to a DC load through a controlled boost converter. Since the PV array's output varies with irradiance, temperature and operating voltage, an MPPT controller is used to keep the array operating near its maximum power point (MPP).

### Key Features

- Solar PV array modelling in MATLAB/Simulink.
- P&O-based maximum power point tracking.
- PV voltage-reference regulation using a PI controller.
- PWM-based switching control of a DC–DC boost converter.
- Monitoring of PV-side and converter-output voltage, current and power.
- Boost-converter component sizing using a MATLAB Live Script.

---

## Simulink Model

<p align="center">
  <img src="https://github.com/harshakvp/SolarMPPT/blob/20850cb9f3dfd390e0f00f84c765e097814ac932/Figures/model.png" width="900">
</p>

<p align="center"><em>Fig. 1. Complete MATLAB/Simulink model of the P&O MPPT-based solar PV system.</em></p>

---

## System Flowchart

<p align="center">
  <img src="https://github.com/harshakvp/SolarMPPT/blob/20850cb9f3dfd390e0f00f84c765e097814ac932/Figures/system_flowchart.png" width="900">
</p>

<p align="center"><em>Fig. 2. System-level flowchart showing the PV power path and MPPT-based converter control path.</em></p>

---

## Working Principle

The PV array voltage and current are measured and used to calculate the instantaneous PV power:

$$
P_{PV}(k) = V_{PV}(k) \times I_{PV}(k)
$$

The P&O controller compares the present measurements with the previous sample:

$$
\Delta P = P_{PV}(k) - P_{PV}(k-1)
$$

$$
\Delta V = V_{PV}(k) - V_{PV}(k-1)
$$

Based on the signs of $\Delta P$ and $\Delta V$, the algorithm determines whether to increase or decrease the PV voltage reference. This iterative perturbation moves the operating point towards the maximum power point.

The updated voltage reference is compared with the measured PV voltage. A PI controller processes the voltage error and provides the control signal to the PWM generator. The PWM pulses drive the boost-converter switch.

The boost converter steps up the PV-side DC voltage and supplies the connected DC load. Output voltage, current and power are monitored independently.

---

## System Architecture

The system consists of the following functional blocks:

- **PV generation:** PV array receives irradiance and temperature inputs and produces DC electrical power.
- **Sensing:** PV voltage and current are measured for power calculation and MPPT operation.
- **MPPT control:** The P&O algorithm updates the PV voltage reference based on changes in PV voltage and power.
- **Voltage control:** A PI controller regulates the PV voltage towards the MPPT reference.
- **PWM generation:** The controller output is used to generate switching pulses.
- **Power conversion:** The boost converter steps up the PV voltage and supplies the DC load.
- **Output monitoring:** Converter output voltage, current and power are measured.

---

## Model Parameters

| Parameter | Value |
|---|---:|
| PV module | SunPower SPR-445J-WHT-D |
| Number of modules in series | 5 |
| Number of parallel strings | 1,349 |
| Irradiance | 1,000 W/m² |
| Temperature | 25 °C |
| Module voltage at MPP | 76.7 V |
| Module current at MPP | 5.8 A |
| PV-side design voltage | 383.5 V |
| Target output voltage | 600 V |
| Design output power | 3,001,000 W |
| Switching frequency | 10 kHz |
| Calculated duty ratio | 0.36083 |
| Calculated inductance | 176.84 µH |
| Calculated capacitance | 30.079 mF |
| P&O perturbation setting | 0.01 |
| PV voltage-reference limits | 350–400 V |
| Simulation stop time | 5 s |

*The values above reflect the supplied design-script calculations and model settings. They are simulation design values, not experimentally measured results or a claim of a physically implemented 3 MW system.*

---

## Boost Converter Design

For an ideal boost converter operating in continuous conduction mode, the voltage conversion ratio is:

$$
V_{out} = \frac{V_{in}}{1-D}
$$

The duty ratio is:

$$
D = 1-\frac{V_{in}}{V_{out}}
$$

The output current and equivalent resistive load are calculated as:

$$
I_{out} = \frac{P_{out}}{V_{out}}
$$

$$
R_{load} = \frac{V_{out}^{2}}{P_{out}}
$$

The inductor sizing relationship used in the design script is:

$$
L = \frac{V_{in}(V_{out}-V_{in})}
{\Delta I_L f_s V_{out}}
$$

The output capacitor is estimated using:

$$
C = \frac{I_{out}D}{f_s\Delta V_{out}}
$$

where:

- $V_{in}$ and $V_{out}$ are converter input and output voltages.
- $D$ is the duty ratio.
- $f_s$ is the switching frequency.
- $\Delta I_L$ is the inductor-current ripple.
- $\Delta V_{out}$ is the output-voltage ripple.

---

## Simulation Results

### PV Voltage, Current and Power

<p align="center">
  <img src="https://github.com/harshakvp/SolarMPPT/blob/20850cb9f3dfd390e0f00f84c765e097814ac932/Figures/pv_waveforms.png" width="900">
</p>

<p align="center"><em>Fig. 3. Simulated PV array voltage, current and power waveforms.</em></p>

### Converter Output Voltage, Current and Power

<p align="center">
  <img src="https://github.com/harshakvp/SolarMPPT/blob/20850cb9f3dfd390e0f00f84c765e097814ac932/Figures/output_waveforms.png" width="900">
</p>

<p align="center"><em>Fig. 4. Simulated boost-converter output voltage, current and power waveforms.</em></p>

*Insert the exported simulation plots at the paths shown above. Numerical performance claims should be added only after verifying the corresponding simulation measurements.*

---

## Running the Simulation

1. Open MATLAB and set the project directory as the current working folder.
2. Open and run `BoostConverterDesign.mlx` to initialize the converter design variables.
3. Open `SolarMPPT.slx`.
4. Run the Simulink model.
5. Inspect the PV-side and converter-output scopes.
6. Export the required plots to `docs/images/`.

If the Simulink model requires `PIControllerTuner.mat`, place that file in the project directory before running the model.

---

## Repository Structure

```text
SolarMPPT/
│
├── README.md
├── .gitignore
├── SolarMPPT.slx
├── BoostConverterDesign.mlx
├── PIControllerTuner.mat
│
├── docs/
│   └── images/
│       ├── model.png
│       ├── system_flowchart.png
│       ├── pv_waveforms.png
│       └── output_waveforms.png
│
└── results/
```

---

## Future Improvements

- Evaluate MPPT performance under changing irradiance and temperature.
- Tune the P&O perturbation step and PI-controller parameters.
- Compare P&O with other MPPT techniques.
- Study converter efficiency and dynamic response.
- Validate the design using a hardware prototype.

---

## Tools Used

- MATLAB
- Simulink
- Simscape Electrical
- MATLAB Live Editor
- Git and GitHub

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

Feel free to open an issue, suggest improvements, or reach out if you have any questions or feedback regarding this project.

---

This repository is maintained as part of my learning journey in power electronics, renewable energy systems, and MATLAB/Simulink-based modelling. Feel free to explore the project and use it as a reference for similar solar PV and MPPT applications.
