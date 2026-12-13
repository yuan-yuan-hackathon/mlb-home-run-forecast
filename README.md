# MLB Home Run Forecast

A GitHub Pages frontend for MLB weekly home-run forecasts, historical prediction lookup, and Fantasy Baseball waiver exploration.

**Live page:** https://yuan-yuan-hackathon.github.io/mlb-home-run-forecast/

## What is here

- `index.html` — the published dashboard, with recent-performance waiver filters, a weekly prediction-history lookup, and the dashboard's 2026 held-out HR evaluation.
- `notebooks/MLB_Fantasy_Statcast_V2_Colab.ipynb` — a separate Colab notebook for weekly 5×5 H2H rankings, traditional-versus-Statcast walk-forward comparisons, and residual-based matchup simulation.
- `docs/model-evaluation.md` — evaluation protocol, reported dashboard results, and interpretation.
- `docs/data-and-architecture.md` — repository contents, data services, and reproducibility notes.

The site is a standalone HTML file served from the repository root. The notebook is a distinct V2 experiment; its results are not the source of the dashboard's 2026 held-out HR metrics.

## Current dashboard evaluation

The dashboard reports a 2026 held-out comparison: baseline MAE **0.5338** versus blended-model MAE **0.5316**, a modest change of about **0.4% lower MAE**. Read the evaluation note for the split, additional metrics, and limitations.

## Scope and reproducibility

The repository now includes the published frontend, one executable modeling notebook, and project documentation. The dashboard's live history service is hosted separately. Raw training data and the dashboard model's training pipeline are not currently included; see [Data and architecture](docs/data-and-architecture.md) before treating the dashboard benchmark as fully reproducible.

## Repository map

```
.
├── index.html
├── README.md
├── docs/
│   ├── data-and-architecture.md
│   └── model-evaluation.md
└── notebooks/
    └── MLB_Fantasy_Statcast_V2_Colab.ipynb
```
