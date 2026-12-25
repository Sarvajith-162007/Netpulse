# NetPulse: Real-Time Network Telemetry Analysis & Forward Packet-Loss Prediction

**Course / Evaluation**: 19MAM56 – Advanced Machine Learning Lab (CAT II Project Work)  
**Institution**: Coimbatore Institute of Technology, Department of Computing – AI & ML  
**Workspace Root**: `D:\Sarvajith(clg)\Projects\Network analysis (Spotify)\Netpulse`  

---

## 1. Project Overview & Validated Objective

NetPulse monitors active network telemetry across a 9-router, 13-link enterprise topology (`R1` through `R9`) polled at 15-second intervals.

### Primary Prediction Task:
* **Forward Network Impairment Prediction ($\Delta t = +15\text{ seconds}$)**:
  Predict whether a router link will experience packet loss or an outage in the next 15-second polling cycle, using **strictly preceding and current telemetry ($T \le t$)**:
  $$Y_{t+15\text{s}} = \begin{cases} 1 & \text{if } \text{packet\_loss}_{t+15\text{s}} > 0 \text{ or } \text{LABEL}_{t+15\text{s}} \in \{1, 2\} \\ 0 & \text{if Normal Operation (LABEL}_{t+15\text{s}} = 0) \end{cases}$$
* **Secondary Task**: 3-Class link state prediction (`0: Normal`, `1: Degraded`, `2: Outage`).

---

## 2. Model Performance Summary (Unseen Holdout Scenario: Dataset 03)

| Model Architecture | PR-AUC | ROC-AUC | F1-Score | Precision | Recall | Balanced Acc |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Majority Class (Zero-R)** | 0.2613 | 0.5000 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |
| **Persistence Baseline** | 0.6414 | 0.8381 | 0.7608 | 0.7608 | 0.7609 | 0.8381 |
| **Logistic Regression (Balanced)** | 0.7944 | 0.9167 | 0.7212 | 0.6261 | 0.8503 | 0.8353 |
| **Random Forest (Balanced)** | 0.8288 | 0.9313 | 0.7439 | 0.6411 | 0.8860 | 0.8553 |
| **XGBoost (Tuned)** | 0.8422 | 0.9352 | 0.7534 | 0.6599 | **0.8777** | 0.8589 |
| **LightGBM (Tuned, Default Thresh)** | **0.8437** | **0.9351** | 0.7648 | 0.6930 | 0.8531 | **0.8597** |
| **LightGBM (Validation-Tuned Thresh: 0.5802)** | **0.8437** | **0.9351** | **0.7690** | **0.7213** | 0.8234 | 0.8554 |

---

## 3. Directory Layout

Netpulse/
├── app.py                      # Flask application factory & WSGI server entry point
├── configs/
│   └── model_config.yaml       # Centralized hyperparameters & paths
├── src/
│   ├── api/
│   │   ├── routes.py           # REST endpoints (/health, /api/model-info, /api/predict)
│   │   ├── schemas.py          # Request validation, bounds checking, link whitelist
│   │   └── history_store.py    # Thread-safe in-memory per-link sliding window
│   ├── data_validation.py      # Schema, missingness, duplicate & leakage audits
│   ├── preprocessing.py        # Preprocessing pipeline (imputer, scaler, encoder)
│   ├── feature_engineering.py  # Backward lags & rolling feature generation
│   ├── train_baseline.py       # Baselines (Majority, Persistence, LR, RF)
│   ├── tune_models.py          # Optuna chronological inner-split tuning
│   ├── train_advanced.py       # Advanced gradient boosting (XGBoost, LightGBM)
│   ├── evaluate.py             # Metric calculation & plot generation
│   ├── inference.py            # Production inference wrapper
│   └── verify_model_readiness.py # Stage 4 automated verification suite
├── artifacts/
│   └── best_model_pipeline.joblib # Serialized inference pipeline artifact
├── templates/
│   └── index.html              # Full-screen Data Canvas HTML shell (16 workspaces)
├── static/
│   ├── css/
│   │   ├── style.css           # Core dark scientific design system & variables
│   │   ├── canvas.css          # Draggable 12-column grid, handles, maximize/collapse
│   │   └── components.css      # Command palette, toasts, gauges, topology styles
│   └── js/
│       ├── api.js              # Centralized HTTP client for all Flask endpoints
│       ├── state.js            # Reactive Pub/Sub event store & user settings
│       ├── cursor-fx.js        # Ambient particle canvas & cursor spotlight
│       ├── chart-manager.js    # Chart.js lifecycle management & themes
│       ├── topology.js         # Interactive 9-router node-link SVG topology graph
│       ├── canvas.js           # Draggable, resizable, customizable panel engine
│       ├── prediction-studio.js# Single probe studio, presets, gauge, replay engine
│       ├── batch-analysis.js   # Client-side CSV parser, batch submission, filters
│       ├── workspaces.js       # Navigation rail, 16 workspace views, Ctrl+K palette
│       └── main.js             # Runtime orchestrator & application entry point
├── tests/
│   └── test_api.py             # Pytest automated test suite (12 test cases)
├── reports/
│   ├── stage_1_dataset_audit_report.md
│   ├── stage_2_preprocessing_baseline.md
│   ├── stage_3_advanced_models.md
│   ├── stage_4_model_readiness.md
│   ├── stage_5_flask_api.md
│   ├── stage_6_interactive_data_canvas.md # Stage 6 Data Canvas architecture report
│   ├── metrics/
│   └── plots/
├── requirements.txt
├── pytest.ini
└── README.md
```

---

## 4. Inference Contract (For API Backend Integration)

### Input Telemetry Contract:
```python
from src.inference import NetPulsePredictor

predictor = NetPulsePredictor("artifacts/best_model_pipeline.joblib")

# Single probe payload (no target labels needed)
telemetry_event = {
    "timestamp": 1751545800,
    "link": "R1-R9",
    "packet_loss": 0.0,
    "jitter": 0.12,
    "outflow_Router": 4.65,
    "inflow_Router": 4.65,
    "resolve": 0.03,
    "ttl": 62.0,
    "probe_duration": 0.0,
    "rtt": 1.45
}

# Real-time forward prediction
result = predictor.predict_probe(telemetry_event)
# Output: {'predicted_impairment_probability': 0.1973, 'predicted_impairment_event': 0, 'decision_threshold': 0.5802}
```

---

## 5. Execution Commands (PowerShell)

```powershell
# Navigate to project root
cd "D:\Sarvajith(clg)\Projects\Network analysis (Spotify)\Netpulse"

# Run dataset verification & audit
python src/data_validation.py

# Run baseline models
python src/train_baseline.py

# Run Optuna hyperparameter optimization
python src/tune_models.py

# Run advanced models and generate evaluation artifacts
python src/train_advanced.py

# Run final model readiness and robustness checks
python src/verify_model_readiness.py

# Run Flask automated test suite
pytest -v tests/

# Launch production WSGI server (Waitress on 0.0.0.0:7860)
python app.py

# Launch development debug server
python app.py --dev
```

---

## 6. Stage 5: Flask REST API Endpoints

| Method | Endpoint | Description | Status Code |
| :---: | :--- | :--- | :---: |
| `GET` | `/health` | Cluster uptime, model readiness, and health status | `200` / `503` |
| `GET` | `/api/model-info` | Verified model architecture, threshold (0.5802), features, and metrics | `200` |
| `POST` | `/api/predict` | Single-probe forward impairment prediction (+15s) with sliding history | `200` / `400` |
| `POST` | `/api/predict/batch` | High-throughput batch telemetry ingestion and per-record evaluation | `200` / `400` |
| `GET` | `/api/history` | Inspect active per-link sliding-window buffers | `200` |
| `GET` | `/` | Minimal dashboard landing page proving Flask template rendering | `200` |

### Sample Telemetry Prediction Request:
```powershell
$body = @{
    timestamp = 1751545800
    link = "R1-R9"
    packet_loss = 0.0
    jitter = 0.12
    outflow_Router = 4.65
    inflow_Router = 4.65
    resolve = 0.03
    ttl = 62.0
    probe_duration = 0.0
    rtt = 1.45
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://127.0.0.1:7860/api/predict" -Method Post -Body $body -ContentType "application/json"
```

### Response:
```json
{
  "link": "R1-R9",
  "timestamp": 1751545800,
  "predicted_impairment_probability": 0.1973,
  "predicted_impairment_event": 0,
  "decision_threshold": 0.5802,
  "status": "NORMAL",
  "prediction_horizon_seconds": 15,
  "history_depth": 0,
  "cold_start": true,
  "model_architecture": "LightGBM"
}
```

---

## 7. Stage 6: NetPulse Interactive Data Canvas

A specialized, full-screen scientific observability and prediction platform built with HTML5, CSS3, Vanilla JS, and Chart.js, served directly by Flask:

- **Full-Screen Custom Canvas**: Freely draggable and resizable panels, maximize/minimize, grid snapping, and layout persistence via `localStorage`.
- **16 Unified Analytical Workspaces**:
  1. *Overview Canvas* (8-panel modular operations dashboard)
  2. *Network Topology Explorer* (Interactive 9-router node-link SVG graph with pan/zoom)
  3. *Prediction Studio* (Single-probe telemetry testing with presets, radial risk gauge, and sequence replay)
  4. *Batch Analysis Studio* (Browser-side CSV drag-and-drop parsing, batch evaluation, and export)
  5. *Time-Series Explorer* (Multi-metric temporal telemetry plotting with dual axes)
  6. *Statistical Explorer* (Latency histograms and cross-variable scatter correlations)
  7. *Model Evaluation Lab* (Comparative metrics matrix, PR curves, and ROC curves)
  8. *Model Explainability* (Tree SHAP split gain feature importance rankings)
  9. *Feature Lab* (Interactive 34-feature dictionary and transformation lookup)
  10. *Data Quality Lab* (Validation checklist, monotonic sequence test, zero-variance audit)
  11. *Link Comparison* (Side-by-side risk and latency inspection across router links)
  12. *Scenario Studio* (What-if telemetry experimentation sliders)
  13. *Prediction History* (Sliding-window buffer state browser and reset control)
  14. *Data Import* (Client-side file import hub)
  15. *Reports & Exports* (One-click print view and JSON evaluation downloads)
  16. *Settings & Personalization* (Motion toggles, particles toggle, density modes)
- **Command Palette (`Ctrl+K` or `/`)**: Quick keyboard navigation across all 16 workspaces and actions.
- **Ambient Cursor Reactivity**: Ambient particle network background with cursor-following spotlight.


