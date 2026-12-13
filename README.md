# RansomGuard

**Ransomware detection and family classification from network-flow data, with AES-256-GCM protection of the ML pipeline's artifacts.**

This project compares Decision Tree, Random Forest, XGBoost and LightGBM on the UGRansome dataset (149,043 rows, 14 columns). It covers two tasks:

| Task | Target | Best model | Test macro-F1 | MCC |
|------|--------|------------|:-------------:|:---:|
| **Prediction**: Anomaly / Signature / Synthetic Signature | `Prediction` | LightGBM (balanced) | **0.995** | 0.992 |
| **Family**: ransomware family | `Family` | LightGBM (balanced) | **0.472** | 0.410 |

*NS312 Information Security, BS Cyber Security, University of Central Punjab.*

> **Scope:** This is an offline study, and its results hold only for this dataset file. It makes no claim of live-network deployment, zero-day detection or generalisation to future traffic.

---

## Pipeline

```
Inspection ─> Encoding ─> 70/15/15 stratified split ─> Class weighting ─> Random search
     ─> Freeze configs ─> Test once ─> Shuffled-label control ─> 5-fold CV ×2
     ─> Leakage ablation ─> SMOTENC ─> TreeSHAP ─> AES-256-GCM encryption + tamper tests
```

- The run is reproducible: seed 42, and the SHA-256 of the input file is recorded.
- The protocol prevents leakage. Encoders and class weights are fitted on training rows only, and configurations are frozen before the test set is touched.
- The checks include a shuffled-label sanity control, repeated cross-validation and feature-group ablations.
- Every encrypted artifact uses scrypt KDF, per-file salt and nonce, and its file name bound as AAD. Tamper tests cover bit flips, truncation, a wrong passphrase and swapped files.

## Results

| Model comparison (Family) | Confusion matrix (Family) |
|:---:|:---:|
| ![Macro-F1](ransomguard_work/figures/fig2_macro_f1_by_model.png) | ![CM](ransomguard_work/figures/fig3_confusion_matrix_family.png) |

| Leakage ablation | SHAP global importance |
|:---:|:---:|
| ![Ablation](ransomguard_work/figures/fig5_ablation_results.png) | ![SHAP](ransomguard_work/figures/fig6_shap_global_importance.png) |

**Key findings**
- The Prediction task is close to its ceiling. The data caps in-sample accuracy at 99.74%, because 392 rows have the same features as another row but a different label.
- Family classification is much harder. Dropping the `Threats` column cuts Family macro-F1 from 0.47 to 0.26, so `Threats` drives most of that score.
- Class weighting improves recall on rare families.
- All 17 tamper cases were rejected: 16 failed the GCM tag check, and one valid re-encryption failed the manifest hash check. Encrypting and decrypting every artifact took 0.86 s in total, compared with about 19 minutes of training.
- AES-GCM ran at about 1.8 GB/s versus about 40 MB/s for 3DES on the same machine.

Every table is in [`ransomguard_work/tables/`](ransomguard_work/tables) and the run summary is in [`ransomguard_work/results/summary.json`](ransomguard_work/results/summary.json).

## Files

| Path | Description |
|------|-------------|
| `RansomGuard_VSCode_fixed.ipynb` | Full pipeline notebook (runs top to bottom) |
| `ransomguard_work/figures/` | Report figures (300 dpi PNG) |
| `ransomguard_work/tables/` | Main and appendix tables (CSV) |
| `ransomguard_work/results/` | Summary, frozen configs, search space, environment |
| `ransomguard_work/splits/` | Fixed train/val/test split indices and label mappings |
| `requirements.txt` | Python dependencies |

## How to Run

1. Get the dataset. This study used a supplied UGRansome file (149,043 rows). The public [Kaggle distribution](https://www.kaggle.com/datasets/nkongolo/ugransome-dataset) has a different record count, so results will differ if you use it. Place the CSV in the project root as `ugransome.csv`, or set `RG_DATA` to its path. To confirm you have the same file, check its SHA-256:
   ```
   5468236e18279e0c067992707a0caedf6a4946fb2e95ed7e64a56c3034d3d0b7
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook and run all cells. The encryption stage asks for a passphrase, or reads it from `RANSOMGUARD_PASSPHRASE`.

Checkpoints and encrypted artifacts are written to `ransomguard_work/` and are not committed.

## Team

- Muhammad Nabeel Arshad
- Muhammad Zain
- Abdur Rehman

**Supervisor:** Dr. Sehrish Aqeel
