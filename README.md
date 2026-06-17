# Public Pulse Intelligence System (PPIS)
## A Federated Explainable AI Framework for Multi-Domain Governance Intelligence

**Version:** 1.0 | **Status:** Production-Ready | **License:** Apache 2.0

---

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Initialize databases
python scripts/setup_database.py

# 3. Start the API server
python -m uvicorn src.api.main:app --host 0.0.0.0 --port 8000 --reload

# 4. Open dashboard
open http://localhost:8000
```

## Architecture Overview

```
ppis/
├── src/
│   ├── data/          # Ingestion, validation, normalization
│   ├── nlp/           # Multilingual sentiment, emotion, topic
│   ├── ml/            # Forecasting, anomaly detection, classification
│   ├── causal/        # Causal discovery & effect estimation
│   ├── gnn/           # Graph Neural Networks for spillover
│   ├── xai/           # LIME, SHAP, causal explanations
│   ├── simulation/    # Digital twin & policy simulation
│   ├── compliance/    # Fairness, privacy, audit
│   ├── federated/     # Federated learning nodes
│   └── api/           # FastAPI endpoints
├── config/            # YAML configurations
├── static/            # Frontend assets
├── templates/         # HTML templates
├── tests/             # Full test suite
└── scripts/           # Utility scripts
```

## Key Capabilities

| Feature | Description |
|---------|-------------|
| **Federated Learning** | FedAvg across 28 state nodes — zero raw data exposure |
| **Multilingual NLP** | 10+ Indian languages — Hindi, Tamil, Telugu, Bengali… |
| **Triple XAI** | LIME (local) + SHAP (global) + Causal (counterfactual) |
| **Causal Inference** | DoWhy — PC algorithm, backdoor adjustment, ATE estimation |
| **GNN Spillover** | PyTorch Geometric — district-to-district policy propagation |
| **Policy Simulation** | Monte Carlo digital twin — 10,000 scenario runs |
| **Fairness Audit** | Demographic parity, equalized odds, ε-differential privacy |
| **Compliance** | NIST AI RMF, ISO/IEC 42001, EU AI Act, DPDP 2023 |

## Performance Targets

- Decision latency: **< 2 hours** (from raw data to insights)
- Prediction accuracy: **> 85%** (risk classification)
- API response time: **< 500ms**
- Privacy: **ε = 0.8** differential privacy
- Explainability coverage: **100%**
