# High-Gain DC-DC Converter Design and Control for PV Applications

Research internship project at **NIT Delhi** (Department of Electrical Engineering) under **Dr. Amit Kumar Singh**, focused on a non-isolated high-gain DC-DC converter with a Voltage Multiplier Cell (VMC) and closed-loop discrete $PI(z)$ control for solar PV and EV charging applications.

## Repository Contents
- `open-loop-converter.slx` — Open-loop MATLAB/Simulink model with fixed DC input
- `closed-loop-pi-converter.slx` — Closed-loop MATLAB/Simulink model with dynamic PV source ($V_{pv} = 120 - 0.667 I_{in}$), discrete $PI(z)$ controller ($K_p = 0.0001$, $K_i = 0.008$), and 10 kHz PWM switching
- `241230045_report.pdf` — Complete research internship report (mathematical derivations, CCM/DCM analysis, stability margins, and simulation results)
- `high-gain-converter-presentation.pdf` — Project presentation slides

## Key Highlights
- **Switching frequency & solver:** 10 kHz PWM with discrete fixed-step solver ($1\ \mu\text{s}$)
- **Closed-loop performance:** Regulates output voltage around ~600 V range with a phase margin of $54.4^\circ$ and high efficiency across tested load levels
