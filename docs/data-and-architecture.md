# Data and architecture

## Repository contents

This repository contains two related but distinct pieces:

- `index.html` is the static dashboard. It calls the separately hosted service at `https://fantasy-waiver-helper.yuan9489.chatgpt.site` for current SQL update status and saved weekly prediction history.
- `notebooks/MLB_Fantasy_Statcast_V2_Colab.ipynb` is an independent Colab workflow for weekly H2H 5×5 player rankings, traditional-versus-Statcast walk-forward comparisons, and a residual-based matchup simulator.

The notebook fetches schedule and standard statistics from the public MLB Stats API. It uses `pybaseball` to retrieve Baseball Savant Statcast data. Its cache and exported spreadsheets are written to the Colab runtime; they are not committed to this repository.

## Data and code not currently checked in

This repository does **not** currently contain:

- the raw Statcast or other source records used by the dashboard's 2026 HR evaluation;
- the feature-generation and training pipeline for the dashboard's blended HR model;
- the dashboard's full prediction-history dataset or database;
- the separately hosted dashboard service implementation, credentials, or deployment configuration.

The notebook contains its own feature, training, evaluation, and matchup-simulation code, but it does not include saved raw datasets or executed outputs. The dashboard's live history and 2026 benchmark therefore cannot be independently regenerated from this repository alone. Do not commit credentials, private connection strings, or licensed/raw data without confirming their redistribution terms.

## Keep the experiments distinct

The notebook performs a walk-forward A/B comparison between traditional and Statcast features on recent complete weeks, then selects a model by target. This is separate from the dashboard's reported 2026 held-out blend (MAE 0.5338 baseline versus 0.5316 blended model). Do not cite results from one workflow as results from the other.

The dashboard's weekly history also includes a 2025 postseason retrospective that uses after-the-fact lineups. It is not a pregame forecast. The dashboard notes that feature availability at the 2026 forecast cutoff has not yet been fully verified.

## Reproducible dashboard package to add when available

When the dashboard's training workflow is ready to publish, add versioned, documented components such as:

- `src/` — feature construction and training/evaluation code;
- `data/README.md` — source, licensing, schema, and retrieval instructions (store large or restricted data outside Git);
- `configs/` — fixed model and validation settings;
- `reports/` — dated evaluation outputs with their data cutoff and model version.

Keep the static page at the repository root while GitHub Pages is configured to publish from the root.
