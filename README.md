# churn-prediction-api

[![CI](https://github.com/nikhil2sharma/churn-prediction-api/actions/workflows/ci.yml/badge.svg)](https://github.com/nikhil2sharma/churn-prediction-api/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-served-009688)
![ROC AUC](https://img.shields.io/badge/ROC%20AUC-0.823-success)
![License](https://img.shields.io/badge/license-MIT-green)

An end-to-end churn prediction service: a scikit-learn training pipeline with a
quality gate, and a FastAPI app that serves the model. Runs locally with `uv` or
as a Docker container.

> The dataset is synthetic. It's generated so that churn depends on contract
> type, monthly charges and support calls, which gives the model a real signal
> to learn.

## Quick start

```bash
uv sync
uv run churn-train                     # trains, prints metrics, saves models/
uv run uvicorn churn_api.api:app --reload
```

Open http://localhost:8000/docs for the Swagger UI, or:

```bash
curl -X POST localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"age": 30, "contract_type": 0, "monthly_charges": 480, "support_calls": 10}'
```

```json
{"churn": true, "probability": 0.9397, "model_version": "1.0.0"}
```

### Docker

```bash
docker build -t churn-api .            # trains the model during the build
docker run --rm -p 8000:8000 churn-api
```

## How it works

```mermaid
flowchart LR
  A[make_dataset<br/>synthetic customers] --> B[train/test split] --> C[RandomForest]
  C --> D{quality gate<br/>ROC AUC ≥ 0.70}
  D -- pass --> E[(models/<br/>model.joblib + metadata.json)]
  D -- fail --> X[refuse to save]
  E --> F[FastAPI<br/>model loaded at startup]
  G[client] -- POST /predict --> F
  F -- churn, probability, model_version --> G
```

- **Training** (`churn-train`) reports accuracy, ROC AUC and the majority-class
  baseline, and refuses to save a model whose AUC is below `--min-auc`.
- **Artifacts**: `models/model.joblib` plus `metadata.json` (version, timestamp,
  features, metrics). Models are not committed to git.
- **Serving**: the model is loaded once in the FastAPI lifespan hook. If it's
  missing, `/health` reports `model_missing` and `/predict` returns `503`
  instead of crashing.
- **Validation**: Pydantic rejects out-of-range input (e.g. `age < 18`,
  `contract_type` not 0/1) with `422`.

## Results

From a default run of `uv run churn-train` (2,000 synthetic customers, 80/20 split, seed 42):

| Metric | Value |
| --- | --- |
| ROC AUC | **0.823** |
| Accuracy | **78.5%** |
| Majority-class baseline | 72.0% |

The baseline is reported next to accuracy on purpose: with 72% of customers not
churning, a model that always predicts "no churn" already scores 72%, so AUC is
the metric the quality gate checks.

## Design decisions

- **AUC, not accuracy, gates the model.** With 72% non-churners, accuracy hides a useless model; the gate checks ROC AUC and the baseline is printed next to accuracy.
- **Quality gate in training, not in review.** `churn-train` refuses to save a model below `--min-auc`, so a bad model can't reach the API.
- **Model metadata travels with the model.** `metadata.json` (version, features, metrics) lets `/predict` return `model_version`, so every prediction is traceable.
- **Fail soft when the model is missing.** `/health` reports `model_missing` and `/predict` returns `503` instead of crashing the service.
- **Synthetic data on purpose.** No customer data anywhere; churn is generated from contract type, charges and support calls so the model has a real signal.

## API

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | `{"status": "ok", "model_version": "1.0.0"}` |
| `POST` | `/predict` | churn flag, probability and model version |
| `GET` | `/docs` | interactive API docs |

Request fields: `age` (18–100), `contract_type` (0 = monthly, 1 = yearly),
`monthly_charges` (≥ 0), `support_calls` (≥ 0).

Set `CHURN_MODEL_DIR` to load the model from a different directory.

## Development

```bash
uv run pytest        # trains small models in temp dirs; no setup needed
uv run ruff check .
```

CI runs lint, tests, a training run and a Docker build on every push.

## Project layout

```
src/churn_api/
    data.py      synthetic dataset
    train.py     training, metrics, quality gate, churn-train CLI
    schemas.py   request/response models
    api.py       FastAPI app
tests/
Dockerfile
```

## Roadmap

- [ ] Track experiments with MLflow
- [ ] Batch prediction endpoint
- [ ] Drift check on incoming requests

## License

MIT
