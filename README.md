# E-Commerce CX Driver Analysis (95,639 Real Olist Reviews)

> **Looking for the B2B n8n Pre-Send Hold & AI Triage Gate?** It has been moved to its own dedicated repository: **[`b2b-presend-suppression-gate`](https://github.com/errer441122/b2b-presend-suppression-gate)** ([live tester](https://errer441122.github.io/b2b-presend-suppression-gate/)). This repository (`ecommerce-cx-analytics`) now stays cleanly focused on the real-data Olist customer experience statistical analysis referenced in my CV.

**[Full statistical readout](reports/cx_driver_analysis.md)** · **[Stakeholder summary brief](reports/customer_satisfaction_brief.md)** · **[Pandas & statsmodels cross-check notebook](notebooks/cross_check.ipynb)**

---

## Headline Results (95,639 Real Reviews · Olist Brazilian E-Commerce)

Dataset: *Brazilian E-Commerce Public Dataset by Olist* (Kaggle, CC BY-NC-SA 4.0, 2016–2018; SHA256 provenance in [`data/REAL_DATA_PROVENANCE.md`](data/REAL_DATA_PROVENANCE.md)).

- **Dominant operational driver — Late delivery:** On-time deliveries (`89,277` reviews) reach **82.7%** satisfaction (score 4–5) vs **26.7%** for late deliveries (`6,362` reviews) — a **56.0 percentage-point drop** (`Cohen's h = 1.21`, large effect, `p < 0.0001`).
- **Multivariate control (logistic regression):** Holding top-volume states, product categories, delivery duration, and freight ratio constant, late delivery reduces the odds of a satisfied review by **×0.18** (independently cross-checked against `statsmodels.formula.api.logit` in `notebooks/cross_check.ipynb` on every push in CI).
- **Complete `>= 400` driver coverage:** Every state and product category with `n >= 400` reviews is evaluated and ranked by `|Cohen's h|` (including high-risk cuts outside top-N volume such as state `MA` and category `office_furniture`).
- **Negation-aware Portuguese comment lexicon:** Explicit negation filtering ensures comments such as *"não gostei"* or *"não recomendo"* are excluded from positive recommendation/satisfaction counts.
- **Methodological boundaries:** Observational data (not a randomized experiment); NPS is a disclosed proxy mapped from 1–5 review scores (5 = promoter, 4 = passive, ≤ 3 = detractor); undelivered/missing-date orders are excluded at cleaning time (see `data/REAL_DATA_PROVENANCE.md`).

---

## Run Locally & Verify

Pure Python standard library (`src/`), independently verified against `pandas` and `statsmodels` in CI:

```bash
python src/validate_cx_data.py
python src/build_cx_summary.py
python src/cx_driver_analysis.py
python -m unittest discover -s tests -v
```

## Repository Structure

| Path | Content |
| --- | --- |
| `data/olist_reviews.csv`, `olist_review_comments.csv` | SHA256-pinned Olist review & comment datasets |
| `src/validate_cx_data.py` | Schema and data-integrity checks |
| `src/build_cx_summary.py` | Stakeholder KPI summary & monthly trends (`reports/customer_satisfaction_brief.md`) |
| `src/cx_driver_analysis.py` | Wilson CI, NPS proxy, full `>= 400` driver ranking, negation-aware lexicon & ridge logistic regression |
| `notebooks/cross_check.ipynb` | Independent verification against `pandas` and `statsmodels` (executed in CI) |
| `tests/test_cx_metrics.py` | Behavioral & regression unit tests |

## License

Code: MIT. Dataset: Olist Brazilian E-Commerce (Kaggle, CC BY-NC-SA 4.0, non-commercial portfolio attribution).
