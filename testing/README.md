# Breadboard verification

The supplied photos document a breadboard prototype and single-channel oscilloscope readings. They do not document an assembled PCB.

- `breadboard/breadboard_setup.webp`: physical prototype and connections.
- `breadboard/scope_997hz.webp`: channel 1, DC coupling, frequency 997 Hz, peak-to-peak reading 543 mV.
- `breadboard/scope_low_signal.webp`: channel 1, DC coupling, peak-to-peak reading 3 mV, frequency readout reports low signal. The capture does not establish the drive frequency or measurement node.

Confirm the test conditions before interpreting the amplitude ratio. Record measured Vin and Vout at the same frequency, supply voltage, DC offset, probe attenuation and coupling. At high attenuation, check the measurement noise floor and use an appropriate vertical scale.

Calculate gain as `20*log10(Vout_pp/Vin_pp)` using amplitudes from the same test. A blank measurement template is provided; empty values are intentional. Assembled PCB tests remain pending.
