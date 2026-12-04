# AI usage ledger (CompleteTech fork)

> Status as of 2026-12-03 · Sources: ai-usage-ledger-skill, Dec 2 all-hands · Visibility: private-derived

## What it is

`ai-usage-ledger-skill` is a copy (fork) of a tool made by **CompleteTech LLC**, now hosted in the Pick-Your-AI GitHub org. It is an "agent skill" (instructions plus Python scripts) that:

- reads the logs of AI coding agents on your own machine (it has guides for OpenHands, Goose, Plandex, mini-swe-agent, Muse Mesh and others),
- builds a private, append-only record of tokens, calls and models used,
- estimates an **API-equivalent cost** (an estimate, not an invoice),
- produces dashboards and reports, for example "usage since midnight".

Source: [README](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/main/README.md), [SKILL.md](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/main/SKILL.md), [ONBOARDING](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/main/ONBOARDING.md). Version 1.6.0. It was actively developed up to 2026-12-02.

## Privacy defaults

- Data stays local in your own ledger. Capturing prompts, linking accounts, archiving raw logs and scanning remote machines over SSH are **separate opt-ins**.
- Credential tokens and keys must never be stored or published.
- The committed examples are synthetic. One example file names a real CompleteTech work email ([example summary](https://github.com/Pick-Your-AI/ai-usage-ledger-skill/blob/main/assets/examples/example-executive-summary.md)). Check that before treating the repo as public-ready.

## Why its role is unclear

- **None of its 34 docs mention Pick Your AI.** Branding, links and the package name all point to CompleteTech (`CompleteTech-Skills/ai-usage-ledger-skill`).
- **No owner or purpose is recorded** in the org, and the org profile and naming register do not list it.
- **The likely reason it is here:** on Dec 2 the team said it wants to track the money and AI tokens members spend, maybe on the [leaderboard](leaderboard.md). This tool could provide that data. **That link is an inference; no doc or decision states it.**

## If it is used for member cost tracking

- Get each member's opt-in before collecting their usage.
- Share only totals that each person approves, never raw logs or prompts.
- Treat the cost figures as estimates.
- Decide where the data lives. The leaderboard repo forbids committing assistant session records.

## Open questions

- Who owns this fork, and is it meant to be a Pick Your AI tool or a CompleteTech tool hosted here?
- Should the org README or naming register list it?
- Is it meant to supply data for the leaderboard's token and cost tracking?
