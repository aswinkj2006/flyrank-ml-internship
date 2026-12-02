<p align="center">
  <img src="assets/readme/hero.svg" alt="FlyRank ML Internship — Applied Search Intelligence" width="100%" />
</p>

<p align="center">
  <strong>Applied search intelligence &amp; content-refresh ranking pipeline using client-holdout validation, scikit-learn, and DuckDB.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/scikit--learn-ML%20Pipeline-F7931E?logo=scikit-learn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/flyrank-ml-internship" alt="Last Commit" />
</p>

---

## Overview

This repository is my **FlyRank ML Internship** workspace for **Google Search Ranking & Discoverability**. It builds and evaluates a content-refresh prioritization pipeline over an anonymized 30,000-page dataset (`data/raw/content_refresh_anonymized.csv`)—comparing transparent hand-written rules against Logistic Regression, Decision Tree, and Random Forest models under a strict `client_holdout` split, with an extension path to the full ~79M-row release via DuckDB.

## Model Benchmark (`outputs/model_report.md`)

| Model | ROC AUC | Avg Precision | Precision@50 | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| `baseline_rules` | 0.627 | 0.468 | 0.240 | — | — |
| `logistic_regression` | 0.700 | 0.522 | 0.400 | 0.567 | 0.566 |
| `decision_tree` | 0.742 | 0.575 | 0.540 | 0.716 | 0.634 |
| **`random_forest`** | **0.750** | **0.618** | **0.740** | **0.744** | **0.640** |

## Notebooks & Pipeline

- **Starter & Exploration Notebooks (`notebooks/`):**
  - [`01_first_look_and_discovery.ipynb`](notebooks/01_first_look_and_discovery.ipynb) — Data discovery and signal audit
  - [`02_your_first_readable_model.ipynb`](notebooks/02_your_first_readable_model.ipynb) — Readable tree models & depth experiments
  - [`03_working_with_the_full_release.ipynb`](notebooks/03_working_with_the_full_release.ipynb) — Querying the full ~79M-row release via DuckDB
- **Assignment Notebooks (`work/notebooks/`):** Weekly skeletons from `w01_research_question.ipynb` through `w07_action_playbook.ipynb` and `capstone.ipynb`.
- **Reference Pipeline (`scripts/`):** `01_prepare_features.py` → `02_baseline_score.py` → `03_train_model.py` → `04_evaluate_and_export.py` → `05_build_pdf_report.py`.

## Tech Stack

| Layer | Technology |
|---|---|
| Data & ML | `pandas`, `numpy`, `scikit-learn` |
| Big Data / Hub | `duckdb`, `huggingface_hub` |
| Reporting & Charts | `matplotlib`, `reportlab`, SVG exports (`outputs/charts/`) |
| Environment | Jupyter / Google Colab, Python 3.10+ |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/flyrank-ml-internship.git
cd flyrank-ml-internship
pip install -r requirements.txt
python3 scripts/run_all.py
```

Running `scripts/run_all.py` executes the full 5-stage pipeline on the bundled 30k-row anonymized dataset and writes charts, the ranked refresh queue, and `model_report.md` to `outputs/`.

## Project Structure

```text
├── assets/readme/       # README hero SVG
├── data/raw/            # Anonymized 30k-page starter dataset
├── docs/                # Data dictionary, ML foundation & lane guides
├── notebooks/           # Executed discovery & readable-model notebooks
├── outputs/             # Model report, sample refresh queue, SVG charts
├── scripts/             # 5-stage reference ML pipeline (run_all.py)
└── work/                # Weekly assignment notebooks & capstone workspace
```

## License

Code is licensed under the [MIT License](LICENSE). Dataset usage is governed separately by [`DATA_USE.md`](DATA_USE.md).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
