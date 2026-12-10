# solution-solutions

**Exploratory open framework for solution-based (liquid / electrolyte) computing inspired by attosecond electron recollision dynamics in aqueous solutions.**

Paper: [Attosecond interferometry of electron recollision in solutions](https://www.nature.com/articles/s41586-026-11387-6)  
Nature, published 9 December 2026. DOI: 10.1038/s41586-026-11387-6

> High-harmonic spectroscopy (HHS) in liquids promises real-time access to ultrafast electronic dynamics in the native environment of chemical and biological processes. ... These findings establish HHS as an attosecond-resolved probe of electron dynamics in liquids and solutions.

This repository is **not** a claim that a practical computer has been built. It is a deliberately speculative, low-cost, open laboratory notebook for asking:

- Can the attosecond-scale electron transit times and recollision physics measured in neat liquids and salt solutions be *harnessed* or *read out* as computational degrees of freedom?
- What is the cheapest possible experimental platform that still touches the same physical regime (electrolytes, thin liquid sheets or films, optical driving, interference)?
- How might one begin to think about programming, communication between multiple solution volumes, and hybrid analog–digital interfaces?

Everything here is meant to be **hackable, cheap, and falsifiable**.

## Quick start

1. Read [PAPER_SUMMARY.md](PAPER_SUMMARY.md) – what the Nature paper actually measured.
2. Read [EXPERIMENTS.md](EXPERIMENTS.md) – concrete, low-cost protocols you can try today.
3. See [PARTS_LIST.md](PARTS_LIST.md) – shopping list ordered by cost.
4. Explore [COMPUTING_IDEAS.md](COMPUTING_IDEAS.md) – speculative architectures (multi-vat, optical control, program synthesis).
5. Check [HYPOTHESES.md](HYPOTHESES.md) – explicit predictions that can be tested or killed.
6. Safety first: [SAFETY.md](SAFETY.md).

## Repo philosophy

- **Cheap first.** Prefer table salt, Gatorade, kitchen lasers, and phone cameras over million-dollar attosecond beamlines.
- **Honest about scale.** The paper works at 10¹³ W cm⁻² with mid-IR pulses and micron-thick liquid sheets. We document both the real experimental regime and the toy approximations.
- **Flexible.** Treat every experiment as a modular “vat” that can later be networked.
- **Program synthesis friendly.** Leave hooks for Kolmogorov-complexity style descriptions, probabilistic programming over continuous chemical state spaces, and hybrid analog–digital control.

## Citation

If you use or extend this work, please cite both the original Nature paper and this repository.

```
Mondal et al., Attosecond interferometry of electron recollision in solutions, Nature (2026).
solution-solutions, https://github.com/arccoxx/solution-solutions (2026).
```

## License

MIT. Do science, break things, share the results.
