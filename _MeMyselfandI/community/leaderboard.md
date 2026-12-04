# Contributor leaderboard

> Status as of 2026-12-03 · Sources: pick-your-ai-leaderboard, Dec 2 all-hands · Visibility: private-derived

## What it is

A planned public site that shows who did what across the Pick-Your-AI repos, with links to the evidence. The proposed name is **PickYour.AI Credits**, with the tagline "Contributions, with evidence." ([README](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/README.md)).

**What exists today:** a very detailed plan (20 epics, 112 work packages, 98 metric definitions), plus local code that runs only on synthetic test data. **The public site does not exist yet.** Hosting and the proposed subdomain still need approval.

## What it measures

The [metric catalog](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/METRICS.md) defines 98 metrics. They cover pull requests, code changed, reviews, issues, triage, planning, research, documentation, design, accessibility, testing, maintenance and community work.

Ground rules ([README](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/README.md), [governance](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/GOVERNANCE.md)):

- **No single "contributor score."** Each board shows its unit, time period, coverage and counting rules.
- Raw activity, accepted outcomes and reviewed recognition are labelled separately.
- Recognition "is not a measure of a person's worth or a performance-management system."
- Raw comment or reaction volume is not rewarded as quality.

## Privacy rules (adopted policy, not yet running)

From the [evidence and contributor-rights policy](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/evidence-contributor-rights.md) (2026-10-18) and [governance](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/GOVERNANCE.md):

- **Only approved public sources.** A repo must be explicitly added before anything from it counts.
- **Never published:** commit emails, private issues or PRs, security findings, guessed identities, and guesses about effort, hours or whether work was done by AI.
- **Contributors appear by default, with opt-out.** Public facts from approved sources are shown, and verified opt-out hides a person everywhere, including history. Optional profile details and off-GitHub evidence are **opt-in**.
- Corrections and appeals must exist, with a reviewer who was not involved.

Note: "on by default, opt out" differs from the opt-in-only rule for the CompleteTech "who we are" page. This difference has not been discussed.

## Open decisions

1. **Money and AI-token tracking (wanted on Dec 2; no design).** None of the 98 metrics covers tokens or money spent. Things to settle first:
   - **Consent:** spending data is personal, so it should be opt-in, not opt-out. The current policy has no category for it.
   - **Fairness:** ranking by spend rewards whoever spends most, which clashes with the "no single score" rule. A neutral display (team totals, or "cost of this feature") is safer than a ranking.
   - **Repo rules:** the leaderboard's [AGENTS.md](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/AGENTS.md) forbids committing "assistant session receipts". Token data needs its own storage and privacy decision.
   - **Data source:** the [AI usage ledger](ai-usage-ledger.md) could collect it, but nobody has proposed that.
2. **Retention periods** and the **list of operators and reviewers** are still undecided.
3. **Which repos count.** The policy's inventory lists six repos; the org now has many more.
4. **Sponsors** must not affect anyone's standing (see [grants-and-sponsors.md](../funding/grants-and-sponsors.md)).
5. **Hosting and launch:** no approved hosting, no date.

## Reading the originals

The repo has about 150 docs, many very long (the metric catalog alone is 160 KB). Most date from 2026-10-18 to 10-19, and most are generated from planning data. Start with the [README](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/README.md), [PRODUCT](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/PRODUCT.md) and [GOVERNANCE](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/GOVERNANCE.md). Treat dated audit files (for example `acceptance-audit-2026-10-18.md`) as history.
