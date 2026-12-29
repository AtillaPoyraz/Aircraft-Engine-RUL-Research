<div align="center">

# Aircraft Engine RUL Research

### Machine learning for predictive maintenance

![Status](https://img.shields.io/badge/Status-Academic%20Research-345995?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Development log](DEVLOG.md)

</div>

## The engineering problem

Aircraft engines produce multivariate sensor time series as their operating condition changes. **Remaining Useful Life (RUL)** is the estimated number of operating cycles until a defined end-of-life condition. In predictive-maintenance research, a useful estimator must do more than fit clean historical data: it should also be evaluated when sensor information is incomplete.

This master's-level computer engineering research focuses on **robust time-series regression under sensor loss** using simulated turbofan degradation data.

## Research question

> Under an identical model architecture and comparable masking severity, how does importance-aware sensor masking compare with random masking when critical sensor channels are unavailable?

The goal is to isolate the effect of the masking policy, rather than claim a new neural-network architecture or assume that a more complex method is necessarily better.

## Research dataset

| Aspect | Description |
| --- | --- |
| Dataset | NASA C-MAPSS (Commercial Modular Aero-Propulsion System Simulation), FD001 |
| Observations | Multivariate simulated turbofan operating cycles |
| Inputs | Sensor measurements selected and standardized using training data only |
| Target | Remaining useful life in operating cycles |
| Evaluation | Engine-level training/validation separation and an independent official test set |

## Research methodology

```mermaid
flowchart TD
    A["NASA C-MAPSS FD001"] --> B["Engine-level data split"]
    B --> C["Training-only sensor selection and scaling"]
    C --> D["Time-series window construction"]
    D --> E["Mean, Ridge and Random Forest baselines"]
    D --> F["LSTM regression"]
    F --> G["Standard training"]
    F --> H["Random sensor dropout"]
    F --> I["Importance-aware sensor dropout"]
    E --> J["Independent performance evaluation"]
    G --> J
    H --> J
    I --> J
    J --> K["Error and sensor-loss robustness analysis"]
```

The diagram summarizes the experimental workflow; it is not an aircraft maintenance procedure.

### Experimental design

- **Classical baselines:** Mean prediction, Ridge regression and Random Forest provide reference points for interpreting learned temporal models.
- **Long Short-Term Memory (LSTM):** A recurrent neural network estimates RUL from sequences rather than isolated measurements.
- **Random Sensor Dropout (RSD):** Whole sensor channels are randomly masked during training to explore robustness to missing observations.
- **Importance-Aware Sensor Dropout (IASD):** Training-time channel selection is informed by model-based sensor importance; it is compared with random masking using the same architecture and comparable masking severity.
- **Controlled evaluation:** Compare clean inputs, random channel loss and critical channel loss across repeated experiments. Fit preprocessing on training engines only and keep the official test set independent of model selection.

## Evaluation and reproducibility

| Measure | What it examines |
| --- | --- |
| MAE — Mean Absolute Error | Average absolute prediction error |
| RMSE — Root Mean Squared Error | Sensitivity to larger errors |
| R² — coefficient of determination | Explained variation in the target |
| PHM — Prognostics and Health Management score | Asymmetric penalty for early versus late predictions |
| Robustness analysis | Changes in prediction error under sensor-channel loss |

The research emphasizes repeatable seeds, consistent preprocessing, comparable experimental conditions, data-leakage prevention and explicit error analysis. A GPU-enabled Ubuntu research workstation supports the PyTorch workflow using AMD ROCm.

## Research environment

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![AMD ROCm](https://img.shields.io/badge/AMD-ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white)

## Status and limitations

Academic research is ongoing. The methodology above describes the research experiments; final numerical results, model rankings, unpublished thesis materials and experimental artifacts are not published here. Simulated benchmark performance does not establish suitability for real aircraft or certified maintenance decisions.

## About this repository

This public showcase documents the research problem, workflow and engineering approach. Private source code, experiment files and unpublished research remain separate.

Developed by: [Atilla Poyraz](https://github.com/AtillaPoyraz) · [LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/)
