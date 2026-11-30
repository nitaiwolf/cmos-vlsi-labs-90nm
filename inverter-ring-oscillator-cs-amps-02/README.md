# Lab 02 – CMOS Inverter, Ring Oscillator & Common-Source Loads

Characterization of a CMOS inverter in a 90 nm process, design of a 2 GHz ring oscillator, and a comparison of four common-source amplifier load types.

**Tools:** Cadence Virtuoso IC23.1 (Schematic Editor, ADE Explorer / Assembler), Spectre, gpdk090 (90 nm), VDD = 1.0 V

## Repository Structure

```
lab02-inverter-ring-oscillator-cs-amps/
├── README.md
├── report/      Full lab report (PDF)
└── figures/     Schematics and simulation plots
```

## Part A – Inverter Characterization

- Sized the PMOS for symmetric switching (tr = tf) under fan-out-of-1 load: **Wp/Wn = 2.43** (Wp = 584 nm, Wn = 240 nm)
- Switching threshold **VM = 482.9 mV**; load-inverter gate capacitance **Cgg = 1.52 fF**
- Maximum fan-out for tr, tf ≤ 40 ps: **k = 2**
- Extracted the equivalent resistance and self-capacitance from linear fits of tr/tf and tp versus CL, and compared them with the hand formula Req ≈ 3VDD / (4·ID,sat)

| | Req from tr/tf | Req from tp | Req from 3VDD/(4·ID,sat) |
|---|---|---|---|
| PMOS | 2.95 kΩ | 4.68 kΩ | 4.30 kΩ |
| NMOS | 3.22 kΩ | 5.01 kΩ | 4.61 kΩ |

- FO1 propagation delay **tp = 13.9 ps**; a realistic input edge adds ~2.8 ps (~20%) compared with an ideal step. The input slope shifts the intercept of tp(CL), not its slope.

## Part B – Ring Oscillator (target: 2 GHz)

- Hand design using tp = 0.69·Reff·(Cself + Cin + C), followed by tuning in simulation
- **Final design:** N = 5 stages, C = 6.70 fF per stage → **fosc = 2.0001 GHz**, duty cycle 49.7%

| Design | N | C per stage | fosc | Ring supply current |
|---|---|---|---|---|
| Few heavy stages | 3 | 13.36 fF | 2.000 GHz | 101.3 µA |
| **Main design** | **5** | **6.70 fF** | **2.000 GHz** | **102.9 µA** |
| Many light stages | 11 | 1.40 fF | 2.003 GHz | 104.6 µA |

- Temperature coefficient: **−0.315 %/°C** (2.53 GHz at −40 °C → 1.49 GHz at 125 °C). Mobility degradation dominates over the decrease in threshold voltage.

## Part C – Common-Source Amplifier Loads

Input transistor W/L = 10 µm / 1 µm, ID = 50 µA, CL = 100 fF.

| Load | \|Av\| | f−3dB | GBW | Output swing |
|---|---|---|---|---|
| (a) Resistor 10 kΩ | 4.74 | 152 MHz | 720 MHz | 952 mV |
| (b) Resistor + 2 kΩ degeneration | 2.28 | 147 MHz | 336 MHz | 792 mV |
| (c) Diode-connected PMOS | 1.38 | 492 MHz | 679 MHz | 777 mV |
| (d) PMOS current source | 18.61 | 37.6 MHz | 700 MHz | 969 mV |

The gain-bandwidth product is roughly constant (~700 MHz ≈ gm / 2πCout) for every load except the degenerated stage, where source degeneration reduces the effective gm. No single load is best overall: higher gain comes at the cost of bandwidth.
