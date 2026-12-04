# Grants and sponsors

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-sustainability, pick-your-ai-research (monetization study), Dec 1 all-hands · Visibility: private-derived

## Where the pipeline stands

The sustainability repo tracks every funding idea through stages. As of its last snapshot (2026-10-19):

| Stage | Count | Meaning |
|---|---|---|
| Discovered | 32 | Program found, facts can be checked |
| Verified | 18 | Research on the program reviewed and accepted |
| Qualified / Preparing / Submitted | **0** | No eligibility decision, no application being written, none sent |
| Awarded / Activated | **0 known** | No award or credits recorded |

Source: [funding pipeline](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/funding-pipeline.md). "Verified" means the research is done. It does not mean the project is eligible or will get anything.

Examples of programs researched: AI provider research-credit programs (OpenAI, Anthropic, Google Gemini, Groq), cloud credits (AWS, Azure), Hugging Face community GPUs, NLnet, GitHub Secure Open Source Fund, GitHub Sponsors, CodeRabbit, and fiscal hosts. One upcoming dated deadline is NSF "Pathways to Enable Secure Open-Source Ecosystems" (NSF 26-506), 2027-03-02. It is listed but **not researched**: its research file never reached the main branch, and the record has no reviewer ([2026-11-01 status index](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/workstreams/epic-status-20261101.md)). A workflow re-checks the source links every 6 hours ([`pick-your-ai-sustainability/.github/workflows/source-freshness.yml:L4-L5`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/.github/workflows/source-freshness.yml#L4-L5)); a person last checked the facts on 2026-10-19. The NLnet deadlines (2026-11-03) have passed ([dashboard](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/dashboard.md)).

**Main blocker:** most programs need a real applicant: a legal organization, a fiscal sponsor or an eligible person. That is why grant writing waits for [nonprofit formation](nonprofit-formation.md).

## Grant-writing materials (drafts)

- [Grant application kit](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/funding/grant-application-kit.md): reusable narrative, work package and evidence checklist. The research was accepted. It is not an application.
- [Reusable grant narrative](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/grant-narrative-draft.md): still has bracketed placeholders (amount, applicant).
- [Twelve-month operating budget](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/funding/operating-budget.md) and [needs assessment](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/funding/needs-assessment.md): planning scenarios, not an adopted budget.

**Lead:** T-dawg, once the nonprofit is formed (Dec 1 all-hands). The repo does not name him yet.

## Donations

- [GitHub Sponsors readiness](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/sponsorship/github-sponsors-readiness.md): profile drafted, **not published**. No recipient account exists.
- [Donation channels](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/funding/donation-channel-comparison.md): GitHub Sponsors or a fiscal host first. GoFundMe is a conditional maybe. Kickstarter is not a fit for maintenance.
- Until a 501(c)(3) is recognized (or a charitable fiscal sponsor accepts the project), **no one may describe a gift as tax-deductible**.

## Sponsors: the tier idea vs the ethics drafts

**Floated on Dec 1, not decided:** sponsor tiers where a company pays for placement for N months. Mark leads sales and sponsor pitches.

**What the drafts already say** (proposals, not adopted policy):

1. **Money never buys results.** Sponsorship "cannot buy favorable compatibility outcomes, rankings, benchmark choices, research conclusions, deletion of adverse findings or exclusion of a competing technology" ([sponsorship ethics draft](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/sponsorship-ethics-draft.md), line 5). The [neutrality policy draft](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/policies/vendor-neutrality-and-sponsorship-ethics-draft.md) says the same in other words.
2. **No sponsor veto.** Sponsors may correct factual errors through the same process as anyone else.
3. **Label sponsored things separately** from organic comparisons. The market research says a sponsored slot must sit apart from the ranked list, with a clear label ([monetization study](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/research/market/monetization.md)).
4. **No priced tiers yet.** All six support models (M01-M06) deliberately leave amounts blank. The closest fit to "placement for N months" is **M04, bounded acknowledgment**: a factual name or logo listing for a set term. It has no praise, endorsement, click guarantees or say over how competitors are shown ([support models draft](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/funding/ethical-sponsorship-models-draft.md)).
5. **Clause review before signing:** check exclusivity, branding, renewal, data access and the exit terms ([same policy draft](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/policies/vendor-neutrality-and-sponsorship-ethics-draft.md)). Acknowledgment message drafts are in the [benefits and renewal kit](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/main/docs/funding/sponsor-benefits-and-renewal-kit-draft.md). All of them are unsent drafts.

**Where the tier idea and the guardrails rub:**

| Tier idea | Guardrail it must meet |
|---|---|
| Paid placement on the site | Separate labelled slot, never inside builder results or rankings |
| Placement on the contributor leaderboard | Not allowed to affect anyone's standing (see [leaderboard](../community/leaderboard.md)) |
| A price per tier | Must come from real costs; no tier prices exist |
| Pitching before the nonprofit exists | Who receives the money and signs is unknown; a repo lead role does not authorize either |

## Open decisions

- Adopt the neutrality policy draft as real policy (needs an organization to adopt it).
- Decide whether tiers exist, at what prices, and where placement may appear.
- Who can sign sponsor agreements and receive funds before and after formation.
- Write the Dec 1 decisions into the sustainability repo.
