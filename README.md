# CMOS VLSI Labs – 90 nm

Lab work from an Introduction to VLSI course: transistor-level design and simulation of CMOS circuits in a 90 nm process, from single-device characterization to inverters, oscillators, amplifier stages and current mirrors.

## Labs

| # | Lab | Topics |
|---|---|---|
| 01 | [MOSFET DC Characterization & Short-Channel Effects](./mosfet-dc-characterization-01) | I–V characteristics, threshold-voltage extraction, output resistance and channel-length modulation, short- vs. long-channel devices (DIBL, velocity saturation, mobility degradation) |
| 02 | [CMOS Inverter, Ring Oscillator & Common-Source Loads](./inverter-ring-oscillator-cs-amps-02) | Inverter sizing and VTC, delay and equivalent-resistance extraction, fan-out, 2 GHz ring-oscillator design, power and temperature dependence, gain–bandwidth trade-offs of CS amplifier loads |
| 03 | [Current Mirrors: Simple, Cascode & High-Swing](./current-mirrors-03) | Copy accuracy, output resistance, headroom and compliance voltage, Monte Carlo mismatch analysis, Pelgrom-based sizing |

Each lab folder contains its own README with a summary of the key results, and the full lab report (in Hebrew).

## Technology & Tools

- **Process:** gpdk090 (90 nm CMOS), VDD = 1.0 V
- **Design:** Cadence Virtuoso Schematic Editor
- **Simulation:** Spectre, via ADE Explorer and ADE Assembler (DC, transient and AC analyses, parametric sweeps, corners, Monte Carlo)
- **Waveforms:** ViVA (Virtuoso Visualization & Analysis)

## Repository Structure

```
cmos-vlsi-labs-90nm/
├── README.md
├── mosfet-dc-characterization-01/
├── inverter-ring-oscillator-cs-amps-02/
└── current-mirrors-03/
```
