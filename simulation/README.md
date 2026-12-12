# Simulation

Original LTspice and MATLAB source files are preserved. The Live Scripts have descriptive filenames only; their contents are unchanged.

The provided LTspice schematic has `SINE(2.5 0.25 10k)`, `AC 1` and `.tran 1m`. To reproduce the 995 Hz screenshot, change the source frequency to 995 and use `.tran 10m`. To reproduce the AC sweep, select AC analysis and use `.ac dec 100 100 50000`; plot the input and output. Use the original screenshot for visual reference. The green trace is labeled V(n002) and red V(n005). The generic op-amp model does not establish actual MCP6002 hardware performance.

MATLAB files:
- `frequency_and_time_response.mlx`: transfer function, Bode response, poles, convolution and `lsim` at 1 kHz.
- `monte_carlo_analysis.mlx`: natural-frequency variation with component tolerances.

The original scripts have not been executed or changed during packaging.
