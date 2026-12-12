# Second-order Sallen–Key active low-pass filter

Independent electrical engineering project exploring analog filter design, simulation, PCB layout, fabrication preparation and breadboard testing. The circuit targets a nominal 1 kHz low-pass response using a single 5 V supply and a buffered 2.5 V reference.

**Status:** Circuit design and simulation complete for the supplied revision; breadboard testing in progress; PCB design and manufacturing files available. Assembled PCB testing is pending. Breadboard measurements are not PCB measurements.

![KiCad 3D render of the proposed PCB](images/pcb_3d_render.webp)

## Design overview

| Parameter | Nominal design |
|---|---|
| Topology | Second-order, non-inverting Sallen–Key low-pass |
| Supply / reference | 5 V / 2.5 V buffered midpoint |
| Filter resistors / capacitors (LTspice) | 16 kΩ each / 10 nF each |
| Gain setting (LTspice) | 10 kΩ and 5.9 kΩ |
| Passband gain | 1.59 V/V (4.03 dB) |
| Natural frequency | 994.72 Hz |
| Quality factor | 0.7092, near Butterworth |
| Asymptotic roll-off | −40 dB/decade (ideal model) |
| PCB op-amp | MCP6002-xP dual op-amp |
| PCB | 70.05 × 50.05 mm, 2 layers, 1.6 mm (Gerber job metadata) |

## Engineering workflow

1. Model the transfer function in MATLAB, calculate poles and compare convolution with `lsim`.
2. Simulate frequency and transient responses in LTspice with a generic op-amp model.
3. Explore component variation using a 1,000-trial Monte Carlo model of natural frequency.
4. Develop the schematic and two-layer PCB in KiCad and export fabrication data.
5. Prototype the circuit on a breadboard and collect oscilloscope measurements.
6. Assemble and validate the PCB (pending).

## Simulation and predicted response

![LTspice AC sweep](simulation/results/ltspice_frequency_response.webp)

Ideal analytical predictions using the LTspice nominal component values and a 0.500 V peak-to-peak input:

| Frequency (Hz) | Gain (V/V) | Gain (dB) | Output (mVpp) |
|---:|---:|---:|---:|
| 100 | 1.5900 | +4.03 | 795.01 |
| 995 | 1.1273 | +1.04 | 563.67 |
| 1,000 | 1.1217 | +1.00 | 560.84 |
| 10,000 | 0.0157 | -36.06 | 7.87 |

These are calculated predictions, not extracted simulation or bench measurements. The MATLAB gain resistor is 5.93 kΩ, slightly different from the 5.9 kΩ LTspice value. The generic simulated op-amp is not a manufacturer-specific MCP6002 model.

- [995 Hz transient simulation](simulation/results/transient_995hz.png)
- [10 kHz transient simulation](simulation/results/transient_10khz.png)
- [Design calculations and model assumptions](documentation/design_calculations.md)

## PCB design

![PCB layout in KiCad](images/pcb_layout.webp)

Editable project files are in `hardware/kicad/`; Gerber and drill exports are in `hardware/gerbers/`. The [schematic BOM](hardware/BOM.csv) lists nominal design values, not independently verified installed parts.

## Breadboard testing

![Breadboard prototype](testing/breadboard/breadboard_setup.webp)

![Oscilloscope capture at approximately 1 kHz](testing/breadboard/scope_997hz.webp)

The supplied oscilloscope captures show 543 mVpp at 997 Hz and a separate low-signal reading of 3 mVpp. Input amplitude, probe node and the frequency of the low-signal capture require confirmation before these can be used as measured gain data. See [test notes](testing/README.md) and [recorded observations](testing/observations.csv).

## Reproducing the work

- Open `hardware/kicad/PCB.kicad_pro` in a compatible KiCad release (export metadata reports 10.0.8).
- Open `simulation/ltspice/PCB.asc` in LTspice. The supplied source currently runs a 10 kHz transient; instructions for reproducing the other runs are in [simulation notes](simulation/README.md).
- Open the two MATLAB Live Scripts in MATLAB; the transfer-function script uses Control System Toolbox functions.

## Next steps

- Confirm input and output amplitude at each test frequency and capture both channels simultaneously.
- Record a frequency sweep and determine the measured passband gain and relative −3 dB cutoff.
- Assemble the PCB, photograph it, and repeat testing on the assembled board.
- Compare theoretical, simulated and measured response using consistent test conditions.

Potential applications include analog sensor conditioning and bandwidth limiting before data acquisition. This is an educational prototype, not a qualified aerospace design.
