# Second-order Sallen–Key active low-pass filter

Independent electrical engineering project exploring analog filter design, simulation, PCB layout, fabrication preparation and breadboard testing. The circuit targets a nominal 1 kHz low-pass response using a single 5 V supply and a buffered 2.5 V reference. I have finished circuit design, simulation, and PCB fabrication, and PCB assembly & experimental testing is in progress.

![KiCad 3D render of the proposed PCB](images/pcb_3d_render.webp)

## Design overview

| Parameter | Design |
|---|---|
| Topology | Second-order, non-inverting Sallen–Key low-pass |
| Supply / reference | 5 V / 2.5 V buffered midpoint |
| Filter resistors / capacitors (LTspice) | 16 kΩ each / 10 nF each |
| Gain setting (LTspice) | 10 kΩ and 5.9 kΩ - 1.59 Gain|
| Natural frequency | 994.72 Hz |
| Asymptotic roll-off | −40 dB/decade |
| PCB op-amp | MCP6002-xP|
| PCB | 70 × 50 mm, 2 layers, 1.6 mm |

## Engineering workflow

1. Modeled the transfer function in MATLAB, calculate poles.
2. Simulated frequency and transient responses in LTspice, I used UniversalOpAmp2.
3. Ran a 1000-trial Monte Carlo Simulation to simulate different R and C values.
4. Developed the schematic and two-layer PCB in KiCad, exported to JLCPCB.
5. Prototyped the circuit on a breadboard and collected oscilloscope measurements.
6. Assemble and validate the PCB (NOT COMPLETE).

## Simulation and predicted response

![LTspice AC sweep](simulation/results/ltspice_frequency_response.webp)

Ideal predictions using listed component values and a 0.5 Vp-p input:

| Frequency (Hz) | Gain (V/V) | Gain (dB) | Output (mVpp) |
|---:|---:|---:|---:|
| 100 | 1.59 | +4.03 | 795 |
| 995 (Cutoff) | 1.13 | +1.04 | 563 |
| 10,000 | 0.0157 | -36.06 | 7.87 |

- [995 Hz transient simulation](simulation/results/transient_995hz.png)
- [10 kHz transient simulation](simulation/results/transient_10khz.png)

## PCB design

![PCB layout in KiCad](images/pcb_layout.webp)

Editable project files are in `hardware/kicad/`; Gerber and drill exports are in `hardware/gerbers/`.

## Breadboard testing

![Breadboard prototype](testing/breadboard/breadboard_setup.webp)

![Oscilloscope capture at approximately 1 kHz](testing/breadboard/scope_997hz.webp)

Shows a Vp-p of 543mV at a frequency of 997Hz. At this frequency, the op-amp still provides a slight gain to the input signal.

## Next steps

- Assemble the PCB and test same signal on the assembled board.
- Compare theoretical, simulated and measured responses.

