@'
<div align="center">

<img src="[https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=800&size=28&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=750&lines=Employee+Attrition+Intelligence+Portal;End-to-End+MLOps+%26+Drift+Monitoring+System;DVC+%E2%80%A2+MLflow+%E2%80%A2+Optuna+%E2%80%A2+Docker+%E2%80%A2+Streamlit](https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=800&size=28&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=750&lines=Employee+Attrition+Intelligence+Portal;End-to-End+MLOps+%26+Drift+Monitoring+System;DVC+%E2%80%A2+MLflow+%E2%80%A2+Optuna+%E2%80%A2+Docker+%E2%80%A2+Streamlit)" alt="Typing SVG" />

<p align="center">
  <strong>Production-grade MLOps pipeline for real-time retention risk scoring, automated multi-model tournament selection, and statistical feature drift monitoring.</strong>
</p>

<p align="center">
  <a href="[https://employeeattritionprediction-a9vyigst2aekc8u8gl2nt8.streamlit.app](https://employeeattritionprediction-a9vyigst2aekc8u8gl2nt8.streamlit.app)">
    <img src="[https://img.shields.io/badge/](https://img.shields.io/badge/)🚀_LIVE_PORTAL-Launch_Streamlit_App-FF4B4B?style=for-the-badge" alt="Live Portal" />
  </a>
  <a href="[https://github.com/anwesha1719/Employee_Attrition_Prediction/stargazers](https://github.com/anwesha1719/Employee_Attrition_Prediction/stargazers)">
    <img src="[https://img.shields.io/github/stars/anwesha1719/Employee_Attrition_Prediction?style=for-the-badge&color=F59E0B](https://img.shields.io/github/stars/anwesha1719/Employee_Attrition_Prediction?style=for-the-badge&color=F59E0B)" alt="GitHub Stars" />
  </a>
  <a href="[https://github.com/anwesha1719/Employee_Attrition_Prediction/network/members](https://github.com/anwesha1719/Employee_Attrition_Prediction/network/members)">
    <img src="[https://img.shields.io/github/forks/anwesha1719/Employee_Attrition_Prediction?style=for-the-badge&color=10B981](https://img.shields.io/github/forks/anwesha1719/Employee_Attrition_Prediction?style=for-the-badge&color=10B981)" alt="GitHub Forks" />
  </a>
</p>

<p align="center">
  <img src="[https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Scikit--Learn-Champion_Model-F7931E?style=flat-square&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--Learn-Champion_Model-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Optuna-Bayesian_HPT-4C72B0?style=flat-square](https://img.shields.io/badge/Optuna-Bayesian_HPT-4C72B0?style=flat-square)" />
  <img src="[https://img.shields.io/badge/MLflow-Experiment_Tracking-0194E2?style=flat-square&logo=mlflow&logoColor=white](https://img.shields.io/badge/MLflow-Experiment_Tracking-0194E2?style=flat-square&logo=mlflow&logoColor=white)" />
  <img src="[https://img.shields.io/badge/DVC-Reproducible_DAG-945DD6?style=flat-square&logo=dvc&logoColor=white](https://img.shields.io/badge/DVC-Reproducible_DAG-945DD6?style=flat-square&logo=dvc&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat-square&logo=docker&logoColor=white](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat-square&logo=docker&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Pytest-Unit_Tested-0A9EDC?style=flat-square&logo=pytest&logoColor=white](https://img.shields.io/badge/Pytest-Unit_Tested-0A9EDC?style=flat-square&logo=pytest&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Plotly-Interactive_Analytics-3F4F75?style=flat-square&logo=plotly&logoColor=white](https://img.shields.io/badge/Plotly-Interactive_Analytics-3F4F75?style=flat-square&logo=plotly&logoColor=white)" />
</p>

</div>

---

## 🌟 Executive Overview

Employee turnover carries high recruitment and onboarding costs. The **Employee Attrition Intelligence Portal** transforms raw HR workforce data into an automated, reproducible MLOps system that:

1. **Scores Attrition Risk in Real Time:** Delivers instant `Stayed` vs. `Left` verdicts with class probability gauges across **22 engineered workforce features**.
2. **Automates Champion Selection:** Benchmarks tuned candidate classifiers (`RandomForestClassifier`, `SVC`, `GaussianNB`) via **Optuna** and **MLflow**, selecting the optimal production model based on accuracy, F1, latency, and artifact size.
3. **Guards Production Reliability:** Logs live inference requests (`logs/inference_logs.csv`) and runs statistical drift detection (`src/monitor_drift.py`) against reference baselines (`data/processed/X_test.csv`).

---

## 🏆 Production Champion Scorecard

<table>
  <tr>
    <td align="center" width="20%">
      <h3>🌲 Model</h3>
      <code>RandomForestClassifier</code><br/>
      <sub>models/model.pkl</sub>
    </td>
    <td align="center" width="20%">
      <h3>🎯 Accuracy</h3>
      <strong>74.75%</strong><br/>
      <sub>Holdout Test Set</sub>
    </td>
    <td align="center" width="20%">
      <h3>⚖️ Macro F1</h3>
      <strong>0.747</strong><br/>
      <sub>Balanced Precision/Recall</sub>
    </td>
    <td align="center" width="20%">
      <h3>⚡ Latency</h3>
      <strong>8.46 ms</strong><br/>
      <sub>Real-Time Inference</sub>
    </td>
    <td align="center" width="20%">
      <h3>🧬 Features</h3>
      <strong>22 Signals</strong><br/>
      <sub>Engineered HR Pipeline</sub>
    </td>
  </tr>
</table>

---

## 🔄 End-to-End MLOps System Architecture

```mermaid
flowchart LR
    A[("Raw HR Data")] --> B["Data Ingestion & Preprocessing"]
    B --> C["Feature Engineering<br/>22 Signals"]
    C --> D["Optuna HPT & MLflow<br/>employee_hpt.py"]
    D --> E{"Multi-Criteria<br/>Champion Tournament"}
    E -->|"Winner: RandomForest"| F[("models/model.pkl<br/>+ reports/")]
    F --> G["Streamlit Intelligence Portal<br/>app.py"]
    G --> H["Live Inference Logs<br/>logs/inference_logs.csv"]
    H --> I["Statistical Drift Guard<br/>src/monitor_drift.py"]
    I -.->|"Retrain Trigger"| B

    style E fill:#4f46e5,stroke:#818cf8,color:#ffffff
    style G fill:#0f172a,stroke:#38bdf8,color:#ffffff
    style I fill:#065f46,stroke:#34d399,color:#ffffff
Employee_Attrition_Prediction/
├── app.py                        # Streamlit MLOps serving & drift monitoring dashboard
├── employee_hpt.py               # Optuna multi-model hyperparameter tuning script
├── dvc.yaml                      # Reproducible 6-stage DVC pipeline definition
├── dvc.lock                      # Locked pipeline stage & artifact hashes
├── params.yaml                   # Centralized pipeline & hyperparameter config
├── Dockerfile                    # Production container definition
├── requirements.txt              # Python dependencies
├── src/
│   ├── data_ingestion.py         # Raw dataset loading & schema validation
│   ├── data_preprocessing.py     # Cleaning, encoding & train/test splitting
│   ├── feature_engineering.py    # Domain feature creation & scaling pipelines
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


    style E fill:#4f46e5,stroke:#818cf8,color:#ffffff
    style G fill:#0f172a,stroke:#38bdf8,color:#ffffff
    style I fill:#065f46,stroke:#34d399,color:#ffffff
