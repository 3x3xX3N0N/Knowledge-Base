# Contributor leaderboard

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-leaderboard, Dec 1 all-hands · Visibility: private-derived

## What it is

A planned public site that shows who did what across the Pick-Your-AI repos, with links to the evidence. The proposed name is **PickYour.AI Credits**, with the tagline "Contributions, with evidence." ([README](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/README.md)).

**What exists today:** a very detailed plan (20 epics, 112 work packages, 98 metric definitions), plus real code. The collectors are read-only GitHub API clients, with an opt-in test against one authorized public repo ([source canary](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/github-source-canary.md)). They have **not been connected to GitHub with credentials**, and the tests and the web prototype use synthetic data.

**Hosting:** a design is adopted: a DigitalOcean server with an nginx front end at `leaderboard.pickyour.ai` ([hosting architecture](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/hosting-architecture.md), [`pick-your-ai-leaderboard/.env.example:L7-L8`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/.env.example#L7-L8)). **Nothing is provisioned or deployed.** The only site workflow builds the site and keeps the build for 7 days ([`pick-your-ai-leaderboard/.github/workflows/prepare-site.yml:L117-L123`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/.github/workflows/prepare-site.yml#L117-L123)). The repo README still says hosting needs approval; that line is out of date.

## What it measures

The [metric catalog](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/METRICS.md) defines 98 metrics. They cover pull requests, code changed, reviews, issues, triage, planning, research, documentation, design, accessibility, testing, maintenance and community work. **7 of the 98 have no code yet** (for example `outreach`, `appreciation` and `retained_lines`); the catalog does not mark which ones.

Ground rules ([README](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/README.md), [governance](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/GOVERNANCE.md)):

- **No single "contributor score."** Each board shows its unit, time period, coverage and counting rules.
- Raw activity, accepted outcomes and reviewed recognition are labelled separately.
- Recognition "is not a measure of a person's worth or a performance-management system."
- Raw comment or reaction volume is not rewarded as quality.

## Privacy rules (adopted policy, not yet running)

From the [evidence and contributor-rights policy](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/evidence-contributor-rights.md) (2026-10-18) and [governance](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/GOVERNANCE.md):

- **Only approved public sources.** A repo must be explicitly added before anything from it counts.
- **Never published:** commit emails, private issues or PRs, security findings, guessed identities, and guesses about effort, hours or whether work was done by AI. (Declared AI co-authors in commit trailers are kept as private "assistance" notes, not guessed.)
- **Emails are kept out of everything published, but the private collector cache can still hold some.** The code strips emails only from commit `author` and `committer` fields ([`pick-your-ai-leaderboard/packages/github/src/client.ts:L110`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/src/client.ts#L110)). Release tagger emails ([`pick-your-ai-leaderboard/packages/github/src/release-inclusion.ts:L461`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/src/release-inclusion.ts#L461)) and addresses inside commit text can reach the cache, and no retention period is set. Nothing has been collected for real yet.
- **Contributors appear by default, with opt-out.** Public facts from approved sources are shown, and verified opt-out hides a person everywhere, including history. Optional profile details and off-GitHub evidence are **opt-in**.
- Corrections and appeals must exist, with a reviewer who was not involved.

Note: "on by default, opt out" differs from the opt-in-only rule for the CompleteTech "who we are" page. This difference has not been discussed.

## Open decisions

1. **Money and AI-token tracking (wanted on Dec 1; no design).** None of the 98 metrics covers tokens or money spent, and the code has no token, cost or spend tracking. Things to settle first:
   - **Consent:** spending data is personal, so it should be opt-in, not opt-out. The current policy has no category for it.
   - **Fairness:** ranking by spend rewards whoever spends most, which clashes with the "no single score" rule. A neutral display (team totals, or "cost of this feature") is safer than a ranking.
   - **Repo rules:** the leaderboard's [AGENTS.md](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/AGENTS.md) forbids committing "assistant session receipts". Token data needs its own storage and privacy decision.
   - **Data source:** the [AI usage ledger](ai-usage-ledger.md) could collect it, but nobody has proposed that.
2. **Retention periods** and the **list of operators and reviewers** are still undecided.
3. **Which repos count.** The policy's inventory lists six repos; the org now has many more.
4. **Sponsors** must not affect anyone's standing (see [grants-and-sponsors.md](../funding/grants-and-sponsors.md)).
5. **Launch:** the hosting design is adopted, but provisioning, DNS and launch still need approval. No date.

## Reading the originals

The repo has about 150 docs, many very long (the metric catalog alone is 160 KB). Most date from 2026-10-18 to 10-19, and most are generated from planning data. Start with the [README](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/README.md), [PRODUCT](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/PRODUCT.md) and [GOVERNANCE](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/main/docs/GOVERNANCE.md). Treat dated audit files (for example `acceptance-audit-2026-10-18.md`) as history.
