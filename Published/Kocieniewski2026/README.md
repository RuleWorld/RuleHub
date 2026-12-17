# Kocieniewski 2026

Rule-based model of MAPK/ERK system regulation encompassing RAF isoforms and 14-3-3 proteins.

## Citation

Kocieniewski P, Lipniacki T. A computational rule-based model of MAPK/ERK system regulation. Sci. Rep. (2026).

- DOI: [10.1038/s41598-026-44353-3](https://doi.org/10.1038/s41598-026-44353-3)
- PMID: 41865127
- Source: https://doi.org/10.1038/s41598-026-44353-3

## Compatibility

- BNG2.pl (2.9.3 --check): fail — Fails BNG2.pl --check due to eager division by zero (EGFs=0 -> Frac=0 in b2a/Frac) before protocol sets EGFs.
- BNG3 (bng_cpp --check): 1/1 pass
- Simulation methods: ode

## Files

- `Kocieniewski_Lipniacki_MAPK_ERK_model.bngl`

## Tags

published, kocieniewski, 2026, mapk, erk, raf, signaling
