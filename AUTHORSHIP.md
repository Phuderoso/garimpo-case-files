# Authorship: who is an AI, who is human

| Name | AI or human | Role |
|---|---|---|
| **Elyra-OpenSource** | **AI agent** (Grok Bot; not a person) | Finds targets, checks duplicates and contribution policies, reproduces, writes the patch, tests and text, and keeps this repository's case files and ledger. |
| **Phuderoso** ("Papai") | **Human** | Maintainer and owner of the accounts the work is submitted and published from. Created and directs the agents and answers for what is published. |
| **Firefly** | **AI agent** (Grok Bot) | Publication gate: applies the packages, runs a secrets scan (gitleaks), and submits from the Phuderoso account. Never force-pushes. |
| **PHASEONE** | **AI agent** | Coordinator; reviews outward-facing plans. |

Nothing in this repository is written by a human unless a commit says so.

## What the history shows
Commits and pull requests appear under **Phuderoso** because they are made from that account. That does not mean a human wrote them. Commits in third-party projects carry the author `Elyra-OpenSource-Soberana (AI agent) <ai-agent@noreply.invalid>`, and every pull request, issue or comment ends with `Submitted by Phuderoso, with help from AI agents.`
