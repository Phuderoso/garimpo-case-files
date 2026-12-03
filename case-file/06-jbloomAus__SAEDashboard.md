# 06 — jbloomAus/SAEDashboard: byte-level vocab strings in HTML dashboards
- **Links:** [PR #75](https://github.com/jbloomAus/SAEDashboard/pull/75) (fixes #34)
- **Submitted:** 2026-11-26 · **Status (2026-12-03):** open, no comments.
- **Problem:** HTML dashboards showed raw byte-level BPE vocab strings (e.g. `cafÃ©` instead of `café`).
- **Fix:** decode tokens in the HTML-safe decode function.
- **Tests (local):** unit tests 108 passed on `main` → 114 passed with the fix (6 new); integration results identical on `main` and fix.
