# Rhythm Irregularity and Morphology Consistency Associated with Patient-Level AI Arrhythmia Detection Performance: Largely Explained by Ectopic Beat Composition

Code and derived data for the article

> Yu Y, Li Y, Qiao L, Liu A. Rhythm Irregularity and Morphology Consistency Associated with Patient-Level AI Arrhythmia Detection Performance: Largely Explained by Ectopic Beat Composition. *Frontiers in Physiology* (under review).

Three single-beat deep-learning classifiers (1D-ResNet, BiLSTM, Trans-Enc) were trained with patient-grouped five-fold cross-validation and three random seeds on three PhysioNet databases. Their predictions were analyzed at the recording level, by relating detection sensitivity to rhythm irregularity (RI) and QRS morphology consistency (MC) with and without adjustment for ectopic beat composition, and at the beat level, by comparing missed and detected ectopic beats within patients.

## Data

The raw recordings are not redistributed here. Download them from PhysioNet:

| Database | Source | Recordings / patients analyzed |
|---|---|---|
| MIT-BIH Arrhythmia Database | https://physionet.org/content/mitdb/1.0.0/ | 44 / 43 (paced recordings 102, 104, 107, 217 excluded) |
| St Petersburg INCART 12-lead Arrhythmia Database | https://physionet.org/content/incartdb/1.0.0/ | 75 / 32 |
| MIT-BIH Supraventricular Arrhythmia Database | https://physionet.org/content/svdb/1.0.0/ | 78 / 78 |

## Environment

The notebooks were run on Google Colab with a single NVIDIA A100 GPU, using Python 3.13, PyTorch 2.14 (CUDA 13.0), NumPy 2.4, wfdb 4.3, NeuroKit2 0.3, PyWavelets 1.8, and statsmodels 0.15.

All notebooks read and write under one Google Drive folder, set at the top of each notebook:

```python
DRIVE_BASE = '/content/drive/MyDrive/patient-f1'
```

Expected layout:

```
patient-f1/
├── data/            # raw PhysioNet archives: mit-bih.zip, incartdb.zip, svdb.zip
├── code/            # the notebooks of this repository (models.ipynb is imported by trainCV)
├── processed/       # preprocessed beat windows, labels, and the recording-to-patient map
└── result/
    ├── fold_*                # fold assignments (written by genFoldSplits, read by trainCV)
    ├── predictions_v2/       # out-of-fold predictions, one folder per seed
    ├── train_logs_v2/        # training logs and per-fold metrics
    └── analysis_v2/          # features, metrics, regression, beat-level results, figures
```

## Running order

| Step | Notebook | What it does | Main outputs |
|---|---|---|---|
| 1 | `dataLoader.ipynb` | Reads the raw records, maps annotations to the AAMI classes, resamples to 360 Hz, filters, denoises, and extracts 250-sample two-lead beat windows | `processed/` (including `record_subject_map.csv`) |
| 2 | `genFoldSplits.ipynb` | Assigns patients to five folds per database | `fold_splits_*.json`, `fold_subjects_*.json`, `fold_assignment_*.csv` |
| 3 | `trainCV.ipynb` | Trains the three classifiers (defined in `models.ipynb`) on each database with three seeds (42, 123, 2026): patient-level validation split, epoch selection, refitting on all training patients | `predictions_v2/`, `train_logs_v2/` |
| 4 | `computeWfdbFeatures.ipynb` | Signal-quality, QRS, and heart-rate features at the native sampling rate | `patient_wfdb_features.csv` |
| 5 | `computeMorphFeatures.ipynb` | MC and QRS permutation entropy on the preprocessed beats | `patient_morph_features.csv` |
| 6 | `mergeFeatures.ipynb` | Merges features, computes RI and ectopic beat composition, Table 1 | `patient_features_v2.csv`, `table1_v2.csv`, `composition_*.csv`, `preprocessing_comparison.csv` |
| 7 | `computePatientMetrics.ipynb` | Recording-level sensitivities and pooled classification performance from the predictions | `patient_metrics_v2.csv`, `pooled_performance_v2.csv`, `perfold_performance_v2.csv`, confusion matrices |
| 8 | `runRegression.ipynb` | Focal and adjusted models, per-database models, ten-feature model, cross-validated R², leave-one-database-out validation, robustness analyses | `analysis_v2/regression/` |
| 9 | `beatLevelAnalysis.ipynb` | Beat-level prematurity and similarity, within-patient logistic models, sensitivity analyses, AUCs | `analysis_v2/beat_level/` |
| 10 | `plotPaperFigures.ipynb` | Figures 1 to 8 and Supplementary Figures S1 and S2 | `analysis_v2/figures_paper/` |

Steps 4 to 6 do not depend on step 3 and can run while the classifiers are training.

## Results in the article

| Article | File |
|---|---|
| Table 1 | `analysis_v2/table1_v2.csv` |
| Table 2, Supplementary Table S2 | `analysis_v2/pooled_performance_v2.csv`, `confusion_<db>_<model>_seed<k>.csv` |
| Table 3 | `analysis_v2/regression/main_models.csv`, `per_database.csv` |
| Table 4 | `analysis_v2/regression/lodo.csv` |
| Figure 7 | `analysis_v2/regression/subset_models.csv` |
| Table 5 | `analysis_v2/beat_level/primary_analysis.csv`, `isolated_models.csv` |
| Supplementary Table S5 | `analysis_v2/beat_level/beat_models.csv`, `patient_link.csv`, `auc.csv` |
| Supplementary Tables S3 and S4 | `analysis_v2/regression/sensitivity.csv`, `subject_level.csv`, `vif.csv` |

## Derived data in this repository

- Fold assignments and the recording-to-patient mapping
- Recording-level features and outcomes
- Out-of-fold predictions of every classifier and seed (`predictions_v2/`)
- Beat-level measures and the number of misses among the nine predictions (`beats.csv.gz`)

With these files, the recording-level analyses (steps 7 and 8) can be rerun without retraining the classifiers. The beat-level analysis (step 9) and the figures also read the raw records and the preprocessed beats, which are regenerated by step 1.

## License

Released under the MIT License (see `LICENSE`).

## Citation

```bibtex
@article{yu2026rimc,
  title   = {Rhythm Irregularity and Morphology Consistency Associated with Patient-Level AI Arrhythmia Detection Performance: Largely Explained by Ectopic Beat Composition},
  author  = {Yu, Yuping and Li, Yongjun and Qiao, Lianping and Liu, Anzhan},
  journal = {Frontiers in Physiology},
  year    = {2026},
  note    = {Under review}
}
```
