# Hardware-Aware Multi-Objective NAS for Li-ion Battery SOC Estimation

Companion code for the paper *Hardware-Aware Multi-Objective Neural Architecture
Search via NSGA-II and Random Search for Li-ion Battery SOC Estimation under
Microcontroller-Class Constraints* (Hong, Lee, and Zarrabian).

This repository reproduces the architecture search, Pareto analysis, Edge-Realistic
Ideal Zone filtering, five-run robustness validation, and within-Ideal-Zone
statistical testing reported in the paper. The framework treats state-of-charge
(SOC) estimation as a hardware-aware neural architecture search problem: NSGA-II and
Random Search are run at an identical budget over a unified CNN / LSTM / GRU /
Transformer search space, their Pareto-optimal candidates are merged into a Combined
Pareto Front, and the resulting models are filtered against deployment-realistic
engineering envelopes (validation MAE, FLOPs, and parameter count) before being
validated for seed robustness.

## Repository contents

The analysis is organized as two self-contained Colab notebooks, one per dataset,
together with a reference data file and this documentation.
`hardware_aware_nas_soc_nasa.ipynb` covers the NASA accelerated-aging dataset, which
probes long-term electrochemical degradation, and `hardware_aware_nas_soc_calce.ipynb`
covers the CALCE dynamic stress test (DST) dataset, which probes dynamic pulse loading.
`per_seed_val_mae_reported.csv` holds the per-seed validation MAE arrays (seeds
42/123/456/789/1024) for every Ideal Zone candidate on both datasets; these are the
exact values behind Tables 4 and 8 of the paper and serve as the canonical input to
the Wilcoxon analysis. `LICENSE` contains the MIT license terms.

## Environment

The notebooks were developed on Google Colab with a T4 GPU and Python 3. The core
dependencies are TensorFlow / Keras 2.x, Optuna (the NSGA-II and Random samplers),
pymoo (Hypervolume and IGD), scikit-learn and SciPy (Wilcoxon signed-rank testing),
and the usual NumPy / pandas / Matplotlib / Plotly stack. The first cell of each
notebook installs the packages that are not pre-installed on Colab. Running the full
search is GPU-bound and takes on the order of an hour per dataset; the statistical
cells are inexpensive.

## Data

The datasets are publicly released by their respective custodians and are not
redistributed here. The NASA battery data is available from the NASA Ames Prognostics
Center of Excellence (PCoE) Prognostics Data Repository, and the CALCE battery data is
available from the Center for Advanced Life Cycle Engineering (CALCE) Battery Research
Group at the University of Maryland (see the dataset references in the paper for the
exact sources). After downloading, place the files where the preprocessing cell of
each notebook expects them and adjust the paths if you are not running on Colab.

## How to run

Run each notebook from top to bottom. The preprocessing cell builds the leakage-free
splits — a cycle-level chronological split for NASA and a temporal 70/10/20 split with
train-only scaler fitting for CALCE — and the search cells then run NSGA-II and Random
Search at 300 trials each, saving the Optuna studies. The Combined Pareto Front and
Ideal Zone cells extract the deployment-relevant candidates, the five-run robustness
cells retrain every Ideal Zone candidate across five seeds and apply the val_safe
criterion (mean + 2 sigma < 0.025), and the final Wilcoxon cell produces the
within-Ideal-Zone pairwise table.

## Reproducing the paper's statistics

The within-Ideal-Zone Wilcoxon analysis (Table 8a for NASA, Table 8b for CALCE) can be
reproduced without any GPU or retraining: the Wilcoxon cell reads
`per_seed_val_mae_reported.csv` by default and prints the pairwise table, including the
W = 0 structure (six W = 0 pairs on NASA, seven on CALCE) that the paper treats as the
strongest directional evidence at N = 5. To reproduce the per-seed arrays themselves
from scratch, run the five-run robustness cell, which now persists per-seed validation
MAE to `per_seed_val_mae_*.csv` on your Drive; point the Wilcoxon cell at those files
to verify against a fresh run. Because retraining is subject to GPU non-determinism,
freshly generated per-seed values may differ marginally from the reported snapshot at
the level of individual seeds, but the W = 0 directional structure is stable.

## Scope

The notebooks search and evaluate architectures in FP32 and assess deployment feasibility
against microcontroller-class engineering envelopes (ARM Cortex-M7 CMSIS-NN INT8 throughput
for the FLOPs budget and Cortex-M3 SRAM capacity for the parameter budget). Post-training
INT8 quantization is outside the scope of the released code, consistent with the paper.

## Citation
This code is archived on Zenodo with DOI 10.5281/zenodo.20529308. If you use it, please cite the archived release (see CITATION.cff) and the associated paper.

## License

Released under the MIT License. See `LICENSE`.
