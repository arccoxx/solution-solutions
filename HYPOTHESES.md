# Explicit Hypotheses

Each hypothesis is written so it can be tested or falsified with the experiments in EXPERIMENTS.md.

## H1 – Concentration-dependent optical response

In a thin film of aqueous electrolyte under modest optical illumination, the transmitted or scattered intensity (or polarisation rotation) will exhibit a non-monotonic dependence on solute concentration that can be interpreted as an interference or saturation feature.

**Test:** Sweep NaCl (or sports-drink) concentration from 0.1 M to 2 M while recording optical signal. Look for peaks, dips, or slope changes.

## H2 – Measurable delay slope under two-colour drive

Even with continuous-wave or nanosecond lasers of two different wavelengths, the relative optical path (or electronic delay) that maximises a particular spectral feature of the solution response will shift systematically with the “effective energy” or wavelength combination.

**Test:** Two laser pointers + adjustable path difference. Record the delay that maximises a chosen photodiode channel for different wavelength pairs or intensity ratios.

## H3 – Optical information transfer between vats faster than diffusion

Two physically separated solution volumes can exchange information (change in optical transmission, conductivity, or fluorescence) on a timescale much shorter than ion diffusion across the gap when they share an optical beam or a fast electrical link.

**Test:** Modulate one vat; measure response time in the second. Compare with pure diffusion estimate.

## H4 – Continuous polarisation accumulation as analog register

A long optical path through an optically active solution (sucrose or chiral electrolyte) produces a continuously increasing polarisation rotation that can be read out and used as a short-term analog memory or delay line.

**Test:** Polarised laser → long cuvette or multi-pass cell → analyser → photodiode. Measure stability and linearity of the accumulated angle.

## H5 – Hybrid control loop can implement simple functions

A microcontroller + analog front-end can program the optical drive and electrode bias of one or more vats so that the system realises a target input–output map (e.g. a nonlinear transfer function or a two-input Boolean gate approximated in continuous time).

**Test:** Define a simple target function. Use Bayesian optimisation or gradient-free search over concentrations / delays / intensities. Measure achieved error.

## Meta-hypothesis

None of the above will reach true attosecond computational advantage with kitchen equipment. The value of the program is to map the *conceptual* space and to identify which intermediate physical effects are robust enough to serve as building blocks for later, higher-performance platforms.
