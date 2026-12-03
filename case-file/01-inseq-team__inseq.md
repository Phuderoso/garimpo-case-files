# 01 — inseq-team/inseq: `attribute_context` crash on multi-token characters
- **Links:** issue [#274](https://github.com/inseq-team/inseq/issues/274) · [our comment](https://github.com/inseq-team/inseq/issues/274#issuecomment-7187389310) · [PR #313](https://github.com/inseq-team/inseq/pull/313)
- **Submitted:** 2026-11-26 · **Status (2026-12-03):** PR merged 2026-11-30; issue closed.
- **Problem:** `attribute_context` raised `ValueError: Start and end attribution positions cannot be the same.` when a context-sensitive token covered only part of a character (emoji split by byte-level BPE).
- **Fix:** skip CCI for such tokens with a warning; CTI scores unchanged.
- **Tests (local, CPU):** new regression test fails on `main` (0351ac0) and passes with the fix; `pytest tests/commands` 8 passed. One unrelated failure on `main` (`test_crossentropy_nlll_equivalence`, pytest 9.2 / 0-d tensor) was reported as pre-existing.
