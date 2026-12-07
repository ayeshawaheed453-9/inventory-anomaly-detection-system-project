# Inventory Anomaly Detection System

A Flask and machine-learning application for analysing inventory CSV files, identifying unusual records, and presenting results in a dashboard.

## Project structure

```text
.
├── app.py
├── src/                 # Feature engineering, anomaly detection, training
├── templates/           # Flask/Jinja HTML pages
├── static/
│   ├── css/             # Stylesheets
│   └── js/              # Browser scripts
├── data/                # Source datasets (do not commit private data)
├── models/              # Trained model artifacts
├── uploads/             # Local uploads (ignored by Git)
├── outputs/             # Local generated results (ignored by Git)
├── notebooks/           # Exploratory notebooks
├── visualizations/      # Charts and figures
├── reports/             # Evaluation reports
├── docs/                # Project documentation
├── config/              # Non-secret configuration
└── tests/               # Automated tests
```

## Run locally

1. Create and activate a Python virtual environment.
2. Install dependencies: `pip install -r requirements.txt`.
3. Generate the trained inventory model: `python src/train_model.py`.
4. Start the Flask server: `python app.py`.
5. Open the local URL printed by Flask.

Run all commands from the repository root. The Flask entry point remains at the root so the existing `gunicorn app:app` deployment command continues to work.

## Main pages

- `/` — overview
- `/upload` — upload and analyze a CSV
- `/dashboard` — charts based on the latest analyzed dataset
- `/anomalies` — flagged records
- `/results` — complete analysis results
- `/details/<row_id>` — record details
- `/download` — download the latest result CSV

## Dataset behaviour

Inventory-format CSV files are evaluated with the saved model. Other CSV files can use the generic numeric analysis path when they contain at least two rows and at least one varying numeric column. Generic scores are relative to the uploaded file.

## Deployment notes

- Keep `app.py`, `requirements.txt`, `Procfile`, and `render.yaml` in the repository root.
- The model artifacts must exist in `models/` for trained inventory inference.
- Vercel functions have temporary local storage; files written to `/tmp` are not durable across instances. Use a persistent storage service if results must survive requests or deployments.
- Never commit secrets, private datasets, local uploads, or generated runtime outputs.
