# Version 2 (December 2026)

## CALCE SOC-reference correction and full re-run
Version 1 built the CALCE SOC reference by integrating current from the first row of each raw DST file with SOC = 0.8 assumed at that row. Only the 25 °C file begins at 80% SOC: the 0 °C file contains a conditioning discharge before the DST, so its labels were offset by about −0.17 and clipped to 0 early, and the 45 °C file contains a charge step, so its training-segment labels saturated at 1.0. NASA labels (built per cycle from measured capacity) are not affected.

Version 2 integrates from the DST start, initializes at SOC = 0.8, and normalizes by the charge actually delivered to cut-off at each temperature (1.76, 1.99, 2.11 Ah at 0, 25, 45 °C), so the reference reaches 0 at cut-off without clipping (`preprocessing/`, `calce_data_v3.npz`). The complete CALCE pipeline was re-run with the split, search space, 300-trial budget and seeds unchanged (`Hardware_aware_NAS_SOC_CALCE_V6.ipynb`, `results_CALCE/*_v6*`).

Effect on results: the CALCE Ideal Zone is now CNN-only (10/10 from both algorithms; v1: mixed CNN/GRU/LSTM), the CALCE main candidate is NSGA-II Trial 283 (CNN, 4,977 params, 0.075 MFLOPs, five-run val MAE 0.0137 ± 0.0014; v1: Trial 136, GRU). NASA results are unchanged.

## Added
- Hand-designed baselines (B1 GRU-32, B2 Conv1D-32×2, B3 LSTM-64×2) under the same five-seed protocol, both datasets (`results_baselines/`).
- Per-seed validation and test MAE for all Ideal Zone candidates and baselines.
- Supplementary Tables S1 (NASA, 15 pairs) and S2 (CALCE, 45 pairs) Wilcoxon CSVs; Figure S1 (CALCE partition SOC ranges).
- Optuna study objects with per-trial timestamps (search cost reported in Section 3.4).

# Version 1 (June 2026)
Initial release accompanying the Journal of Energy Storage submission.
