# Hardware-Aware Multi-Objective NAS for Li-ion Battery SOC Estimation

Companion code and data for the paper *Hardware-Aware Multi-Objective Neural Architecture Search via NSGA-II and Random Search for Li-ion Battery SOC Estimation under Microcontroller-Class Constraints* (Hong, Lee, and Zarrabian). Archived on Zenodo under the concept DOI 10.5281/zenodo.20529307 (always the latest version; v1.0.0 is 10.5281/zenodo.20529308); this is release v2.0.0 (see `CHANGES.md` for what changed since v1.0.0, in particular the corrected CALCE SOC reference and the full CALCE re-run).

The framework treats state-of-charge (SOC) estimation as a hardware-aware neural architecture search problem: NSGA-II and Random Search are run at an identical 300-trial budget over a unified CNN / LSTM / GRU / Transformer search space, their Pareto-optimal candidates are merged into a Combined Pareto Front, and the resulting models are filtered against deployment-realistic engineering envelopes (validation MAE < 0.025, FLOPs < 2.0 M, parameters < 30 K) before being validated for seed robustness under a five-seed protocol.

## Repository contents

```
Hardware_aware_NAS_SOC_NASA.ipynb       NASA pipeline (TensorFlow 2.15, Colab Pro T4, May 2026)
Hardware_aware_NAS_SOC_CALCE.ipynb      CALCE pipeline with the corrected SOC reference
                                        (TensorFlow 2.21 / Keras 3, Optuna 5.0, Colab T4, Nov 2026); cell outputs retained
per_seed_val_mae_reported.csv           per-seed validation MAE (seeds 42/123/456/789/1024) for every Ideal Zone
                                        candidate on both datasets — the values behind Tables 3–4 and Supplementary Tables S1–S2
results/NASA/
  unified_NSGA2_NASA_v5.csv, random_search_NASA_v5.csv      300 + 300 trials: hyperparameters, val MAE, params, FLOPs, Pareto flag
  optuna_unified_NASA_v5_n300.pkl, optuna_random_NASA_v5_n300.pkl   Optuna studies (joblib); per-trial timestamps give the search cost in Section 3.4
results/CALCE/
  unified_NSGA2_CALCE_v6_summary.csv, random_search_CALCE_v6_summary.csv   300 + 300 trials (family, val MAE, params, FLOPs as logged, 2 decimals; exact values for Ideal Zone candidates are in per_seed_val_test_mae_CALCE_v6.csv)
  per_seed_val_test_mae_CALCE_v6.csv    5 seeds × 10 Ideal Zone candidates, validation and test MAE (Tables 4, 6; Figure 6)
results/baselines/
  per_seed_val_test_mae_baselines_v6.csv   5 seeds × 3 hand-designed baselines × 2 datasets (Table 7)
data/
  calce_data_v3.npz                     corrected CALCE windows and SOC labels (output of the preprocessing cell)
supplementary/
  Table_S1_NASA_wilcoxon_15pairs.csv, Table_S2_CALCE_wilcoxon_45pairs.csv, FigureS1_CALCE_SOC_partitions.png
CHANGES.md, CITATION.cff, LICENSE
```

## Environment

The notebooks run on Google Colab with a T4 GPU. Dependencies: TensorFlow / Keras, Optuna (NSGA-II and Random samplers), pymoo (Hypervolume and IGD), scikit-learn, SciPy (Wilcoxon signed-rank test), NumPy, pandas, Matplotlib, Plotly. The first cell of each notebook installs what Colab lacks. A full 300-trial search takes about 2–3 h per algorithm on CALCE and 15–18 h on NASA (Section 3.4 of the paper); the statistical cells are inexpensive.

## Data

The NASA Ames PCoE Battery Data Set (cells B0005, B0006, B0007, B0018) and the CALCE DST data for Samsung INR18650-20R cells (0, 25, 45 °C) are released by their custodians and are not redistributed here. Download them and place them where the preprocessing cell of each notebook expects, adjusting the paths if you are not on Colab.

## How to run

Run each notebook from top to bottom. The preprocessing cell builds the leakage-free chronological 7:1:2 splits (cycle-level for NASA; within each temperature file for CALCE, with the SOC reference initialized at 0.8 at the DST start and normalized by the charge delivered to cut-off at that temperature) and fits the scaler on the training partition only. The search cells run NSGA-II and Random Search at 300 trials each and save the Optuna studies, resuming from a saved study if one is present. The Combined Pareto Front and Ideal Zone cells extract the deployment-relevant candidates; the five-run robustness cell retrains every Ideal Zone candidate across five seeds, applies the val_safe criterion (mean + 2σ < 0.025) and writes the per-seed CSVs; the baseline cell trains the three hand-designed references under the same protocol; and the Wilcoxon cell produces the within-Ideal-Zone pairwise tables.

## Reproducing the paper's statistics without a GPU

The Wilcoxon tables (Supplementary Tables S1 and S2, of which Table 6 in the paper is the nine-pair excerpt) reproduce from the per-seed values alone: the NASA Wilcoxon cell reads `per_seed_val_mae_reported.csv` from the repository root by default, and the CALCE Wilcoxon cell reads the per-seed file written by its robustness cell (`per_seed_val_mae_CALCE_v6.csv` on Drive; the same values are in `results/CALCE/per_seed_val_test_mae_CALCE_v6.csv` and in `per_seed_val_mae_reported.csv`). Freshly retrained per-seed values may differ marginally from this snapshot because of GPU non-determinism, but the W = 0 structure (six W = 0 pairs on NASA, ten on CALCE) is stable.

## Scope

The notebooks search and evaluate architectures in FP32 and assess deployment feasibility against microcontroller-class engineering envelopes (ARM Cortex-M7 CMSIS-NN INT8 throughput for the FLOPs budget, Cortex-M3 SRAM for the parameter budget). Post-training INT8 quantization and on-target measurement are outside the scope of this release, consistent with the paper.

## Citation

Please cite the archived release (DOI 10.5281/zenodo.20529307; see `CITATION.cff`) and the associated paper.

## License

MIT. See `LICENSE`.
