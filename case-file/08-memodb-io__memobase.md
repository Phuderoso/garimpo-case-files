# 08 — memodb-io/memobase: unencoded query parameters in the Python SDK
- **Links:** [issue #172](https://github.com/memodb-io/memobase/issues/172) (related to #125)
- **Submitted:** 2026-11-27 (issue only, offering the patch) · **Status (2026-12-03):** open, no comments.
- **Problem:** `context()` put `chats_str` into the URL without encoding, so `#`, `&` or `+` in a question broke the request.
- **Tests (local):** new sync + async tests with `httpx.MockTransport`: 2 failed on `main`, 2 passed with the proposed fix. Server-dependent tests were not run (they need Postgres + Redis + an LLM).
