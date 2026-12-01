# 🎯 Employee Attrition Intelligence Portal

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://employeeattritionprediction-a9vyigst2aekc8u8gl2nt8.streamlit.app)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Champion%20Model-F7931E?logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-0194E2?logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-Pipeline%20%26%20Data%20Versioning-945DD6?logo=dvc&logoColor=white)
![Optuna](https://img.shields.io/badge/Optuna-Hyperparameter%20Tuning-4C72B0)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Automated%20Tests-0A9EDC?logo=pytest&logoColor=white)

An end-to-end **MLOps machine learning system** and interactive **Streamlit Intelligence Portal** that predicts employee attrition risk in real time, tracks multi-model Optuna tournament benchmarks, and monitors production statistical data drift.

🔗 **Live App:** [Employee Attrition Intelligence Portal](https://employeeattritionprediction-a9vyigst2aekc8u8gl2nt8.streamlit.app)

---

## ✨ Key Features

- **🔮 Real-Time Attrition Risk Scoring:** Interactive inference portal with class probability gauges and retention verdicts (`Stayed` vs. `Left`) served by the production champion model.
- **🏆 Multi-Criteria Model Lineage & Benchmark:** Automated tournament selection across tuned candidate classifiers (Random Forest, SVM, GaussianNB, etc.) evaluating validation accuracy, macro F1, inference latency, and artifact size.
- **📡 Production Logging & Statistical Drift Guard:** Captures live inference payloads (`logs/inference_logs.csv`) and detects feature distribution shifts against reference baselines (`data/processed/X_test.csv`).
- **🔁 Reproducible DVC + Optuna + MLflow Pipeline:** Modular 6-stage pipeline driven by `params.yaml`, hyperparameter optimization (`employee_hpt.py`), experiment logging, unit tests (`pytest`), and Docker containerization.

---

## 📊 Champion Model Performance

| Metric / Attribute | Value |
| :--- | :--- |
| **Champion Algorithm** | `RandomForestClassifier` (`models/model.pkl`) |
| **Test Accuracy** | **74.75%** |
| **Macro F1 Score** | **0.747** |
| **Inference Latency** | **8.46 ms** |
| **Feature Count** | **22 engineered HR & engagement features** |

---

## 🏗️ Project Architecture

```text
Employee_Attrition_Prediction/
├── app.py                        # Streamlit MLOps serving & drift monitoring dashboard
├── employee_hpt.py               # Optuna multi-model hyperparameter tuning script
├── dvc.yaml                      # Reproducible DVC pipeline stages
├── dvc.lock                      # Locked pipeline stage & artifact hashes
├── params.yaml                   # Centralized pipeline & hyperparameter config
├── Dockerfile                    # Container build definition for production serving
├── requirements.txt              # Python dependencies
├── src/
│   ├── data_ingestion.py         # Raw dataset loading & validation
│   ├── data_preprocessing.py     # Cleaning, encoding & train/test splitting
│   ├── feature_engineering.py    # Domain feature creation & transformations
│   ├── model_building.py         # Champion model training & serialization
│   ├── model_evaluation.py       # Multi-criteria benchmarking & report generation
│   └── monitor_drift.py          # Inference logging & statistical drift detection
├── tests/
│   ├── test_data.py              # Data schema & preprocessing unit tests
│   ├── test_model.py             # Model artifact & prediction output tests
│   └── test_monitoring.py        # Inference logger & drift analysis tests
├── models/
│   └── model.pkl                 # Serialized production champion model
├── reports/
│   ├── model_selection.json      # Champion selection rationale & criteria
│   ├── model_comparison.csv      # Candidate model tournament leaderboard
│   ├── metrics.json              # Final evaluation metrics
│   └── evaluation_details.json   # Detailed classification & confusion metrics
└── data/
    ├── raw/                      # Original HR attrition dataset
    └── processed/                # Processed train/test splits & drift baselines
