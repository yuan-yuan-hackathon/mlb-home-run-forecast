# Data and architecture

## Repository contents

The repository is a static GitHub Pages frontend:

- `index.html` contains the dashboard markup, styles, and browser-side behavior.
- The frontend calls the separately hosted service at `https://fantasy-waiver-helper.yuan9489.chatgpt.site` for current SQL update status and saved weekly prediction history.

## Data and code not currently checked in

This repository does **not** currently contain:

- the raw Statcast or other source records used for training;
- the feature-generation and model-training pipeline;
- the full prediction-history dataset or database;
- the service implementation, credentials, or deployment configuration.

Consequently, the dashboard's live history and season metrics cannot be independently regenerated from this repository alone. Do not commit credentials, private connection strings, or licensed/raw data without confirming their redistribution terms.

## Historical views

The weekly-history interface can display saved forecasts and retrospective validation. The page labels the 2025 postseason example as a retrospective extrapolation that uses after-the-fact starting lineups; it should not be presented as a pregame forecast. The 2026 season summary is an offline held-out evaluation, and the dashboard notes that feature availability at the forecast cutoff has not yet been fully verified.

## Reproducible project structure to add when available

When the modeling pipeline is ready to publish, add versioned, documented components such as:

- `src/` — feature construction and training/evaluation code;
- `data/README.md` — source, licensing, schema, and retrieval instructions (store large or restricted data outside Git);
- `configs/` — fixed model and validation settings;
- `reports/` — dated evaluation outputs with their data cutoff and model version.

Keep the static page at the repository root while GitHub Pages is configured to publish from the root.
