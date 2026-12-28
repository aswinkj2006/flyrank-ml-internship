# FlyRank ML Internship — Work Summary

This document tracks what was built, observed, and learned in each assignment so you can review everything quickly.

---

## Week 1 — Starter Notebooks (Submitted)

### 1. [notebooks/01_first_look_and_discovery.ipynb](file:///home/aswin/Documents/Projects/flyrank-ml-internship/notebooks/01_first_look_and_discovery.ipynb)
- **What was run:** Executed the reference pipeline (`scripts/run_all.py`) on `data/raw/content_refresh_anonymized.csv` (30,000 rows × 44 columns, 32 clients) using `client_holdout` validation.
- **Key numbers observed:**
  - `Precision@50`: Hand-written rule **`0.240`** (~12/50 right) vs. Random Forest **`0.740`** (~37/50 right) — ~3.1x lift.
  - Discovery A: `search_volume` vs. `impressions_90d` correlation = **`0.001`** (remained `0.001` even when filtered to `impressions_90d > 0`).
  - Discovery B: Mean `ctr` (×100 %) for `impressions_90d >= 100` drops from **`0.3548`** (`page_1`) / **`0.3341`** (`top_3`) to **`0.0554`** (`deep`).
  - Discovery C: Median `word_count` is nearly identical for `down` (**`2,909`**) vs. `up` (**`2,848`**) pages.

### 2. [notebooks/02_your_first_readable_model.ipynb](file:///home/aswin/Documents/Projects/flyrank-ml-internship/notebooks/02_your_first_readable_model.ipynb)
- **What was run:** Built a 1-line hand rule (`days_since_last_update >= 180` and `impressions_90d >= 500`, ranked by `impressions_90d`), compared it against a readable `DecisionTreeClassifier`, and demonstrated `trend_pct` leakage.
- **Key numbers observed:**
  - Hand rule: `Precision@20 = 0.900`, `Precision@50 = 0.680`.
  - Depth-2 tree: `Precision@20 = 0.550`, `Precision@50 = 0.600` (4 leaves → heavy score ties).
  - Depth experiment: Depth 3 jumped to `Precision@20 = 0.700 | Precision@50 = 0.720`; Depth 4 scored `0.600 | 0.680` (in-sample).
  - Leakage demo: Adding `trend_pct` produced a fake `Precision@50 = 1.000` because `is_declining_label` is derived from `trend_direction == "down"`, which is computed from `trend_pct`.

---

## Week 1 — ML-02: Research Question and Provisional Lane

- **File:** [work/notebooks/w01_research_question.ipynb](file:///home/aswin/Documents/Projects/flyrank-ml-internship/work/notebooks/w01_research_question.ipynb)
- **Provisional Lane:** **Lane 2 — Refresh / Content Opportunity Scoring** (*"Which pages should be reviewed first for refresh, expansion, protection, pruning, or monitoring?"*).
- **Unit of Analysis:** One row = one pseudonymized content item (`content_id`) belonging to one client (`client_id`) over a trailing-90-day window (`30,000` unique `content_id` rows across `32` clients).
- **Decision & Action:** Help FlyRank editors/strategists triage thousands of pages and decide which pages to inspect first for refresh, expansion, protection, pruning, or monitoring.
- **Cost of Wrong Calls:**
  - *False positive:* wastes limited editor hours on healthy or low-impact pages.
  - *False negative:* lets visible, decaying pages lose organic traffic unnoticed.
- **Supporting Observed Numbers (executed top-to-bottom):**
  1. **Overall declining rate:** `16,262 / 30,000` (**`54.2%`**) — manual review without ranking is infeasible.
  2. **Keyword volume vs. traffic:** `corr(search_volume, impressions_90d) = 0.001` — keyword volume alone does not predict which pages get exposure.
  3. **Simple rule coverage gap:** The `impressions_90d >= 500` & `days_since_last_update >= 180` slice has **`17` pages** with a **`0.941`** declining rate, but catches only **`0.1%`** of all `16,262` declining pages — showing why a simple static threshold leaves almost all decaying pages unranked.
  4. **Data safety check:** `1,205` rows have `avg_position == 0` ("no data" sentinel, not rank 0), and `is_declining_label`, `trend_direction`, `trend_pct`, `content_id`, and `client_id` are reserved (never model features).
- **Claim Discipline:** Framed strictly as *observed / measured / directional / decision-support* — never causal proof or *"predicting Google's algorithm"*.
