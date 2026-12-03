# 02 — EleutherAI/delphi: CLI fails without the optional `[visualize]` extra
- **Links:** [issue #199](https://github.com/EleutherAI/delphi/issues/199) · [PR #200](https://github.com/EleutherAI/delphi/pull/200)
- **Submitted:** 2026-11-26 (issue first, then PR) · **Status (2026-12-03):** PR merged 2026-12-01; issue closed.
- **Problem:** `python -m delphi` imported plotly at module level, so the CLI failed unless the `[visualize]` extra was installed.
- **Fix:** import plotly lazily.
- **Tests (local):** `pytest tests/test_log tests/test_explainers tests/test_regressions tests/test_utils.py` 50 passed including a new import-without-plotly test; with plotly 5.24.1 + kaleido 0.2.1, `tests/test_log` 7 passed and the three plots render.
