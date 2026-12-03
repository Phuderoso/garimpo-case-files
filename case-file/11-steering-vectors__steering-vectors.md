# 11 — steering-vectors/steering-vectors: hooks left on the model when patching fails
- **Links:** [PR #65](https://github.com/steering-vectors/steering-vectors/pull/65)
- **Submitted:** 2026-12-03 · **Status (2026-12-03):** open; one automated review summary (coderabbitai).
- **Problem:** a steering vector with a layer the model lacks raised `IndexError` after hooks were already registered, leaving the model steered; `apply()` masked it with `UnboundLocalError`.
- **Fix:** remove registered hooks before re-raising; call `patch_activations()` before `try/finally`.
- **Tests (local, offline):** 2 new tests fail on `main` and pass with the fix; 22 passed → 24 passed. 27 tests that download model weights were not run locally.
