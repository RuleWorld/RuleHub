# Barua 2009

JAK2-SH2B signaling

## Citation

Barua D, Faeder JR, Haugh JM. A bipolar clamp mechanism for activation of Jak-family protein tyrosine kinases. PLOS Comput. Biol. (2009).

- DOI: [10.1371/journal.pcbi.1000364](https://doi.org/10.1371/journal.pcbi.1000364)
- PMID: 19381268

## Compatibility

- BNG2.pl (2.9.3 --check): `Barua_2009.bngl` passes; verbatim PLOS supplements `1000364.s005.txt.bngl` and `1000364.s006.txt.bngl` fail due to legacy observable lines omitting the `Molecules` keyword.
- BNG3 (bng_cpp --check): 3/3 pass
- Simulation methods: ode
- Imported from: published

## Files

| File | Description |
| :--- | :--- |
| `Barua_2009.bngl` | RuleHub BNG2-compatible minimal JAK2–SH2B1 (S + J) bipolar clamp model from supplement S4 (`1000364.s004`; primary collection model) |
| `1000364.s005.txt.bngl` | Full ligand–receptor–JAK2–SH2B1 (L, R, S, J) signaling model (verbatim PLOS supplement S5) |
| `1000364.s006.txt.bngl` | Full ligand–receptor–JAK2–SH2B1 model with membrane phosphoinositide recruitment `P(M)` (verbatim PLOS supplement S6) |

## Tags

published, barua, 2009, s, j
