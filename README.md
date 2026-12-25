# Real-Time Fraud Detection

[![CI](https://github.com/vid6848/fraud-detection/actions/workflows/ci.yml/badge.svg)](https://github.com/vid6848/fraud-detection/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/vid6848/fraud-detection/graph/badge.svg)](https://codecov.io/gh/vid6848/fraud-detection)
![Python 3.13](https://img.shields.io/badge/python-3.13-3776AB?logo=python&logoColor=white)
![React 19](https://img.shields.io/badge/react-19-61DAFB?logo=react&logoColor=black)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Scores card transactions as they arrive, explains each alert, and gives analysts a live dashboard to review them. The model is trained on 284,807 real transactions, of which 0.17% are fraud.

**[Dashboard](https://fraud-detection-indol.vercel.app)** · **[API docs](https://fraud-detection-zb2m.onrender.com/docs)** · **[Model write-up](docs/model_results.md)** · **[Technical reference](docs/reference.md)**

![Live feed of scored transactions with risk levels and reasons](docs/screenshots/live-feed.png)

The landing page is public. The analyst pages need a login, and demo credentials are available on request. The API runs on a free plan, so the first request after a quiet spell can take one to two minutes.

## Contents

- [Overview](#overview)
- [Results](#results)
- [Features](#features)
- [Architecture](#architecture)
- [Machine learning](#machine-learning)
- [Design decisions](#design-decisions)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [API](#api)
- [Data model](#data-model)
- [Security](#security)
- [Monitoring](#monitoring)
- [Testing and CI](#testing-and-ci)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Possible improvements](#possible-improvements)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Overview

Card fraud is rare, costly and time-sensitive. A useful system has to find a few frauds among thousands of normal payments, keep false alarms low enough for people to review, and explain why it raised each alert.

This project covers that whole path: data analysis, model training, a scoring API, storage, a live dashboard, drift monitoring and deployment. The live feed replays held-out transactions that the model did not see in training.

## Results

Measured on a held-out test period that comes after the training data: 42,721 transactions, 52 of them fraud.

| Metric | Result | 95% interval |
|---|---|---|
| Frauds caught (recall) | **75%** (39 of 52) | 63% to 86% |
| Alerts that were real fraud (precision) | **81%** (39 of 48) | 68% to 91% |
| PR-AUC (random guessing scores about 0.001) | **0.744** | 0.62 to 0.86 |
| Fraud dollars caught | **61.5%** | 30% to 93% |
| Cost saved, at $5 per analyst review | **$3,556** of $6,169 | $1,112 to $7,204 |
| Scoring time, p50 / p99 on a laptop | **6.6 ms / 8.0 ms** | |

I reran the modelling as a [public Kaggle notebook](https://www.kaggle.com/code/vidhi017/credit-card-fraud-time-split-costs-and-calibration). It caught the same 39 of 52 frauds with 9 false alarms, and PR-AUC came out at **0.755** (95% interval 0.64 to 0.86). The likely cause of the small gap is different library versions. The table above describes the original run in this repo.

The intervals are wide because the test period has only 52 frauds. Accuracy is left out on purpose: a model that never flags anything would score over 99.8%.

<details>
<summary>How the four models compared on validation data</summary>

| Model | Best way of handling imbalance | PR-AUC | Recall at 90% precision |
|---|---|---|---|
| **Random Forest** (chosen) | Class weights | **0.880** | 0.80 |
| XGBoost | None | 0.864 | 0.82 |
| Logistic Regression | Class weights | 0.815 | 0.66 |
| Decision Tree | None | 0.778 | 0.71 |

The top two are within noise of each other on 56 validation frauds. The rule set in advance was the highest validation PR-AUC.

</details>

## Features

| Area | What it does |
|---|---|
| **Scoring** | Returns a calibrated fraud probability and a LOW, MEDIUM or HIGH risk level, one transaction at a time or in batches of up to 1,000. |
| **Explanations** | Lists the five inputs that moved a score most, using SHAP values and plain descriptions. |
| **Rules layer** | Adds reason codes for tiny amounts and night hours, and can raise LOW to MEDIUM when both apply. |
| **Alert queue** | Raises an alert for each MEDIUM or HIGH transaction. Analysts confirm fraud or mark a false alarm, with a note. |
| **Live dashboard** | Shows transactions, alerts, model results and API health as they change. |
| **Simulator** | Streams held-out transactions at a fixed rate or at their original pace, then reports how many frauds were caught. |
| **Drift monitoring** | Compares live scores with the training scores and labels the result OK, Watch or Alert. |
| **Accessibility** | Pages pass automated axe-core checks for WCAG 2.1 A and AA in light and dark themes, and work from the keyboard. |

![Alert detail showing the transaction, its SHAP explanation and the review buttons](docs/screenshots/alert-detail.png)

## Architecture

```mermaid
flowchart LR
    S["Transaction stream<br/>(replayed test data)"] -->|POST /predict| API["FastAPI on Render<br/>model, rules, SHAP"]
    API -->|scored row| DB[("Supabase Postgres")]
    DB -->|"trigger: MEDIUM or HIGH"| AL["Alert"]
    DB -->|Realtime| UI["React dashboard on Vercel"]
    AL -->|Realtime| UI
    UI -->|review and note| DB
    UI -->|"explanations, drift"| API
```

1. A transaction reaches the API, and the model scores it in a few milliseconds.
2. The rules layer adds reasons, and the response is returned.
3. The row is then saved to Supabase in the background. If storage fails, scoring continues and the failure is counted.
4. A database trigger creates an alert for MEDIUM and HIGH rows.
5. Supabase Realtime sends new rows and alerts to open dashboards.

## Machine learning

### Dataset

The [ULB credit card dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) has 284,807 European card transactions made over two days in 2013. Of these, 492 are fraud (0.17%). Features `V1` to `V28` are anonymised PCA components, and `Time` and `Amount` are raw.

| Split, in time order | Transactions | Frauds | Used for |
|---|---:|---:|---|
| Train | 199,364 | 384 | Fitting models and calibration |
| Validation | 42,722 | 56 | Choosing the model, its settings and the threshold |
| Test | 42,721 | 52 | Final evaluation |

### Training pipeline

1. **Prepare features.** The amount is log-scaled, and the hour of day is encoded as sine and cosine so that 23:59 sits next to 00:00.
2. **Compare models.** Four models and four ways of handling imbalance give 16 combinations and 48 fits, ranked by validation PR-AUC.
3. **Calibrate.** Isotonic calibration is fitted on walk-forward scores from the training period, so that a score of 0.8 is closer to an 80% chance of fraud.
4. **Choose the threshold.** The cut-off gives the lowest total of missed fraud dollars and review costs on validation data.
5. **Evaluate and explain.** The test set is scored with bootstrap confidence intervals, and SHAP values are checked against the data analysis.

![Validation precision-recall curves for the four models](docs/figures/pr_curves_validation.png)

### Risk levels

| Level | Rule |
|---|---|
| **HIGH** | Probability of 0.429 or more |
| **MEDIUM** | Probability of 0.05 or more, or a tiny amount during night hours |
| **LOW** | Everything else |

The [model write-up](docs/model_results.md) and [data findings](docs/eda_findings.md) give the full method.

## Design decisions

- **Split by time, not at random.** The model trains on the past and is tested on the future, as it would be in production.
- **Threshold chosen by cost.** The 0.429 cut-off minimises missed fraud dollars plus $5 per review on validation data.
- **Calibration that keeps the chosen model.** Averaging scikit-learn's cross-validated forests made calibration look harmful and left SHAP explaining a different model. Calibrating one forest on out-of-fold scores fixed both and cut the Brier score by about 11%.
- **Alerts created in the database.** A Postgres trigger adds the alert in the same transaction as the row, so a risky transaction can't be stored without one.
- **Access enforced by Row Level Security.** The browser holds only a publishable key and the analyst's token. The secret key stays on the API server.

## Tech stack

| Layer | Technologies |
|---|---|
| **Machine learning** | pandas, scikit-learn, XGBoost, imbalanced-learn, SHAP |
| **API** | Python 3.13, FastAPI, Pydantic |
| **Data and auth** | Supabase Postgres, Realtime, Auth, Row Level Security |
| **Dashboard** | React 19, TypeScript, Vite, Tailwind CSS, Recharts |
| **Quality** | pytest, Vitest, Testing Library, axe-core, ESLint, Codecov |
| **Delivery** | Docker, GitHub Actions, Render, Vercel |

## Getting started

### Score a transaction in Docker

The trained model is in the repository, so this needs no dataset, database or keys.

```bash
git clone https://github.com/vid6848/fraud-detection.git && cd fraud-detection
docker build -t fraud-api . && docker run -p 8000:8000 fraud-api
```

In a second terminal, from the same folder, score a real fraud from the validation period:

```bash
curl -X POST localhost:8000/predict \
  -H "Content-Type: application/json" -d @docs/examples/transaction.json
```

```json
{
  "probability": 0.9257142857142857,
  "risk_level": "HIGH",
  "reasons": [{"code": "MODEL_HIGH_RISK", "message": "Model fraud probability 0.926 is at or above the HIGH threshold 0.429"}],
  "transaction_id": null,
  "model_version": "1.0.0",
  "latency_ms": 5.893
}
```

`transaction_id` is filled in once Supabase is connected.

### Run the full system

You need Python 3.13, Node 24 and a free Supabase project.

1. Create a virtual environment and install the Python packages. On macOS, XGBoost also needs `brew install libomp`.

   ```bash
   python3.13 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env`, then [set up Supabase](docs/reference.md#set-up-your-own-project).
3. Start the API: `uvicorn api.main:app --no-access-log`
4. Copy `web/.env.example` to `web/.env` and fill it in. In a second terminal, start the dashboard: `cd web && npm install && npm run dev`
5. Sign in at http://localhost:5180 with an analyst account and click **Start demo stream**.

### Retrain the model

Download `creditcard.csv` from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) into `data/`, then run:

```bash
python -m ml.train                    # add --quick for a one-minute trial run
python -m simulator --limit 300       # replay test transactions against a running API
```

Training takes roughly 5 to 10 minutes on a laptop.

## Configuration

The API reads environment variables or `.env`. It scores without any of them, and the Supabase values turn on storage.

| Variable | Default | Purpose |
|---|---|---|
| `SUPABASE_URL` | none | Supabase project URL |
| `SUPABASE_ANON_KEY` | none | Publishable key, used with an analyst's token |
| `SUPABASE_SERVICE_ROLE_KEY` | none | Secret key for saving rows. Server only. |
| `CORS_ORIGINS` | `http://localhost:5180` | Dashboard addresses allowed to call the API |
| `MEDIUM_THRESHOLD` | `0.05` | Lowest probability for MEDIUM risk |
| `MAX_BATCH_SIZE` | `1000` | Largest batch accepted |
| `STORAGE_TIMEOUT_S` | `5` | Time allowed for a database call |
| `DEMO_MAX_ROWS`, `DEMO_RATE_PER_S` | `200`, `10` | Demo stream length and speed |
| `DEMO_COOLDOWN_S`, `DEMO_MAX_PER_HOUR` | `60`, `12` | Demo stream limits |
| `DRIFT_WINDOW`, `DRIFT_MIN_ROWS` | `1000`, `500` | Scores used in the drift check |
| `LOG_LEVEL` | `INFO` | Log detail |

The dashboard needs `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` and `VITE_API_URL`. These are visible in the browser, so never put a secret key in them.

## API

| Method and path | Access | Purpose |
|---|---|---|
| `GET /health` | Public | Model status and version |
| `POST /predict` | Public | Score one transaction |
| `POST /predict/batch` | Public | Score up to 1,000 transactions |
| `POST /explain` | Public | Score a transaction and return its top five SHAP features |
| `GET /metrics` | Public | Request counts, errors and latency percentiles |
| `GET /explain/{id}` | Analyst | Explain a stored transaction |
| `GET /drift` | Analyst | Compare live scores with training scores |
| `GET /demo/stream` | Public | Progress of the demo stream |
| `POST /demo/stream` | Analyst | Start the demo stream |

Errors share one JSON format with a request id that matches the server log. The [technical reference](docs/reference.md#api) has request and response examples, and the [live docs](https://fraud-detection-zb2m.onrender.com/docs) are interactive.

### Performance

Measured over HTTP on an Apple M2 laptop with 1,000 test transactions.

| Request | p50 | p95 | p99 |
|---|---:|---:|---:|
| `POST /predict` | 6.6 ms | 7.0 ms | 8.0 ms |

A batch of 1,000 transactions takes about 34 ms. Requests to the hosted API take longer because of network time and the free plan's limited CPU.

## Data model

| Table | Holds |
|---|---|
| `transactions` | Inputs, probability, risk level, reasons, model version and latency |
| `alerts` | One row per MEDIUM or HIGH transaction, with its review status |
| `feedback` | Analyst verdicts and notes |
| `model_runs` | Metrics for each model version |

The [technical reference](docs/reference.md#database) has the full diagram, and the schema is in [`supabase/migrations/`](supabase/migrations/).

## Security

- **Row Level Security covers all four tables.** Visitors who are not signed in can read nothing. Analysts can read data, change only an alert's status, and add feedback under their own name.
- **The secret key stays on the API server.** A test fails if one appears in the dashboard code.
- **Reviews are stamped by the database.** A trigger records who reviewed an alert and when.
- **Logs leave out transaction values.** Only an approved list of fields is written.
- **Sign-up is closed.** Analyst accounts are created by the project owner.
- **The API container runs as a non-root user.**

The scoring endpoints are public so that visitors can try them, and they have no rate limit. Add authentication and limits before using this with real data.

## Monitoring

- **Health and latency.** `/metrics` reports request counts, errors and p50, p95 and p99 latency. The dashboard polls it every five seconds.
- **Logs.** Each request writes one JSON line with a request id, so a call can be traced from client to server.
- **Score drift.** The Population Stability Index compares the latest 1,000 live scores with the training scores. Below 0.1 is OK, 0.1 to 0.25 is Watch, and 0.25 or more is Alert.

![Model page with test metrics and their confidence intervals](docs/screenshots/model.png)

## Testing and CI

```bash
pytest -m "not integration"
cd web && npm run lint && npm run typecheck && npm test
```

| Suite | Coverage |
|---|---|
| Python | 376 tests with 98% coverage of `api/`, `ml/` and `simulator/` |
| Supabase integration | 15 tests that need a real project: `pytest -m integration` |
| Dashboard | 306 tests, plus lint and type checks |
| Docker | Builds the API image, checks it runs as non-root, and scores a transaction |

GitHub Actions runs all of these except the Supabase integration tests on each pull request. Six Python tests are skipped there because they need the dataset.

## Deployment

| Part | Host |
|---|---|
| API | Render, as a Docker service defined in [`render.yaml`](render.yaml) |
| Dashboard | Vercel, as a static site |
| Database, sign-in and live updates | Supabase |

All three run on free plans. The [deployment guide](docs/deployment.md) has the steps, a smoke test and troubleshooting.

## Project structure

```
fraud-detection/
├── ml/            Data analysis, training, calibration and the saved model
├── api/           FastAPI scoring service
├── web/           React dashboard
├── simulator/     Replays test transactions against the API
├── supabase/      Migrations and access checks
├── scripts/       Demo data, benchmark and maintenance
├── tests/         Python tests
├── docs/          Reference, model results, data findings and deployment
├── Dockerfile     API image
└── render.yaml    Render configuration
```

## Limitations

- **Night traffic is untested.** The validation and test periods have no night hours, when the fraud rate in this data is highest.
- **The data is small and old.** It covers two days from 2013, and its features are anonymised, so explanations name components such as `V14` instead of business reasons.
- **The live feed is a replay.** It streams held-out test data, not real card traffic.
- **The test set was scored twice.** The second run followed the calibration fix. No setting was tuned on test results.
- **Analyst feedback is stored but not used.** There is no retraining loop yet.
- **The API runs as one process.** Metrics and demo limits are held in memory and reset on restart.

## Possible improvements

- Use analyst feedback to retrain the model
- Evaluate on a longer dataset that covers night hours
- Add customer and merchant history when a dataset provides it
- Add authentication and rate limits to the scoring endpoints

## Troubleshooting

| Problem | What to try |
|---|---|
| "API is waking up" on the dashboard | The free server was asleep. Wait up to two minutes. |
| XGBoost fails to load on macOS | Run `brew install libomp`. |
| `transaction_id` is `null` | Storage is off. Set the three `SUPABASE_*` variables. |
| The browser reports a CORS error | Add the dashboard's address to `CORS_ORIGINS`. |
| Drift shows "Not enough data" | It needs at least 500 live scores. Run the demo stream a few times. |

## Contributing

Bug reports and suggestions are welcome in [Issues](https://github.com/vid6848/fraud-detection/issues). For code changes, open an issue first, add a test for new behaviour, and run the commands under [Testing and CI](#testing-and-ci) before opening a pull request.

## License

[MIT](LICENSE). The dataset is not included. It comes from the [ULB Machine Learning Group](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) under its own licence.

## Author

Built by [Vidhi Patel](https://github.com/vid6848).
