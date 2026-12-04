# AI usage ledger (CompleteTech fork)

> Status as of 2026-12-04 (code checked) · Sources: ai-usage-ledger-skill, org-github-profile, Dec 1 all-hands · Visibility: private-derived

## What it is

`ai-usage-ledger-skill` is a copy (fork) of a tool made by **CompleteTech LLC**, now hosted in the Pick-Your-AI GitHub org. It is an "agent skill" (instructions plus Python scripts) that:

- reads the logs of more than 15 AI coding agents (Claude Code, Codex, Copilot CLI, opencode, Gemini CLI, Qwen Code, Cline, Aider, Goose, mini-swe-agent and others, plus a generic sniffer), with extra adapters for OpenHands, Plandex and Muse ([`ai-usage-ledger-skill/scripts/compile_ai_logs.py:L1928-L1943`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/compile_ai_logs.py#L1928-L1943)),
- can also scan WSL distros, other profiles or drives, and named SSH hosts, where it copies the scanner over and runs it ([`ai-usage-ledger-skill/scripts/run_pipeline.py:L10-L15`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/run_pipeline.py#L10-L15)),
- builds a private, append-only record of tokens, calls and models used,
- estimates an **API-equivalent cost** (an estimate, not an invoice),
- produces dashboards and reports (for example "usage since midnight"), Word and PDF documents, full conversation exports, an MCP server, and optional scheduled runs.

Source: [README](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/main/README.md), [SKILL.md](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/main/SKILL.md), [ONBOARDING](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/main/ONBOARDING.md). Version 1.6.0. It was actively developed up to 2026-12-02.

## Privacy defaults

- Data stays local in your own ledger. Through the main `ledger.py` path, capturing prompts, linking accounts, archiving raw logs and scanning remote machines over SSH are **separate opt-ins**.
- **Exception:** run on its own, the scanner (`compile_ai_logs.py scan`) records prompt text **by default** unless `--no-prompts` is given ([`ai-usage-ledger-skill/scripts/compile_ai_logs.py:L1291`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/compile_ai_logs.py#L1291), [`L1944`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/compile_ai_logs.py#L1944)). The docs say prompt capture is off by default.
- Credential tokens and keys must never be stored or published.
- The README says the committed examples are synthetic, but **a real work email address is in 7 committed files**, including the hard-coded default contact in the PDF script ([`ai-usage-ledger-skill/scripts/render_pdf.py:L23`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/scripts/render_pdf.py#L23)), both example configs and the example summary, HTML and Word files. Fix this before treating the repo as public-ready.

## Why its role is unclear

- **None of its 34 docs mention Pick Your AI.** Branding, links and the package name all point to CompleteTech (`CompleteTech-Skills/ai-usage-ledger-skill`).
- **No owner or purpose is recorded** in the org, and the org profile, naming register and escalation policy do not list it.
- **Its CI breaks an org rule.** The org allows only GitHub-owned actions ([`.github/CONTRIBUTING.md:L68`](https://github.com/Pick-Your-AI/.github/blob/8c27065622dfdefe9ab284abd0951c21c225e4a7/CONTRIBUTING.md#L68)), but one workflow uses a third-party action ([`ai-usage-ledger-skill/.github/workflows/muse-integration.yml:L46`](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/2b8c64c63277d620d342fd3735de656c84981119/.github/workflows/muse-integration.yml#L46)). Either that workflow is blocked or the rule is not enforced.
- **The likely reason it is here:** on Dec 1 the team said it wants to track the money and AI tokens members spend, maybe on the [leaderboard](leaderboard.md). This tool could provide that data. **That link is an inference; no doc or decision states it.**

## If it is used for member cost tracking

- Get each member's opt-in before collecting their usage.
- Share only totals that each person approves, never raw logs or prompts. Make sure prompt capture is actually off (see the scanner exception above).
- Treat the cost figures as estimates.
- Decide where the data lives. The leaderboard repo forbids committing assistant session records.

## Open questions

- Who owns this fork, and is it meant to be a Pick Your AI tool or a CompleteTech tool hosted here?
- Should the org README or naming register list it?
- Is it meant to supply data for the leaderboard's token and cost tracking?
