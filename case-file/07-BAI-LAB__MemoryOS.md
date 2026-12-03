# 07 — BAI-LAB/MemoryOS: heap entries after reload (chromadb)
- **Links:** [PR #81](https://github.com/BAI-LAB/MemoryOS/pull/81) (fixes #34)
- **Submitted:** 2026-11-27 · **Status (2026-12-03):** open, no comments.
- **Problem:** the mid-term heap was saved as JSON, so after a restart entries came back as lists and `heapq.heappush` raised `TypeError: '<' not supported between instances of 'tuple' and 'list'`.
- **Fix:** restore heap entries as tuples on load.
