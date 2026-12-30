# SolarMPPT




\


### Perturb and Observe (P&O) MPPT-Based Solar PV System Using a DC–DC Boost Converter

A MATLAB/Simulink-based solar photovoltaic system implementing a **Perturb and Observe (P&O) Maximum Power Point Tracking algorithm** with a closed-loop PI-controlled DC–DC boost converter. The system tracks the PV array's maximum power point by adjusting its voltage reference and regulates the converter through PWM switching.

---

## Simulation Model

\<p align="center">   \<img src="docs/images/model.png" alt="Solar MPPT Simulink Model" width="900"> \</p>

*Fig. 1. Complete MATLAB/Simulink model of the P&O MPPT-based solar PV system.*

---

## Features

- Solar PV array modelling using MATLAB/Simulink.
- Perturb and Observe (P&O) MPPT algorithm.
- Closed-loop PV voltage regulation using a PI controller.
- PWM-based boost converter switching.
- DC voltage step-up conversion.
- PV-side voltage, current and power monitoring.
- Converter output voltage, current and power monitoring.
- Parametric boost converter design calculations.

---

## System Flowchart

\<p align="center">   \<img src="docs/images/system_flowchart.png" alt="System-level flowchart of the P&O MPPT solar PV system" width="850"> \</p>

*Fig. 2. System-level flowchart illustrating the PV power path and MPPT-based converter control path.*

---

## Working Principle

The PV array voltage and current are measured and used to calculate instantaneous PV power:

$$
P\_{PV}(k) = V\_{PV}(k) \times I\_{PV}(k)
$$

The P&O controller compares the present measurements with the previous sample:

$$
\Delta P = P\_{PV}(k) - P\_{PV}(k-1)
$$

$$
\Delta V = V\_{PV}(k) - V\_{PV}(k-1)
$$

Based on the signs of $\Delta P$ and $\Delta V$, the algorithm determines whether to increase or decrease the PV voltage reference.

The updated reference is compared with the measured PV voltage. A PI controller processes the voltage error and generates the control signal for the PWM generator. The PWM pulses control the switching operation of the boost converter.

The boost converter steps up the PV-side DC voltage and supplies the connected DC load. Output voltage, current and power are monitored independently.

---

## System Specifications

### PV Array Parameters

| Parameter                       |                   Value |
| :------------------------------ | ----------------------: |
| PV Module                       | SunPower SPR-445J-WHT-D |
| Modules in Series               |                       5 |
| Parallel Strings                |                   1,349 |
| Solar Irradiance                |              1,000 W/m² |
| Operating Temperature           |                   25 °C |
| Module Voltage at MPP           |                  76.7 V |
| Module Current at MPP           |                   5.8 A |
| Calculated Array Voltage at MPP |                 383.5 V |

### Boost Converter Parameters

| Parameter                   |       Value |
| :-------------------------- | ----------: |
| Input Voltage               |     383.5 V |
| Target Output Voltage       |       600 V |
| Design Output Power         | 3,001,000 W |
| Switching Frequency         |      10 kHz |
| Duty Cycle                  |     0.36083 |
| Inductance                  |   176.84 µH |
| Output Capacitance          |   30.079 mF |
| P&O Perturbation Step       |        0.01 |
| PV Voltage Reference Limits |   350–400 V |
| Simulation Time             |         5 s |

*Note: Values represent the configured simulation and design calculations, not experimentally validated hardware ratings or measured performance.*

---

## Boost Converter Design

The boost converter is designed using the following ideal continuous-conduction-mode relationships.

**Voltage Gain**

$$
V\_{out} = \frac{V\_{in}}{1-D}
$$

**Duty Cycle**

$$
D = 1-\frac{V\_{in}}{V\_{out}}
$$

**Output Current**

$$
I\_{out} = \frac{P\_{out}}{V\_{out}}
$$

**Equivalent Load Resistance**

$$
R\_{load} = \frac{V\_{out}^{2}}{P\_{out}}
$$

**Inductor Design**

$$
\Delta I_L = 0.01 I\_{out}
\left(\frac{V\_{out}}{V\_{in}}\right)
$$

$$
L = \frac{V\_{in}(V\_{out}-V\_{in})}
{\Delta I_L f_s V\_{out}}
$$

**Output Capacitor Design**

$$
\Delta V\_{out} = 0.01 V\_{out}
$$

$$
C = \frac{I\_{out}D}{f_s\Delta V\_{out}}
$$

Where:

- $V\_{in}$ – Input voltage
- $V\_{out}$ – Output voltage
- $D$ – Duty cycle
- $f_s$ – Switching frequency
- $L$ – Boost inductor
- $C$ – Output capacitance
- $\Delta I_L$ – Inductor current ripple
- $\Delta V\_{out}$ – Output voltage ripple

---

## Simulation Results

### PV Waveforms

\<p align="center">   \<img src="docs/images/pv_waveforms.png" alt="PV Voltage, Current and Power Waveforms" width="850"> \</p>

*Fig. 3. Simulated PV array voltage, current and power waveforms.*

### Boost Converter Output Waveforms

\<p align="center">   \<img src="docs/images/output_waveforms.png" alt="Boost Converter Output Voltage, Current and Power Waveforms" width="850"> \</p>

*Fig. 4. Simulated boost converter output voltage, current and power waveforms.*

---

## Running the Simulation

1. Open MATLAB and navigate to the project directory.
2. Execute `BoostConverterDesign.mlx` to initialize the converter design parameters.
3. Open `SolarMPPT.slx`.
4. Run the Simulink simulation.
5. Observe the PV-side and converter output waveforms.

**Software Requirements:**

- MATLAB
- Simulink
- Simscape Electrical (if required by the model)

---

## Repository Structure

```text
SolarMPPT/
│
├── README.md
├── .gitignore
│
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

- Performance evaluation under varying irradiance and temperature.
- Optimization of P&O perturbation step size.
- PI controller tuning and dynamic response improvement.
- Comparison with Incremental Conductance and other MPPT algorithms.
- Converter efficiency and ripple analysis.
- Hardware implementation using a microcontroller-based MPPT controller.

---

## Tools Used

- MATLAB
- Simulink
- Simscape Electrical
- Power Electronics
- Solar Photovoltaic Systems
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
- **Email:** [harshakvp.contact@gmail.com](mailto\:harshakvp.contact@gmail.com)

Feel free to open an issue, suggest improvements, or reach out if you have any questions or feedback regarding this project.

---

This repository is maintained as part of my learning journey in power electronics, renewable energy systems, and simulation-based engineering. Feel free to explore the project, review the implementation, and use it as a reference for similar solar PV and MPPT applications.
