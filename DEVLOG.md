# Research log · Aircraft Engine RUL

[Project overview](README.md) · [Türkçe](DEVLOG.tr.md)

## 31 December 2026 — Dataset visualization and research documentation

Added the FD001 training-engine lifetime histogram and a bilingual Pearson correlation chart based on the existing exploratory analysis. The showcase now documents the dataset structure, the engine-level 80/20 development split and the distinction between descriptive correlations and model performance. The official test set and unpublished model results remain separate.

## 29 December 2026 — Robustness experiment design

**Question:** How does a time-series estimator respond when important sensor channels are unavailable?

The current research uses NASA C-MAPSS FD001 simulated turbofan data. The experimental workflow separates engines across training and validation, retains the official independent test set, and learns preprocessing only from training data. Classical baselines are compared with Long Short-Term Memory (LSTM) models.

The robustness experiment contrasts standard training, Random Sensor Dropout (RSD) and Importance-Aware Sensor Dropout (IASD) under comparable masking conditions. The purpose is to isolate the masking policy rather than assume a more complex method must outperform a simpler one.

**Engineering lesson:** A clean-data score is not sufficient to establish robustness. Missing-channel conditions, repeated runs and independent evaluation are equally important.

**Next research steps:** Review error behavior across sensor-loss conditions, document the limits of the experiment and plan evaluation beyond the initial benchmark.

This is a public research note, not a release of unpublished results or thesis materials. It does not establish suitability for operational aircraft maintenance.
