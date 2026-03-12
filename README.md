# ti64-turning-rsm-gpr

**Effect of Nose Radius on Surface Roughness in Ti-6Al-4V CNC Turning:
RSM Modeling, Force Signal Analysis, and Probabilistic Machine Learning**

> Submitted to *Journal of Manufacturing Processes* — under review (2025)  
> Authors: Alex Fernandes de Souza, Franciele Oliveira Santos,
> Paulo Henrique da Silva Campos, Filipe Alves Neto Verri,
> Pedro Paulo Balestrassi

---

## Overview

This repository contains the reproducible code for an integrated
experimental and computational study on surface roughness prediction
in dry turning of Ti-6Al-4V (Grade 5). Two PVD-coated Sandvik carbide
inserts (TNMG 1125-MF) differing exclusively in nose radius
(rε = 0.4 mm and rε = 0.8 mm) were evaluated over a Central Composite
Design (CCD, k=3, α=1.682, n=19 runs per radius, 38 total).

Three-axis cutting forces (Fc, Fp, Ff) were acquired at 500 Hz using
a Kistler 9257B dynamometer. A 57-feature time-frequency extraction
pipeline was applied, yielding 6 independent passive-force (Fp)
features significantly correlated with Ra (|r| = 0.55–0.69, p < 0.001).

Four machine learning models were compared under Leave-One-Out
Cross-Validation (LOOCV):

| Model | Dataset  | R²    | RMSE (µm) |
|-------|----------|-------|-----------|
| **GPR ★** | Process | **0.982** | **0.311** |
| SVR   | Process  | 0.917 | 0.670     |
| GB    | Process  | 0.908 | 0.705     |
| RF    | Process  | 0.891 | 0.768     |
| GB    | Force    | 0.525 | 1.600     |

GPR with a Matérn-5/2 kernel achieved the best performance and
provided calibrated predictive uncertainty (95% CI coverage = 94.7%),
a capability unavailable from deterministic regressors.

---

## Key Findings

- Doubling nose radius reduces Ra by **9–45%** depending on feed rate,
  with no cycle time penalty
- Feed rate alone explains **71–98%** of Ra variability (ANOVA)
- Six Fp-derived spectral features enable **in-process** Ra monitoring
- GPR log-marginal-likelihood independently confirms process parameters
  as the most informative input domain (vs. force features)

---

## Repository Structure
```
ti64-turning-rsm-gpr/
├── notebooks/
│   └── ti64_turning_rsm_gpr.ipynb   # Main analysis (RSM + ML)
├── figs/                             # All generated figures
├── tex/                              # LaTeX source (paper)
└── data/
    └── README.md                     # Data release policy
```

---

## Requirements

Python 3.9+ recommended.
```bash
pip install numpy pandas scikit-learn matplotlib scipy seaborn
```

Or install from the full environment:
```bash
pip install -r requirements.txt
```

---

## Data Availability

Raw roughness measurements and force time-series are anonymized
pending paper acceptance. The full dataset (443,794 force data points,
38 experiments) will be released as a Zenodo archive upon publication.

Process parameters (Vc, f, ap) and the CCD structure are available
in the notebook.

---

## Citation

If you use this code, please cite:
```bibtex
@article{souza2025ti64,
  author  = {Souza, Alex Fernandes de and Santos, Franciele Oliveira
             and Campos, Paulo Henrique da Silva
             and Verri, Filipe Alves Neto
             and Balestrassi, Pedro Paulo},
  title   = {Effect of Nose Radius on Surface Roughness in
             {Ti-6Al-4V} {CNC} Turning: {RSM} Modeling, Force
             Signal Analysis, and Probabilistic Machine Learning},
  journal = {Journal of Manufacturing Processes},
  year    = {2025},
  note    = {Under review}
}
```

---

## License

Code: MIT License  
Data: The full dataset will be released upon paper acceptance via Zenodo.
In the meantime, data are available from the corresponding author
(alex_fernandes1989@live.com) upon reasonable request.
