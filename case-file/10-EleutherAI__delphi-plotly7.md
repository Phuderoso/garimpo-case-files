# 10 — EleutherAI/delphi: plotting with plotly 7 and the pinned kaleido 0.2.1
- **Links:** [PR #203](https://github.com/EleutherAI/delphi/pull/203) (follow-up to #199/#200)
- **Submitted:** 2026-12-03 · **Status (2026-12-03):** open, no comments.
- **Problem:** with the `[visualize]` extra the resolver picked plotly 7.2.0 with kaleido 0.2.1; plotly 7 removed `plotly.io.kaleido.scope`, so `import_plotly()` raised `AttributeError` and every plot failed.
- **Tests (local):** new test fails on `main`; `tests/test_log` 9 passed with plotly 7.2.0, 6.9.0 and 5.24.1.
