# Ibrahim 2013

Spatial rule-based model of the human mitotic kinetochore.

## Citation

Ibrahim B et al. Spatial rule-based modeling: a method and its application to the human mitotic kinetochore. Cells (2013).

- DOI: [10.3390/cells2030506](https://doi.org/10.3390/cells2030506)
- PMID: 24709796
- Source: https://doi.org/10.3390/cells2030506

## Compatibility

- Original target simulator: SRSim (Spatial Rule-Based Simulator). The unmodified SRSim input is preserved in `original/rosette_unattached.bngl`.
- BNG2 compatible: yes (verified with BioNetGen 2.9.7 `--check` and BioNetGen 3.0.0a1 `check`)
- Simulation methods: none (rule specification without simulation actions)

## Files

- `rosette_unattached.bngl` (updated for BioNetGen 2 & 3 compatibility: replaced hyphenated identifiers `CenpQ-N`/`CenpQ-C`/`CenpC-N`/`CenpC-C` with underscores, moved `begin parameters` to top, added `begin molecule types`, completed omitted unbound sites in seed species, and wrapped in `begin model`/`end model`; unmodified original preserved in `original/rosette_unattached.bngl`)

## Tags

published, ibrahim, 2013, kinetochore, mitosis, spatial
