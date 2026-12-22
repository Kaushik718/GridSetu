# Third-party software and licences (T&C clause 9.3)

GridSetu uses these open-source libraries. Each is used under its own licence; none is modified.

| Library | Use | Licence |
|---|---|---|
| pandas | data frames | BSD-3-Clause |
| NumPy | numerics | BSD-3-Clause |
| PyArrow | Parquet reading | Apache-2.0 |
| DuckDB | SQL over Parquet | MIT |
| SciPy | statistics | BSD-3-Clause |
| scikit-learn | metrics, models | BSD-3-Clause |
| LightGBM | gradient boosting | MIT |
| PyYAML | config | MIT |
| pytest | tests | MIT |
| Streamlit | web app | Apache-2.0 |
| Altair | app charts | BSD-3-Clause |

Public data used: Government of Odisha holiday lists for 2025 and 2026 (P1 calendar features,
`src/gridsetu/p1_forecast/calendar.py`). No other outside data (no weather data was added).

Per-prediction explanations use LightGBM's built-in contribution values (no extra library).
