# P&O MPPT-Based Solar PV System Using a DC–DC Boost Converter

![MATLAB](https://img.shields.io/badge/Environment-MATLAB%20%7C%20Simulink-orange)
![MPPT](https://img.shields.io/badge/Control-P%26O%20MPPT-blue)
![Converter](https://img.shields.io/badge/Converter-Boost-green)

A MATLAB/Simulink simulation of a solar photovoltaic (PV) system using a **Perturb and Observe (P&O) maximum power point tracking controller** and a DC–DC boost converter. The controller adjusts the PV operating-voltage reference based on measured PV voltage and power, while a PI controller and PWM signal regulate the converter.

![Simulink model](docs/images/model.png)

## Features

- Solar PV array model with configurable irradiance and temperature.
- P&O algorithm for tracking the maximum power point (MPP).
- PI control and PWM-based switching of the boost converter.
- PV-side and converter-output voltage, current, and power monitoring.
- MATLAB Live Script for boost-converter design calculations.

## Working Principle

PV output power changes with irradiance, temperature, and the operating point. The P&O controller perturbs the PV-voltage reference and observes the resulting power change. If power increases, it continues in the same direction; otherwise, it reverses the perturbation. The PI controller compares the reference with measured PV voltage and adjusts the PWM command to control the boost converter.

The measured PV power is:

\[
P_{PV}=V_{PV}\times I_{PV}
\]

## System Architecture

```mermaid
flowchart LR
    A[PV Array] --> B[Boost Converter] --> C[DC Output / Load]
    A -. Vpv, Ipv .-> D[P&O MPPT]
    D --> E[PV Voltage Reference]
    E --> F[PI Controller]
    F --> G[PWM Generator]
    G -. Gate Signal .-> B
```

## Model Specifications

| Parameter | Configured / design value |
|---|---:|
| PV module | SunPower SPR-445J-WHT-D |
| Modules in series | 5 |
| Parallel strings | 1,349 |
| Irradiance input | 1,000 W/m² |
| Temperature input | 25 °C |
| Boost-converter input voltage | 383.5 V |
| Target output voltage | 600 V |
| Design output power | 3,001,000 W |
| Switching frequency | 10 kHz |
| Calculated duty ratio | 36.08% |
| Calculated inductance | 176.84 µH |
| Calculated capacitance | 30.08 mF |
| P&O perturbation magnitude | 0.01 |
| MPPT reference limits | 350–400 V |

> Values above are model settings or calculations from `BoostConverterDesign.mlx`; they are not claims of experimentally measured performance. The PV module configuration and converter design target are simulation-scale values.

## Simulation Results

### 1. Simulink Model

*Complete Simulink model overview.*

![Complete Simulink model](docs/images/model.png)

### 2. PV Waveforms

*PV array voltage, current, and power versus time.*

<!-- Save the exported PV scope screenshot as docs/images/pv_waveforms.png -->
![PV voltage, current, and power waveforms](docs/images/pv_waveforms.png)

### 3. Converter Output Waveforms

*Boost-converter output voltage, current, and power versus time.*

<!-- Save the exported output scope screenshot as docs/images/output_waveforms.png -->
![Output voltage, current, and power waveforms](docs/images/output_waveforms.png)

**Simulation results:** Add measured steady-state values, ripple, settling time, and MPPT tracking performance after running the model. Do not treat the design targets above as simulated results.

## Run the Simulation

1. Open MATLAB and set this folder as the current working directory.
2. Run `BoostConverterDesign.mlx` to define the converter parameters in the workspace.
3. Open `SolarMPPT.slx` and run the simulation.
4. Inspect the PV-side and output scopes, then export the three screenshots to `docs/images/` using the filenames above.

If the model uses `PIControllerTuner.mat` in your local copy, include that file in the repository as well.

## Repository Structure

```text
SolarMPPT/
├── README.md
├── .gitignore
├── .gitattributes
├── BoostConverterDesign.mlx
├── SolarMPPT.slx
├── docs/
│   └── images/
│       ├── model.png
│       ├── pv_waveforms.png
│       └── output_waveforms.png
└── results/
```

## Conclusion

This project demonstrates the integration of a P&O MPPT controller and a PWM-controlled boost converter in MATLAB/Simulink. It provides a simulation framework for studying PV maximum-power tracking and DC voltage step-up conversion. Future work can include testing under changing irradiance and temperature, comparing MPPT algorithms, tuning the controller, and validating the design with hardware.

---

**Tools:** MATLAB | Simulink | Power Electronics | Solar PV | MPPT
