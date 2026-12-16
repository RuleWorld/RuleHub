# Tse 2015

Exclusive genetic switch model investigating DNA-binding kinetics and noise-induced switching.

## Citation

Tse MJ et al. DNA-Binding Kinetics Determines the Mechanism of Noise-Induced Switching in Gene Networks. Biophys. J. (2015).

- DOI: [10.1016/j.bpj.2015.08.035](https://doi.org/10.1016/j.bpj.2015.08.035)
- PMID: 26488666
- Source: https://github.com/Read-lab/WE-string-GRN

## Compatibility

- BNG2.pl (2.9.3 --check): fail — Fails BNG2.pl --check: reversible rules on lines 32-33 omit comma between rate laws (`kon koff` instead of `kon, koff`). File retained verbatim.
- BNG3 (bng_cpp --check): 0/1 fail (same missing comma on lines 32-33)
- Simulation methods: ssa

## Files

- `exclusive_switch_I.bngl`

## Tags

published, tse, 2015, gene-network, switch, stochastic
