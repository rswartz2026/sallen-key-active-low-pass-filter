# Design calculations

For the equal-resistor, equal-capacitor Sallen–Key model and an ideal non-inverting amplifier, the small-signal transfer function is:

```
H(s) = K / [(RC)^2 s^2 + (3-K)RC s + 1]
K = 1 + Rfeedback/Rground
f0 = 1/(2*pi*RC)
Q = 1/(3-K)
```

Using R = 16 kΩ, C = 10 nF, and K = 1.59 gives f0 = 994.718 Hz, Q = 0.70922, and a low-frequency gain of 4.028 dB. The natural frequency is approximately the −3 dB frequency relative to the passband for this near-Butterworth design, but they are not generally identical. The asymptotic attenuation slope is −40 dB/decade. The reference node sets a DC operating midpoint; the transfer function above describes AC deviations around that midpoint.

## Model differences

- LTspice uses 5.9 kΩ / 10 kΩ for the gain network and UniversalOpAmp2 models.
- MATLAB uses 5.93 kΩ / 10 kΩ in the transfer-function model.
- KiCad uses a dual MCP6002-xP and multiple physical resistors; use the schematic and BOM as the authority for PCB component designations.
- The original Monte Carlo script draws independent uniform variations of ±5% for R and ±10% for C across 1,000 trials, seeded with `rng(1)`. It computes natural frequency only and counts trials in 950–1050 Hz, not measured PCB yield or the exact relative −3 dB cutoff under variation.

No simulation was rerun during repository packaging. Predictions above are independently calculated from the nominal equations.
