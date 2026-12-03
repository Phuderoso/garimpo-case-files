# 09 — agno-agi/agno: `AsyncPostgresDb` "another operation is in progress"
- **Links:** issue [#5504](https://github.com/agno-agi/agno/issues/5504) · [our comment](https://github.com/agno-agi/agno/issues/5504#issuecomment-7215720957)
- **Submitted:** 2026-11-27 (comment only) · **Status (2026-12-03):** issue open.
- **Content:** ran the issue's minimal app against local Postgres 17 with an OpenAI-compatible stub; sessions were not stored on 2.3.2 and 2.3.8 and were stored from 2.3.9 on. Bisect over PyPI releases points to 2.3.9.
