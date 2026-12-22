# Lab 03 – Current Mirrors: Simple, Cascode & High-Swing Cascode

Comparison of three NMOS current mirrors in a 90 nm process: accuracy, output resistance, headroom and random mismatch.

**Tools:** Cadence Virtuoso IC23.1 (ADE Assembler), Spectre, gpdk090, VDD = 1.0 V

## Key Results (IREF = 100 µA, 1:1, W/L = 4 µm / 400 nm)

| Mirror | Error at VDD | ROUT at VDD | VR50 | Mismatch σ |
|---|---|---|---|---|
| Simple | 9.37 % | 57.7 kΩ | 0.294 V | 3.38 % |
| Cascode | 0.0015 % | 2.09 MΩ | 0.761 V | 3.11 % |
| High-swing cascode | 0.99 % | 1.04 MΩ | 0.592 V | 2.79 % |

VR50 is the lowest output voltage at which ROUT is at least half of its value at VDD.

- The high-swing bias keeps ROUT high down to an output voltage about 0.17 V lower than the plain cascode.
- Cascoding removes the systematic error but barely reduces the random spread, which is set by the mirror pair.
- Monte Carlo (200 samples): σ(ΔVTH) ≈ 3.9 mV and σ(ΔK/K) ≈ 2.3 % for a 4 µm / 400 nm pair.
- Estimated sizing for 200 µA ± 5 % (3σ): doubling both W and L gives 3σ ≈ 4.3 %.

The schematic and testbench were provided by the course. I ran the simulations; AI tools assisted with guidance, analysis and writing.
