# Docs-to-code audit: Leaderboard and Sustainability

Audit date: 2026-12-04. Audience: the Pick Your AI project team (written so it can be shared publicly).

## Summary

The leaderboard and sustainability repositories mostly do what their documents say. Published leaderboard contracts reject email addresses, the funding pipeline counts in the docs match the data files, and nothing in either repository claims nonprofit status or tax-deductible giving. We found no High-severity problems. The most important gap is a privacy one: the leaderboard's private GitHub response cache removes email addresses only from `author` and `committer` objects, so other fields that GitHub returns (for example an annotated tag's `tagger`, commit messages and signature payloads) can still keep addresses in that private cache. Nothing is published and no live service exists, so this is a fix to make before launch, not an incident. The other findings are status text that has fallen behind the code or data: the leaderboard README's hosting sentence, 7 of the 98 documented metrics that have no implementation yet, and several dated sustainability documents (license register, dashboard counts, missing research deliverables).

Findings: 0 High, 1 Medium, 5 Low.

## Scope

| Repository | Audited commit |
| --- | --- |
| pick-your-ai-leaderboard | [`8a6ede022da721d6d7432df2c8de7d2769fb5cb1`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/tree/8a6ede022da721d6d7432df2c8de7d2769fb5cb1) (2026-12-03) |
| pick-your-ai-sustainability | [`e65b31956ee98b31e453299438ea9412caa9f615`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/tree/e65b31956ee98b31e453299438ea9412caa9f615) (2026-12-03, "Add MIT license (#198)") |

Every link below is a permalink pinned to the audited commit. The line numbers are shown in the link text, and the quoted text after each link is copied from that line in the clone.

## Findings

### 1. The private collector cache can keep some email addresses that the privacy policy excludes (Medium, privacy)

**Docs say**
- [`pick-your-ai-leaderboard/docs/GOVERNANCE.md:L23`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/GOVERNANCE.md#L23): "Never publish commit emails, private issue content, security findings or inferred identities."
- [`pick-your-ai-leaderboard/docs/evidence-contributor-rights.md:L19`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/evidence-contributor-rights.md#L19): "Private/deleted content, credentials, commit emails, private contact details" (listed under "Excluded or separately gated", that is, for collection and not only for publication)
- [`pick-your-ai-leaderboard/AGENTS.md:L10`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/AGENTS.md#L10): "Do not commit credentials, commit emails, private/customer content"
- The client documentation is more precise, and it names only `author` and `committer`: [`pick-your-ai-leaderboard/docs/github-client.md:L42`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/github-client.md#L42): "Structured `email` fields inside `author` and `committer` objects" and [`pick-your-ai-leaderboard/docs/github-client.md:L44`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/github-client.md#L44): "This is structured-field minimization, not complete payload sanitization: commit messages, Co-authored-by trailers, patches, signatures and other free text are unchanged and can contain addresses."

**Code shows**
- [`pick-your-ai-leaderboard/packages/github/src/client.ts:L88`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/src/client.ts#L88): "Omit structured identity emails; free-text source content is not sanitized here."
- [`pick-your-ai-leaderboard/packages/github/src/client.ts:L110`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/src/client.ts#L110): "key === "author" || key === "committer"," (the only keys whose `email` is removed)
- The minimized response body is then written to the ETag checkpoint store: [`pick-your-ai-leaderboard/packages/github/src/client.ts:L469-L484`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/src/client.ts#L469-L484): "body = minimizeIdentityEmails(await this.body(response, source), source, "invalid_response");…await this.options.checkpoints.save(cacheKey, {". The store is file-backed: [`pick-your-ai-leaderboard/packages/github/src/checkpoints.ts:L174`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/src/checkpoints.ts#L174): "export class FileCheckpointStore implements CheckpointStore {"
- Release checks read annotated tags through that same path: [`pick-your-ai-leaderboard/packages/github/src/release-inclusion.ts:L461`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/src/release-inclusion.ts#L461): "const annotated = await read(`${repositoryPath}/git/tags/${requestedSha}`);". GitHub's tag object carries a `tagger` with name and email, and `tagger` is not a minimized key. A text search for `tagger` in `packages/github/src/` finds no matches, so nothing else removes it.
- The test fixture includes a tagger email ([`pick-your-ai-leaderboard/packages/github/test/release-inclusion.test.mjs:L46`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/test/release-inclusion.test.mjs#L46): "tagger: { name: "raw-tagger", email:"; synthetic address, not reproduced), but the assertion checks only the returned record, not what was cached: [`pick-your-ai-leaderboard/packages/github/test/release-inclusion.test.mjs:L230-L232`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/test/release-inclusion.test.mjs#L230-L232): "assert.doesNotMatch(…JSON.stringify(result),"
- Retention for this private state is still undecided: [`pick-your-ai-leaderboard/docs/GOVERNANCE.md:L173`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/GOVERNANCE.md#L173): "Numeric retention windows and the actual operator/reviewer roster retain their own acceptance gates."

**Why it matters:** GOVERNANCE and the contributor-rights policy read as if commit emails are never collected. The cache is private and nothing is deployed, but once collectors run with real credentials, tagger emails, `Co-authored-by` trailers and signature payloads would be stored with no retention limit.

**Suggested fix:** Add `tagger` (and review other identity-shaped keys such as `user`, `owner`, `pusher`) to the minimization set, add a test that inspects the saved checkpoint, and either decide a checkpoint retention period or state the free-text gap in GOVERNANCE.md.

### 2. The README says hosting still needs an approved decision, but a hosting design has been adopted (Low)

**Docs say**
- [`pick-your-ai-leaderboard/README.md:L39`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/README.md#L39): "Public hosting and the proposed contributor subdomain require their own approved decisions and operational proof."

**Code shows**
- [`pick-your-ai-leaderboard/docs/hosting-architecture.md:L3-L6`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/hosting-architecture.md#L3-L6): "Decision: **hosting-topology/v1**…Review and merge adopt the…engineering design below"
- [`pick-your-ai-leaderboard/docs/hosting-architecture.md:L11-L12`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/hosting-architecture.md#L11-L12): "Select a **DigitalOcean…Droplet with a direct, project-controlled nginx HTTPS edge**"
- [`pick-your-ai-leaderboard/planning/decision-register.json:L15`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/planning/decision-register.json#L15): "Repository boundary adopted; hosting-topology/v1 specifies the engineering architecture for review and merge"
- [`pick-your-ai-leaderboard/.env.example:L7-L8`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/.env.example#L7-L8): "no DNS, deployment or host approval.…PUBLIC_ORIGIN=https://leaderboard.pickyour.ai"
- Nothing is deployed. The only site workflow uploads a build artifact that is kept for 7 days: [`pick-your-ai-leaderboard/.github/workflows/prepare-site.yml:L117-L123`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/.github/workflows/prepare-site.yml#L117-L123): "name: Retain the source-bound build candidate…retention-days: 7". The workflow has no deploy, Pages, CNAME or DNS step (checked by text search of the 125-line file), and the other five workflows in [`pick-your-ai-leaderboard/.github/workflows/`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/tree/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/.github/workflows) are CI only.

**Why it matters:** Readers of the README would not learn that the provider, topology and origin are already chosen. What is still open is provisioning, DNS/TLS and release acceptance.

**Suggested fix:** Change README line 39 to something like: "The engineering hosting design (hosting-topology/v1) is adopted; provisioning, DNS and launch still need their own approvals."

### 3. 7 of the 98 documented metrics have no collector, pipeline or engine code yet (Low)

**Docs say**
- [`pick-your-ai-leaderboard/README.md:L7`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/README.md#L7): "98 metric definitions". The docs, registry and plan agree exactly. Recount: 98 `### ` headings in `docs/METRICS.md`, 98 IDs in `packages/metrics/src/v1/registry.json` and 98 in `planning/metrics-and-ingestion.json`, with identical ID sets (Python set comparison).
- The 7 metrics without code are defined like the others, with nothing marking them as not yet implemented:
  - [`pick-your-ai-leaderboard/docs/METRICS.md:L1052`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/METRICS.md#L1052): "### `commit_attributed_lines`"
  - [`pick-your-ai-leaderboard/docs/METRICS.md:L1169`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/METRICS.md#L1169): "### `retained_lines`"
  - [`pick-your-ai-leaderboard/docs/METRICS.md:L1578`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/METRICS.md#L1578): "### `cross_workstream_reviews`"
  - [`pick-your-ai-leaderboard/docs/METRICS.md:L1637`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/METRICS.md#L1637): "### `evidence_reviews`"
  - [`pick-your-ai-leaderboard/docs/METRICS.md:L2928`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/METRICS.md#L2928): "### `project_items_curated`"
  - [`pick-your-ai-leaderboard/docs/METRICS.md:L5392`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/METRICS.md#L5392): "### `outreach`"
  - [`pick-your-ai-leaderboard/docs/METRICS.md:L5451`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/METRICS.md#L5451): "### `appreciation`"

**Code shows**
- Recount: we searched every non-test `.ts`, `.tsx`, `.mjs` and `.js` file under `packages/` and `apps/` (excluding `node_modules`, `dist` and test folders) for each metric ID as a quoted string literal. 91 IDs appear in source. These 7 appear only in the registry JSON, for example [`pick-your-ai-leaderboard/packages/metrics/src/v1/registry.json:L3501`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/metrics/src/v1/registry.json#L3501): ""id": "outreach"," and [`pick-your-ai-leaderboard/packages/metrics/src/v1/registry.json:L3541`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/metrics/src/v1/registry.json#L3541): ""id": "appreciation","

**Why it matters:** The repository's own rule asks that missing work stay visible ([`pick-your-ai-leaderboard/AGENTS.md:L8`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/AGENTS.md#L8): "Derived counts are generated; do not patch a count to hide missing work."). Nothing in the docs shows which definitions are still planning-only.

**Suggested fix:** Add an implementation-status column (implemented, planned, deferred) to the metric catalog, or generate one from the collector and engine code.

### 4. The Sustainability IP register still says the repository has no license (Low)

**Docs say**
- [`pick-your-ai-sustainability/docs/nonprofit/ip-stewardship-register.md:L7`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/nonprofit/ip-stewardship-register.md#L7): "**Sustainability has no LICENSE or COPYING file in its complete, 92-leaf accepted tree at `9d83cabc`**"
- [`pick-your-ai-sustainability/docs/nonprofit/ip-stewardship-register.md:L20`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/nonprofit/ip-stewardship-register.md#L20): "No LICENSE/COPYING file found anywhere in this complete tree."
- [`pick-your-ai-sustainability/docs/nonprofit/ip-stewardship-register.md:L35`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/nonprofit/ip-stewardship-register.md#L35): "No repository-wide license file found"

**Code shows**
- [`pick-your-ai-sustainability/LICENSE:L1-L3`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/LICENSE#L1-L3): "MIT License…Copyright (c) 2026 Pick Your AI contributors", added in the audited commit "Add MIT license (#198)".

**Why it matters:** The register is dated to an older tree, so it is accurate about that tree. But it is the document a grant reviewer or fiscal sponsor would read about rights, and it now contradicts the repository.

**Suggested fix:** Add a dated note to the register recording the MIT license from #198, and keep the open questions about who holds the rights.

### 5. Dashboard research-status counts are behind the data (Low)

**Docs say**
- [`pick-your-ai-sustainability/docs/dashboard.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/dashboard.md#L3): "Initial populated report `2026-10-20T05:35:18Z-initial`."
- [`pick-your-ai-sustainability/docs/dashboard.md:L14-L16`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/dashboard.md#L14-L16): "Research status: Blocked | 8 |…Research status: Done | 34 |…Research status: Ready | 8 |"

**Code shows**
- Recount with Python over `work_status` in `data/opportunities.json` (50 records): Done 37, Blocked 8, Ready 5. The `research_status` field in `data/funding-pipeline.json` gives the same 37 / 8 / 5. Example record: [`pick-your-ai-sustainability/docs/dashboard.md:L97`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/dashboard.md#L97): "`NSF-PESOSE-26-506`" is listed as "Ready / Discovered" in both.
- Lifecycle counts still match: 32 Discovered and 18 Verified (see Confirmed matches).

**Why it matters:** Readers could take the dashboard's 34 Done as current. Three records have moved from Ready to Done since the 2026-10-20 snapshot.

**Suggested fix:** Regenerate `docs/dashboard.md` with `scripts/build_dashboard.py`, or label it clearly as the 2026-10-20 snapshot.

### 6. Four research deliverables listed in the status index never reached main (Low)

**Docs say**
- [`pick-your-ai-sustainability/docs/workstreams/epic-status-20261101.md:L67`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/workstreams/epic-status-20261101.md#L67): `#27, #28, #30, #31 deliverables…not found on main.`
- [`pick-your-ai-sustainability/docs/dashboard.md:L46`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/dashboard.md#L46): "**Missing review references:**…`NSF-PESOSE-26-506`"

**Code shows**
- All four paths are missing at the audited commit: `docs/research/digital-commons-grant-screen.md`, `docs/research/ai-transparency-funding-screen.md`, `data/opportunities/nsf-pesose.json` and `docs/research/charitable-grant-prospect-matrix.md` (checked with `ls`). [`pick-your-ai-sustainability/data/opportunities/`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/tree/e65b31956ee98b31e453299438ea9412caa9f615/data/opportunities) holds 4 other files.
- The NSF PESOSE record ([`pick-your-ai-sustainability/data/opportunities.json:L2935`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/data/opportunities.json#L2935): ""opportunity_id": "NSF-PESOSE-26-506",") has no reviewer: [`pick-your-ai-sustainability/data/opportunities.json:L3031-L3035`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/data/opportunities.json#L3031-L3035): ""review": {…"reviewer": null,…"decision": "Source consistency reviewed; full research deliverable not accepted",". Its deadline is listed: [`pick-your-ai-sustainability/docs/dashboard.md:L125`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/dashboard.md#L125): "NSF-PESOSE-26-506 | 2027-03-02 | 17:00 | Submitting organization local time; exact zone Unknown"

**Why it matters:** The status index already reports this gap honestly. This is the program with the nearest future deadline in the register (2027-03-02), and its research has not been merged.

**Suggested fix:** Recover the work from issues #27, #28, #30 and #31 into PRs, or close those issues as not done so the gap is tracked in one place.

## Confirmed matches

- **Published leaderboard contracts reject email.** [`pick-your-ai-leaderboard/docs/contract-candidate.md:L5`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/contract-candidate.md#L5): "email is not part of the contract." and [`pick-your-ai-leaderboard/docs/contract-candidate.md:L7`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/contract-candidate.md#L7): "Strict schemas reject unmodeled fields such as email."
- **Webhooks store only a minimized envelope.** [`pick-your-ai-leaderboard/packages/ingestion/src/webhook.ts:L251`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/ingestion/src/webhook.ts#L251): "const envelope = minimize(payload,", as documented in [`pick-your-ai-leaderboard/docs/delivery-payload-expiry.md:L11-L13`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/delivery-payload-expiry.md#L11-L13): "Raw signed bytes, titles, bodies, emails and logins are not…persisted by this receiver."
- **OAuth keeps no email.** A test checks this: [`pick-your-ai-leaderboard/apps/controls/test/controls.test.mjs:L1127`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/apps/controls/test/controls.test.mjs#L1127): "never retains email"
- **The web prototype uses synthetic data and does not claim to detect AI use.** [`pick-your-ai-leaderboard/apps/web/src/data/synthetic.ts:L2`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/apps/web/src/data/synthetic.ts#L2): "SYNTHETIC PROTOTYPE FIXTURE." and [`pick-your-ai-leaderboard/apps/web/src/components/Layout.tsx:L116-L117`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/apps/web/src/components/Layout.tsx#L116-L117): "does not establish manual authorship or the absence of AI…assistance." A text search found no `avatar` in `apps/web/src`.
- **Declared AI co-authors are handled as the docs describe.** [`pick-your-ai-leaderboard/docs/METRICS.md:L63`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/docs/METRICS.md#L63): "are declared assistance metadata, not a human contributor identity." and [`pick-your-ai-leaderboard/packages/github/src/normalizers.ts:L3134`](https://github.com/Pick-Your-AI/pick-your-ai-leaderboard/blob/8a6ede022da721d6d7432df2c8de7d2769fb5cb1/packages/github/src/normalizers.ts#L3134): "A declared model is assistance metadata."
- **No token, spend or billing metric.** A text search of leaderboard source found no token-cost or spend tracking. None of the 98 metric IDs is a cost metric.
- **Funding pipeline counts match the data.** [`pick-your-ai-sustainability/docs/funding-pipeline.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/funding-pipeline.md#L3): "50 program/channel records", [`pick-your-ai-sustainability/docs/funding-pipeline.md:L13-L14`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/funding-pipeline.md#L13-L14): "32 records…| 18:" and [`pick-your-ai-sustainability/docs/funding-pipeline.md:L17`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/funding-pipeline.md#L17): "Submitted | Receipt from actual application | None in this execution". Recount with Python: `data/funding-pipeline.json` has 50 records ([`pick-your-ai-sustainability/data/funding-pipeline.json:L5`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/data/funding-pipeline.json#L5): ""record_count": 50,"), 32 Discovered and 18 Verified, and [`pick-your-ai-sustainability/data/funding-pipeline.json:L7`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/data/funding-pipeline.json#L7): ""applications_submitted": 0,". `data/opportunities.json` also has 50 records, 32 Discovered and 18 Verified.
- **The deadlines in the docs match the data.** [`pick-your-ai-sustainability/docs/dashboard.md:L123-L124`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/docs/dashboard.md#L123-L124): "NLNET-CODESUPPLY | 2026-11-03 | 12:00 | CET (UTC+01:00) | 2026-11-03T11:00:00Z…NLNET-RESTACK | 2026-11-03". `data/opportunities.json` records the same `deadline_utc` for both. Both deadlines have now passed.
- **Source freshness automation exists as described.** [`pick-your-ai-sustainability/.github/workflows/source-freshness.yml:L4-L5`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/.github/workflows/source-freshness.yml#L4-L5): "schedule:…cron: '23 */6 * * *'" (every 6 hours).
- **Every script that the docs reference exists** in [`pick-your-ai-sustainability/scripts/`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/tree/e65b31956ee98b31e453299438ea9412caa9f615/scripts): `apply_native_relationships.py`, `build_dashboard.py`, `check_source_freshness.py`, `compute_demand.py`, `operating_budget.py`, `validate_repository.py`.
- **There are no nonprofit or deductibility claims.** Sustainability states only an intention: [`pick-your-ai-sustainability/README.md:L38`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/README.md#L38): "The community intends to pursue US 501(c)(3) recognition." Worked examples avoid tax promises: [`pick-your-ai-sustainability/templates/examples/sponsorship-neutrality-worked-examples.md:L57`](https://github.com/Pick-Your-AI/pick-your-ai-sustainability/blob/e65b31956ee98b31e453299438ea9412caa9f615/templates/examples/sponsorship-neutrality-worked-examples.md#L57): "does not call the payment a tax-deductible donation or promise a particular tax result." Every "deductib" match in `scripts/`, `templates/` and `data/` is conditional or negative. The leaderboard has no "nonprofit", "donat" or "deductib" text at all (case-insensitive search).

## Method and limits

- This report is based on static evidence only. We read files in clones at the audited commits with `grep`, `sed`, `git show` and isolated Python (`python3 -I`) scripts. No repository code, build or test was run, so runtime behaviour (for example what GitHub actually returns to the collector) is inferred from the code and GitHub's documented API shapes.
- Every cited line range was re-opened at the audited commit, and the quoted text was matched against it automatically before publishing. Counts were recounted from the clones as noted in each finding.
- The clones are shallow, so PR merge dates and repository history were not checked.
- Hosting, DNS, Actions settings and branch rulesets live in GitHub settings, not files, and were not inspected.
