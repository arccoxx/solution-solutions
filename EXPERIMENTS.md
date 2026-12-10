# Experiments – Cheap, Flexible, Progressive

All experiments are designed to be modular “vats”. Start with one, then network them.

## Tier 0 – Zero-cost observation (phone + salt water)

**Goal:** Confirm that electrolyte solutions respond measurably to optical and electrical stimuli.

1. Dissolve table salt (NaCl) or a sports drink (electrolyte mix) in water to ~0.5–1 M.
2. Place a thin layer (or a hanging droplet) between two transparent electrodes (ITO glass, or even aluminium foil strips + plastic).
3. Illuminate with a cheap laser pointer or LED while measuring conductivity or photographing interference / scattering.
4. Record any change in transmitted intensity, polarisation (with polarising film), or resistance when the light is modulated.

**Expected:** Weak but detectable modulation. This is *not* HHG; it is classical electro-optic / thermal / plasma response. Useful calibration.

## Tier 1 – Thin-film electrolyte sheet

**Goal:** Approximate the “liquid sheet” geometry of the paper with household materials.

- Stretch plastic wrap or use a microscope slide with a thin spacer.
- Fill with salt solution or Gatorade.
- Drive with a high-repetition-rate laser diode or even a camera flash while monitoring with a photodiode or smartphone spectrometer app.
- Vary concentration, pH, and solute identity (NaCl, KCl, MgSO₄, citric acid, etc.).

**Hypothesis H1:** The optical response (transmission, fluorescence, or scattering) will show concentration-dependent interference-like features or saturation that can be mapped to an effective “phase” knob.

## Tier 2 – Two-colour or multi-wavelength optical drive (still cheap)

- Use two laser pointers of different wavelengths (e.g. 650 nm + 532 nm) with controllable relative phase (piezo or just optical-path difference).
- Look for even/odd harmonic-like behaviour in the nonlinear optical response of the solution (SHG, continuum generation, or simply intensity modulation of transmitted/scattered light).
- Record the delay that maximises a particular spectral feature as a function of “effective photon energy” (or simply wavelength).

**Hypothesis H2:** A measurable slope (even if in picoseconds or nanoseconds rather than attoseconds) will appear and will depend on solute.

## Tier 3 – Multi-vat communication

- Build two or more independent solution cells.
- Couple them optically (shared laser, fibre, or free-space beam) or electrically (shared electrodes / analog circuitry).
- Treat the relative phase or concentration of one vat as an input to the next.
- Attempt simple logic: AND/OR via constructive/destructive interference of optical signals, or via conductivity thresholds.

**Hypothesis H3:** Information can be transferred between vats faster than pure diffusion, via optical or field-mediated channels.

## Tier 4 – Optical “time spiral” / continuous polarisation control

Inspired by the user’s laser-through-sugar observation:

- Pass a polarised laser through a long path of optically active solution (sugar, or chiral electrolytes).
- Observe continuous rotation of polarisation.
- Ask whether the accumulating phase can be used as a continuous-time computational resource (analog memory, delay line, or oscillator).

This is classical optics, but the *idea* of a continuously evolving polarisation state as a time-domain register is useful for later program-synthesis thinking.

## Data logging & reproducibility

- Log concentration, temperature, laser power, electrode voltage, and raw sensor traces.
- Prefer open formats (CSV + simple Python notebooks).
- Share negative results; they are as valuable as positive ones.

## Scaling toward the real regime (optional, expensive)

If access to a mid-IR laser system and a liquid-jet apparatus becomes available, the experiments above can be repeated under the exact conditions of the Nature paper, turning the speculative hypotheses into quantitative tests of whether the measured attosecond transit times can be used as a computational degree of freedom.
