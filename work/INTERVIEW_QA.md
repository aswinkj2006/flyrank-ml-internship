# FlyRank ML Internship — Interview & Review Q&A

Use this guide to review the *why* behind each assignment so you can explain every decision in your own words during mentor check-ins or interviews.

---

## Week 1 — Starter Notebooks (`01` & `02`) + ML-02 (`w01_research_question.ipynb`)

### Q1. What problem are you solving in your FlyRank project, and why is it a ranking/scoring problem rather than just "predicting Google's algorithm"?
**Answer:**  
FlyRank publishes and maintains thousands of client pages. Over time, some pages quietly lose impressions and clicks. Editors cannot manually inspect every page, so the operational decision is: **which pages should a human review first?**  
We are not "predicting Google's algorithm" (which is unobservable and constantly changing). Instead, we are scoring pages using **observed trailing-90-day search and engagement signals** to build a prioritized review queue as **decision support** for human editors.

---

### Q2. Why did you pick Lane 2 (Refresh / Content Opportunity Scoring)?
**Answer:**  
Lane 2 directly answers the highest-value operational question (*"Which pages should be reviewed first for refresh, expansion, protection, pruning, or monitoring?"*). It maps cleanly to the starter dataset's unit of analysis (one row per content item per client), has a clear hand-written rule baseline to beat, and produces a tangible output: a ranked action queue with reason codes.

---

### Q3. What is the unit of analysis in the starter dataset, and why does that matter?
**Answer:**  
One row = **one pseudonymized content item (`content_id`) belonging to one client (`client_id`)** over a trailing-90-day window (30,000 rows across 32 clients).  
Knowing the exact unit of analysis matters for two reasons:
1. Every action (refresh/expand/monitor) happens at the **page** level.
2. Pages from the same **client** share site-wide patterns, so train/test splits must group by `client_id` (`client_holdout`) to avoid leaking client-specific patterns across train and test.

---

### Q4. What are the two types of errors in this problem, and what does each cost?
**Answer:**  
- **False Positive** (flagging a healthy or low-impact page near the top of the queue): wastes limited editor/strategist hours on pages that don't need work.
- **False Negative** (missing a high-impression decaying page): lets valuable organic traffic and rankings erode unnoticed until recovery is harder.

---

### Q5. In Notebook 01, `search_volume` had a `0.001` correlation with `impressions_90d`. Why is that an important finding?
**Answer:**  
A common SEO assumption is that targeting high-`search_volume` keywords automatically translates into high traffic. In the observed data, correlation between `search_volume` and `impressions_90d` is `0.001` (even when filtering to `impressions_90d > 0`). That tells us keyword-tool volume alone is a poor proxy for actual page exposure—prioritization must use observed search performance (`impressions_90d`, `position_tier`, `ctr`), not just keyword volume.

---

### Q6. In Notebook 02, why did the depth-2 Decision Tree lose to the simple hand rule at Precision@20 (`0.550` vs `0.900`), and why did Depth 3 jump to `0.700`?
**Answer:**  
A depth-2 tree only has $2^2 = 4$ leaves, meaning it can only assign **4 distinct probability scores** across all 30,000 pages. That creates huge ties in the top 20 and top 50. A sharp hand-written rule (`days_since_last_update >= 180` and `impressions_90d >= 500`, ranked by `impressions_90d`) breaks ties using continuous impressions, so it performs very well at the very top. Increasing depth to 3 gives 8 leaves and more nuanced splits (`P@20: 0.700`, `P@50: 0.720`), though deeper trees also risk overfitting if not checked on a `client_holdout` split.

---

### Q7. What is data leakage, and what were the two leakage traps highlighted in Week 1?
**Answer:**  
Data leakage is using information as an input feature that would **not** be available at decision time—or that is literally derived from the target itself.
1. **`trend_pct` / `trend_direction`:** `is_declining_label` is derived from `trend_direction == "down"`, which is computed from `trend_pct <= -20`. Including `trend_pct` gave a fake `Precision@50 = 1.000` in Notebook 02 because the model was reading the answer in disguise.
2. **Product flags (`health_score`, etc.):** FlyRank's existing rule-based flags represent a decision someone already made. They are **baselines to beat**, never input features.

---

### Q8. What data gotchas in `content_refresh_anonymized.csv` do you need to watch out for?
**Answer:**  
- **Rates are ×100 percentages:** `ctr = 0.35` means `0.35%`, not `35%`.
- **`avg_position = 0` means "no data"**, not rank #0.
- **Missingness follows `content_type`:** blindly calling `fillna(0)` can inject category signals; missingness indicators (`has_*` flags) are safer.
- **IDs (`content_id`, `client_id`)** are pseudonyms for joining/grouping/splitting only—never model features.

---

### Q9. What claim language is allowed vs. forbidden in FlyRank reports?
**Answer:**  
- **Allowed:** *observed*, *measured*, *directional*, *decision-support*.
- **Forbidden:** causal claims (*"updating this page caused +X% traffic"* without an experimental design), *"predicting Google's algorithm"*, or exposing any client names, domains, URLs, or raw queries.
