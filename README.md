# CMOS Inverter and 17-Stage Ring Oscillator: Schematic, Layout and SPICE

A full-custom VLSI flow for a CMOS inverter and a 17-stage ring oscillator: schematic, icon and layout in **Electric VLSI** (ON Semiconductor C5 process), DRC/ERC/NCC (LVS) sign-off, and **LTspice** simulation.

## Contents

```
electric/VLSI_ODEV.jelib               Electric library: inverter (schematic, icon, layout) and ring oscillator
spice/inverter_layout_extracted.spi    Netlist extracted from the verified layout, with a transient test
spice/ring_oscillator_17stage.cir      17-stage ring oscillator netlist
ltspice/cmos_inverter.asc              LTspice schematic: CMOS inverter (50 nm models)
ltspice/ring_oscillator_17stage.asc    LTspice schematic: 17-stage ring oscillator
ltspice/tg_d_latch.asc                 LTspice schematic: transmission-gate D-latch (setup/hold, CLK-to-Q)
```

## Design summary
- **Sizing:** W<sub>N</sub> = 270 nm and W<sub>P</sub> = 2·W<sub>N</sub> = 540 nm, to balance hole and electron mobility (scaled for the C5 layout: W<sub>N</sub> = 2.16 µm, W<sub>P</sub> = 4.32 µm, L = 0.4 µm)
- **Sign-off:** DRC, ERC and NCC pass with 0 errors
- **Inverter (50 nm models):** V<sub>OH</sub> = 939.4 mV, V<sub>OL</sub> = 64.9 mV, V<sub>IL</sub> = 400 mV, V<sub>IH</sub> = 570 mV, NM<sub>H</sub> = 369.4 mV, NM<sub>L</sub> = 335.1 mV, t<sub>r</sub> = 13.67 ps, t<sub>pd</sub> = 10.97 ps
- **Robustness analyses:** temperature sweep (0–110 °C) and 40-run Monte Carlo (±2 % W/L)
- **Ring oscillator:** t<sub>pd</sub> = 1 / (2 · 17 · f<sub>osc</sub>) ≈ 23.8 ps per stage

## Running the SPICE decks
The netlists in `spice/` use `.include C5_models.txt`, and the schematics in `ltspice/` use `.include cmosedu_models.txt`. Download the model file from [cmosedu.com](http://cmosedu.com/cmos1/cmosedu_models.txt) (R. J. Baker), save it next to the file under the name that file expects, and open it in LTspice.

*Course project: EED4520 Fundamentals of VLSI Design, Assignment 2 (Dokuz Eylül University).*
