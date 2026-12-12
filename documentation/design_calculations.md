# Design calculations

For the equal-resistor, equal-capacitor Sallen–Key model and an ideal op-amp, the transfer function is:

```
H(s) = K / [(RC)^2 s^2 + (3-K)RC s + 1]
K = 1 + Rf/Rg
f0 = 1/(2*pi*RC)
```

Using R = 16 kΩ, C = 10 nF, and K = 1.59 gives f0 = 994.718 Hz, and a low-frequency gain of about 4 dB. The natural frequency is approximately 995Hz, where the gain is about 1 dB. High frequency signals should attenuate at a rate of about -40dB/decade.

