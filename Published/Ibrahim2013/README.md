# Ibrahim 2013

Spatial rule-based model of the human mitotic kinetochore.

## Citation

Ibrahim B et al. Spatial rule-based modeling: a method and its application to the human mitotic kinetochore. Cells (2013).

- DOI: [10.3390/cells2030506](https://doi.org/10.3390/cells2030506)
- PMID: 24709796
- Source: https://doi.org/10.3390/cells2030506

## Compatibility

- Target simulator: SRSim (Spatial Rule-Based Simulator). This file is an SRSim rule input rather than a standalone BioNetGen ODE model: it omits `begin molecule types`, `begin observables`, and simulation actions, and uses SRSim-specific hyphenated identifiers (`CenpQ-N`, `CenpC-C`, etc.).
- BNG2.pl (2.9.3 --check): fail — SRSim-specific hyphenated identifiers (e.g. `CenpQ-N`, `CenpC-C`). File retained verbatim.
- BNG3 (bng_cpp --check): 0/1 fail (same SRSim hyphenated identifier syntax)
- Simulation methods: none (SRSim spatial rule-based simulator)

## Files

- `rosette_unattached.bngl`

## Tags

published, ibrahim, 2013, kinetochore, mitosis, spatial
