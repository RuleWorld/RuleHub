# Erickson 2019

Cell line-specific recruitment of signaling proteins to the insulin-like growth factor 1 receptor (IGF1R).

## Citation

Erickson KE et al. Modeling cell line-specific recruitment of signaling proteins to the insulin-like growth factor 1 receptor. PLOS Comput. Biol. (2019).

- DOI: [10.1371/journal.pcbi.1006706](https://doi.org/10.1371/journal.pcbi.1006706)
- PMID: 30653502
- Source: https://doi.org/10.1371/journal.pcbi.1006706

## Compatibility

- BNG2.pl (2.9.3 --check): pass (46/46 runnable cell-line models pass)
- BNG3 (bng_cpp --check): 46/46 pass
- Simulation methods: nf, ode

Two non-runnable template files from the published supplement are preserved in `fitting/` (`fitting/IGF1R_fit.bngl` with BioNetFit `__FREE__` parameter placeholders and `fitting/restructured_IGF1R_model_generic.bngl` with literal `copynumber` placeholders).

Related adapted fit model in RuleHub: `Published/Mitra2019/15-igf1r/IGF1R_fit_all.bngl`.

## Files

| File | Description |
| :--- | :--- |
| `original_IGF1R_model_Hela_S3.bngl` | Original HeLa S3 IGF1R recruitment model (primary collection model) |
| `A549.bngl` | A549 cell-line IGF1R model (Geiger dataset) |
| `BREAST_MCF7.bngl` | MCF7 breast cancer cell-line IGF1R model (NCI-60 dataset) |
| `BREAST_MCF7ADR.bngl` | MCF7/ADR-RES breast cancer cell-line IGF1R model (NCI-60 dataset) |
| `C2C12.bngl` | C2C12 myoblast cell-line IGF1R model |
| `CNS_SNB19.bngl` | SNB-19 CNS cell-line IGF1R model (NCI-60 dataset) |
| `CNS_U251.bngl` | U251 CNS cell-line IGF1R model (NCI-60 dataset) |
| `COLON_COLO205.bngl` | COLO-205 colon cancer cell-line IGF1R model (NCI-60 dataset) |
| `COLON_HCC2998.bngl` | HCC-2998 colon cancer cell-line IGF1R model (NCI-60 dataset) |
| `COLON_HT29.bngl` | HT-29 colon cancer cell-line IGF1R model (NCI-60 dataset) |
| `GAMG.bngl` | GAMG glioma cell-line IGF1R model (Geiger dataset) |
| `HEK293.bngl` | HEK293 cell-line IGF1R model (Geiger dataset) |
| `HeLa_Kyo.bngl` | HeLa Kyoto cell-line IGF1R model |
| `HeLa_S3.bngl` | HeLa S3 cell-line IGF1R model (restructured) |
| `HeLa_S3_G.bngl` | HeLa S3 cell-line IGF1R model (Geiger dataset) |
| `HepG2.bngl` | HepG2 hepatocellular carcinoma cell-line IGF1R model (Geiger dataset) |
| `Jurkat.bngl` | Jurkat T-cell leukemia IGF1R model (Geiger dataset) |
| `K562.bngl` | K562 leukemia cell-line IGF1R model (Geiger dataset) |
| `LEUK_CCRFCEM.bngl` | CCRF-CEM leukemia cell-line IGF1R model (NCI-60 dataset) |
| `LEUK_SR.bngl` | SR leukemia cell-line IGF1R model (NCI-60 dataset) |
| `LnCap.bngl` | LNCaP prostate cancer cell-line IGF1R model (Geiger dataset) |
| `MCF7.bngl` | MCF7 breast cancer cell-line IGF1R model (Geiger dataset) |
| `MELAN_M14.bngl` | M14 melanoma cell-line IGF1R model (NCI-60 dataset) |
| `MELAN_MALME3M.bngl` | MALME-3M melanoma cell-line IGF1R model (NCI-60 dataset) |
| `MELAN_SKMEL28.bngl` | SK-MEL-28 melanoma cell-line IGF1R model (NCI-60 dataset) |
| `MELAN_SKMEL5.bngl` | SK-MEL-5 melanoma cell-line IGF1R model (NCI-60 dataset) |
| `MELAN_UACC257.bngl` | UACC-257 melanoma cell-line IGF1R model (NCI-60 dataset) |
| `MELAN_UACC62.bngl` | UACC-62 melanoma cell-line IGF1R model (NCI-60 dataset) |
| `NSCLC_A549.bngl` | A549 NSCLC cell-line IGF1R model (NCI-60 dataset) |
| `NSCLC_EKVX.bngl` | EKVX NSCLC cell-line IGF1R model (NCI-60 dataset) |
| `NSCLC_H226.bngl` | NCI-H226 NSCLC cell-line IGF1R model (NCI-60 dataset) |
| `NSCLC_H23.bngl` | NCI-H23 NSCLC cell-line IGF1R model (NCI-60 dataset) |
| `NSCLC_H322M.bngl` | NCI-H322M NSCLC cell-line IGF1R model (NCI-60 dataset) |
| `NSCLC_H460.bngl` | NCI-H460 NSCLC cell-line IGF1R model (NCI-60 dataset) |
| `NSCLC_HOP92.bngl` | HOP-92 NSCLC cell-line IGF1R model (NCI-60 dataset) |
| `OVAR_IGROV1.bngl` | IGROV1 ovarian cancer cell-line IGF1R model (NCI-60 dataset) |
| `OVAR_OVCAR4.bngl` | OVCAR-4 ovarian cancer cell-line IGF1R model (NCI-60 dataset) |
| `OVAR_OVCAR5.bngl` | OVCAR-5 ovarian cancer cell-line IGF1R model (NCI-60 dataset) |
| `OVAR_SKOV3.bngl` | SK-OV-3 ovarian cancer cell-line IGF1R model (NCI-60 dataset) |
| `PROSTATE_DU145.bngl` | DU-145 prostate cancer cell-line IGF1R model (NCI-60 dataset) |
| `PROSTATE_PC3.bngl` | PC-3 prostate cancer cell-line IGF1R model (NCI-60 dataset) |
| `RENAL_RXF393.bngl` | RXF-393 renal cancer cell-line IGF1R model (NCI-60 dataset) |
| `RENAL_TK10.bngl` | TK-10 renal cancer cell-line IGF1R model (NCI-60 dataset) |
| `RENAL_UO31.bngl` | UO-31 renal cancer cell-line IGF1R model (NCI-60 dataset) |
| `RKO.bngl` | RKO colon carcinoma cell-line IGF1R model (Geiger dataset) |
| `U2OS.bngl` | U2OS osteosarcoma cell-line IGF1R model (Geiger dataset) |
| `fitting/IGF1R_fit.bngl` | Auxiliary BioNetFit fitting template (contains `__FREE__` parameter placeholders; not standalone runnable) |
| `fitting/restructured_IGF1R_model_generic.bngl` | Auxiliary generic template (contains literal `copynumber` placeholders; not standalone runnable) |

## Tags

published, erickson, 2019, igf1r, cell-lines, signaling
