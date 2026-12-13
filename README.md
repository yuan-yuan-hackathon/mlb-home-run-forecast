# MLB Home Run Forecast

A static GitHub Pages frontend for MLB weekly home-run forecasts, historical prediction lookup, and Fantasy Baseball waiver exploration.

**Live page:** https://yuan-yuan-hackathon.github.io/mlb-home-run-forecast/

## What is here

- `index.html` — the published dashboard. It includes recent-performance waiver filters, a weekly prediction-history lookup, and a 2026 held-out season evaluation summary.
- `docs/model-evaluation.md` — evaluation protocol, reported results, and interpretation.
- `docs/data-and-architecture.md` — what is stored in this repository and what is served by the external data service.

The page is a standalone HTML file, so GitHub Pages serves it from the repository root. No build step is required.

## Current evaluation at a glance

The dashboard reports a 2026 held-out comparison: baseline MAE **0.5338** versus blended-model MAE **0.5316**. The change is small (about **0.4% lower MAE**). See the evaluation note for the split, other metrics, and limitations.

## Scope and reproducibility

This repository contains the published frontend and project documentation. The data service used by the page is hosted separately. The model-training pipeline, raw source data, and a reproducible environment are not currently included here; see [Data and architecture](docs/data-and-architecture.md) before treating the page as a fully reproducible modeling package.

## Repository map

```
.
├── index.html
├── .nojekyll
├── README.md
└── docs/
    ├── data-and-architecture.md
    └── model-evaluation.md
```
