# VLSI Lab 1: MOSFET DC Characterization & Short-Channel Effects

DC simulation and physical analysis of NMOS devices (`gpdk090`, 90nm CMOS technology) performed in **Cadence Virtuoso** using the **Spectre** simulator.

## Key Experiments & Analysis
* **Output Characteristics ($I_D - V_{DS}$):** Extracted saturation boundaries ($V_{DS,\text{sat}}$), output resistance ($r_o$), channel-length modulation parameter ($\lambda$), and Early voltage ($V_A$) across multiple gate biases.
* **Threshold Voltage ($V_T$) Extraction:** Compared linear-region extrapolation ($g_{m,\text{max}}$ method at $V_{DS} = 50\text{ mV}$) against saturation-region extraction ($\sqrt{I_D}$ method at $V_{DS} = 1.0\text{ V}$).
* **Short-Channel vs. Long-Channel Scaling:** Benchmarked a short-channel device ($L = 100\text{ nm}$) against a long-channel device ($L = 1\ \mu\text{m}$) at a constant aspect ratio ($W/L = 1.2$), quantifying deviations from the ideal Square-Law model caused by **DIBL**, **velocity saturation**, **mobility degradation**, and **channel-length modulation**.

## Tools & Environment
* Cadence Virtuoso Schematic Editor & ADE Explorer
* Spectre Circuit Simulator & ViVA Waveform Viewer
