# Docs-to-code audit: research data and catalog pipeline

Audit date: 2026-12-04 · Area: research catalog data, research validation and CI, and the catalog-pipeline bootstrap · Evidence: static reading of the repositories at the commits below

## Summary

Both repositories describe themselves accurately in most respects. Every documented validation command exists, and CI runs exactly that set. The research data matches its own README counts. Both repos are honest that validators check shape, not truth. The pipeline openly calls its code synthetic-only and its architecture a target. The drift is mostly in places where data or code moved on after the docs were written. The research docs describe "existing" `verified` provenance entries, but none remain in the current data. The publication-eligibility inventory covers only about half of today's proposals. Several workstreams are marked research-complete while some of their component kinds have no catalog records yet. On the pipeline side, the README status block and the architecture's description of the bootstrap predate the merged Python building blocks. No High-severity drift was found in this area.

## Scope

| Repository | Audited commit | Role in this audit |
| --- | --- | --- |
| `pick-your-ai-research` | [`0160812`](https://github.com/Pick-Your-AI/pick-your-ai-research/commit/01608126652bd67bafd61763039a2e2d9ffaf8e1) (2026-11-19) | Research docs, catalog and pricing proposals, validators, CI |
| `pick-your-ai-catalog-pipeline` | [`a568ef2`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/commit/a568ef2ebe4035175c51f2fee521a630981cc39a) (2026-12-03) | Pipeline docs, draft schemas, `src/` building blocks, CI |

All links below are permalinks pinned to these commits. Each citation shows the cited lines in the link text and quotes the key text from that line.

## Findings

| # | Severity | Finding |
| --- | --- | --- |
| M1 | Medium | The docs describe existing `verified` provenance entries; the current data has none |
| M2 | Medium | The publication-eligibility inventory covers 66 of today's 124 catalog proposals |
| M3 | Medium | Workstreams marked research-complete have kinds with no catalog records |
| L1 | Low | "Never zero" and "verified needs independent support" are review-only rules |
| L2 | Low | T6 is optional in the registry but not described as optional |
| L3 | Low | The MR09 CI workflow is missing from the main validation docs |
| L4 | Low | The pipeline README's status block predates the current code (test count) |
| L5 | Low | The pipeline architecture doc does not account for the merged Python building blocks |
| L6 | Low | The pipeline README says builder compatibility "is delivered", but no code reads the builder contract yet |

### M1. The docs describe existing `verified` provenance entries; the current data has none

**Severity:** Medium

**Docs say:**

- [`pick-your-ai-research/research/T0-configuration/catalog-data-sources.md:L32`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T0-configuration/catalog-data-sources.md#L32)
  > `` Existing `verified` entries were admitted under the older workflow's source-check definition. ``
- [`pick-your-ai-research/docs/RESEARCH_WORKFLOW.md:L26`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/RESEARCH_WORKFLOW.md#L26)
  > `` Historical `verified` entries admitted under the former source-check convention are not automatically independently verified ``

**Code shows:**

- All 407 provenance entries across the 124 catalog proposals, and all 14 rate provenances across the 3 pricebooks, are `unverified`. That makes 0 of 421 `verified` (counted by a JSON reader over `catalog/proposals/*.json` and `pricing/proposals/*.json`). No other JSON file in the repository contains `"verification_status": "verified"` either (searched).
- The enum still allows the value:
  - [`pick-your-ai-research/contracts/v1/schemas/common.schema.json:L80-L87`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/schemas/common.schema.json#L80-L87)
    > `"verified",`

**Why it matters:** Reviewers are told to inspect historical `verified` claims before presenting that grade, and readers may assume some catalog data carries a stronger grade than it does. The clone is shallow, so this audit cannot tell whether the entries were relabelled or removed.

**Suggested fix:** Change both passages to past tense (for example, "Earlier revisions contained `verified` entries…; none remain as of `0160812`"), or remove them.

### M2. The publication-eligibility inventory covers 66 of today's 124 catalog proposals

**Severity:** Medium

**Docs say:**

- The handoff is pinned to a 2026-10-18 snapshot, and its inventory "identifies every catalog and pricebook proposal at the snapshot":
  - [`pick-your-ai-research/docs/PUBLICATION_ELIGIBILITY_HANDOFF.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/PUBLICATION_ELIGIBILITY_HANDOFF.md#L3)
    > `` Audit snapshot: `7115e77caf2d766b98d42dd8d75ee65325f2d4e7` (2026-10-18). ``
  - [`pick-your-ai-research/docs/PUBLICATION_ELIGIBILITY_HANDOFF.md:L15`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/PUBLICATION_ELIGIBILITY_HANDOFF.md#L15)
    > `identifies every catalog and pricebook proposal at the snapshot`
  - [`pick-your-ai-research/docs/publication-artifact-inventory.json:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/publication-artifact-inventory.json#L3)
    > `Dated research handoff inventory, not a publication allowlist or a rights grant.`
- The pipeline treats this handoff as the reference for publication eligibility:
  - [`pick-your-ai-catalog-pipeline/README.md:L71`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/README.md#L71)
    > `establishes no blanket permission for complete existing catalog or pricebook artifacts`

**Code shows:**

- The inventory names 66 catalog files and 3 pricebooks. The repository now has 124 catalog proposals, so 60 have no inventory entry. 2 inventoried files no longer exist (all counted by comparing inventory paths with `catalog/proposals/`). One of the missing files:
  - [`pick-your-ai-research/docs/publication-artifact-inventory.json:L118`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/publication-artifact-inventory.json#L118)
    > `"path": "catalog/proposals/t2-compute-amd-mi300x-2026-10-16.json",`

**Why it matters:** The handoff is honest about its date, and it grants nothing. But a reader who checks "is this record covered by the eligibility review?" will find no answer for nearly half of today's records, and nothing in the docs warns about this.

**Suggested fix:** Add a note to `PUBLICATION_ELIGIBILITY_HANDOFF.md` saying that proposals added after `7115e77` (60 as of `0160812`) are not inventoried, or regenerate the inventory against a current commit.

### M3. Workstreams marked research-complete have kinds with no catalog records

**Severity:** Medium

**Docs say:**

- [`pick-your-ai-research/research/T3-knowledge-retrieval/README.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T3-knowledge-retrieval/README.md#L3)
  > `Status: research complete`
- [`pick-your-ai-research/research/T6-deployment-operations/README.md:L4`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T6-deployment-operations/README.md#L4)
  > `Status: all five child decision records are research-complete`
- T5 names four kinds and calls itself a summary of the merged component records:
  - [`pick-your-ai-research/research/T5-training-fine-tuning/README.md:L3-L4`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T5-training-fine-tuning/README.md#L3-L4)
    > `` Kinds: `training_framework`, `training_compute`, `training_dataset`, `fine_tuned_model` ``

**Code shows:**

- Only 19 of the 29 registry kinds have any catalog proposal (counted from the `kind` field of all 124 proposals against `component-registry.json`). The 10 kinds with no proposal:
  - T0: `workload` and `deployment_mode`. T0 is marked "partial", so this is expected.
  - T3: `data_source`, `knowledge_base` and `rag_pipeline`.
  - T5: `training_compute`, `training_dataset` and `fine_tuned_model`.
  - T6: `guardrail` and `deployment_target`.
- What the tiers hold (counted): T5's 4 records are all `training_framework`. T6's 35 records are 33 `evaluation_suite`, 1 `monitoring_stack` and 1 `cost_policy`.

**Why it matters:** "Research complete" can reasonably mean the decision records are done, not that catalog records exist. Some kinds (for example, a user's own data source) may never need vendor records. But nothing says this. Website and pipeline readers who plan real-data intake may assume every kind in a "complete" tier has data to show.

**Suggested fix:** In each tier README, add a line listing which kinds have catalog proposals and which are intentionally note-only.

### L1. "Never zero" and "verified needs independent support" are review-only rules

**Severity:** Low

**Docs say:**

- [`pick-your-ai-research/pricing/proposals/README.md:L3`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/pricing/proposals/README.md#L3)
  > `Missing prices are unknown, never zero.`
- [`pick-your-ai-research/research/T0-configuration/catalog-data-sources.md:L34`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T0-configuration/catalog-data-sources.md#L34)
  > `` Use `verified` for new entries only with linked independent corroboration ``
- The workflow doc is clear that CI does not prove claims and leaves some checks to reviewers:
  - [`pick-your-ai-research/docs/RESEARCH_WORKFLOW.md:L50`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/RESEARCH_WORKFLOW.md#L50)
    > `It does not fetch sources, verify remote hashes or rights, establish freshness, prove claims, or guarantee secrets are absent.`

**Code shows:**

- The validator never reads `verification_status` (0 occurrences in the file, counted), so a new `verified` label without linked support would pass CI:
  - [`pick-your-ai-research/scripts/validate_research.py:L1`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/scripts/validate_research.py#L1)
    > `does not certify claims or publish runtime artifacts`
- The contract's decimal type allows `"0"`, and the validator has no zero-price check (searched for `amount` and `unit_price`: 0 hits):
  - [`pick-your-ai-research/contracts/v1/schemas/common.schema.json:L26-L29`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/schemas/common.schema.json#L26-L29)
    > `"pattern": "^(0|[1-9][0-9]*)(\\.[0-9]{1,12})?$",`
- No current rate is zero (0 of 14, counted), so the data complies today.
- By contrast, the pipeline's draft code does enforce a source-checked / reproduced split, though only on synthetic inputs:
  - [`pick-your-ai-catalog-pipeline/src/evidence/__init__.py:L68-L72`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/src/evidence/__init__.py#L68-L72)
    > `lineage_reproduced = True`

**Why it matters:** This is a gap, not a contradiction. The docs do not claim CI checks these rules. They are cheap to automate, and right now they rest entirely on reviewer attention.

**Suggested fix:** Consider adding two validator checks: reject a `"0"` rate amount, and flag any new `verified` provenance entry that lacks a linked evidence note.

### L2. T6 is optional in the registry but not described as optional

**Severity:** Low

**Docs say:**

- The research README marks T3, T4 and T5 "(optional)" but not T6. The vision doc names T3 to T5 as the optional tiers:
  - [`pick-your-ai-research/README.md:L64`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/README.md#L64)
    > `[T6: Deployment & Operations](https://github.com/Pick-Your-AI/pick-your-ai-research/issues/34)`
  - [`pick-your-ai-research/docs/vision.md:L43`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/vision.md#L43)
    > `Optional tiers (T3 to T5) stay optional.`

**Code shows:**

- All 5 T6 kinds have `activation: optional` in the frozen registry (counted). Only the T0 and T1 kinds are `always`. Two examples:
  - [`pick-your-ai-research/contracts/v1/schemas/component-registry.json:L149-L152`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/schemas/component-registry.json#L149-L152)
    > `"activation": "optional",`
  - [`pick-your-ai-research/contracts/v1/schemas/component-registry.json:L161-L164`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/schemas/component-registry.json#L161-L164)
    > `"activation": "optional",`

**Why it matters:** Small. Builders and UI copy may treat T6 as required when the contract does not.

**Suggested fix:** Either mark T6 "(optional)" in the README and vision, or say what "optional" means at the tier level compared with the kind level.

### L3. The MR09 CI workflow is missing from the main validation docs

**Severity:** Low

**Docs say:**

- The README and RESEARCH_WORKFLOW list seven validation commands (counted). CI runs exactly those seven (see Confirmed matches). Neither doc mentions a second workflow:
  - [`pick-your-ai-research/README.md:L133-L143`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/README.md#L133-L143)
    > `` For market prompt changes, also run `python prompts/market/validate_prompts.py`. ``

**Code shows:**

- A second, path-filtered workflow runs the MR09 estimator tests:
  - [`pick-your-ai-research/.github/workflows/mr09-estimator-validation.yml:L1`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/.github/workflows/mr09-estimator-validation.yml#L1)
    > `name: MR09 estimator CPU validation`
- Only the MR09 package README mentions it:
  - [`pick-your-ai-research/research/market/measurements/gguf-parser-mr09/README.md:L23`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/market/measurements/gguf-parser-mr09/README.md#L23)
    > `runs when this package, its preparation script or its native fixtu`

**Why it matters:** Contributors who touch the MR09 paths may be surprised by a Go-based check that the main docs do not mention.

**Suggested fix:** Add one sentence to the validation section of `docs/RESEARCH_WORKFLOW.md` that names the MR09 workflow and its path filter.

### L4. The pipeline README's status block predates the current code (test count)

**Severity:** Low

**Docs say:**

- [`pick-your-ai-catalog-pipeline/README.md:L5`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/README.md#L5)
  > `**Bootstrap status — 2026-10-23 13:45:25 UTC:**`
- [`pick-your-ai-catalog-pipeline/README.md:L11`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/README.md#L11)
  > `the earlier log-verified **100-test** result remains attached to revision`

**Code shows:**

- `tests/` now holds 272 `def test` methods in 14 files (counted with `grep`). Seven `src/` modules were also added after the snapshot (see L5). The README ties the 100-test figure to an older revision, so the number is not wrong, only stale.

**Why it matters:** The README's opening block is the first thing contributors read, and it describes a repository from six weeks earlier.

**Suggested fix:** Move the dated bootstrap audit into `docs/BOOTSTRAP_STATUS.md` and open the README with a short current-state line.

### L5. The pipeline architecture doc does not account for the merged Python building blocks

**Severity:** Low

**Docs say:**

- [`pick-your-ai-catalog-pipeline/docs/ARCHITECTURE.md:L5`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/docs/ARCHITECTURE.md#L5)
  > `The repository bootstrap contains a planning baseline, draft schemas, synthetic examples and validation tools`
- [`pick-your-ai-catalog-pipeline/docs/ARCHITECTURE.md:L101`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/docs/ARCHITECTURE.md#L101)
  > `TypeScript/Node is the proposed production worker language to align with the selected canonical service.`
- [`pick-your-ai-catalog-pipeline/docs/ARCHITECTURE.md:L101`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/docs/ARCHITECTURE.md#L101)
  > `Repository planning utilities remain Python and do not imply a Python production runtime.`

**Code shows:**

- [`pick-your-ai-catalog-pipeline/src/`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/tree/a568ef2ebe4035175c51f2fee521a630981cc39a/src) holds 7 Python modules (audit, changes, delivery, evidence, freshness, quarantine, reconciliation; 1,194 lines, counted with `wc -l`). They are not planning utilities. They are self-described synthetic-only rehearsals of pipeline stages:
  - [`pick-your-ai-catalog-pipeline/src/evidence/__init__.py:L1`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/src/evidence/__init__.py#L1)
    > `Bounded, synthetic-only CP-06.02 evidence qualification rehearsal.`
  - [`pick-your-ai-catalog-pipeline/src/changes/__init__.py:L1`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/src/changes/__init__.py#L1)
    > `Deterministic, synthetic-only source change classification (CP-11.02).`
- No TypeScript or `package.json` exists anywhere in the repository (searched).

**Why it matters:** New contributors may not know whether to extend these Python modules or wait for a TypeScript runtime. The architecture doc is the natural place to answer that.

**Suggested fix:** Add a sentence to ARCHITECTURE §Status saying that `src/` holds Python synthetic rehearsals, and whether they are throwaway or meant to be ported.

### L6. The pipeline README says builder compatibility "is delivered", but no code reads the builder contract yet

**Severity:** Low

**Docs say:**

- [`pick-your-ai-catalog-pipeline/README.md:L30`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/README.md#L30)
  > `Builder compatibility is delivered through reviewed projections and versioned handoffs.`

**Code shows:**

- No Python file in the pipeline refers to `contracts/v1`, `catalog/proposals` or `pricing/proposals` (searched). The draft schema uses its own 27 `entity_kind` values, not the 29 builder kinds (enumerated from `schemas/v0.1/catalog-record.schema.json`). The README says this itself two paragraphs later:
  - [`pick-your-ai-catalog-pipeline/README.md:L69`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/README.md#L69)
    > `No current research proposal is automatically imported as cleared product data.`

**Why it matters:** Small. The present tense on line 30 reads as a delivered capability, while the rest of the repo is clear that it is planned.

**Suggested fix:** Change "is delivered" to "will be delivered" on line 30, or add "(planned)".

## Confirmed matches

- **Research counts.** 124 catalog proposals (T1 12, T2 33, T3 5, T4 35, T5 4, T6 35) and 3 pricebooks with 14 rates. All proposals parse and use `schema_version` 1.0.0. All `updated_at` values fall between 2026-10-16 and 2026-10-18. Statuses: 112 active, 11 preview, 1 deprecated (all counted from the JSON).
- **Contract counts match the contract README** (29 kinds, 59 edges, 45 rules, counted from the JSON):
  - [`pick-your-ai-research/contracts/v1/README.md:L19`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/README.md#L19)
    > `**29 component kinds**`
  - [`pick-your-ai-research/contracts/v1/README.md:L25`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/README.md#L25)
    > `**59 starter cross-tier edges**`
- **Research CI runs exactly the documented commands.** The workflow's seven `run` steps (counted) match the README and RESEARCH_WORKFLOW lists, and the workflow doc says so:
  - [`pick-your-ai-research/.github/workflows/research-validation.yml:L18-L24`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/.github/workflows/research-validation.yml#L18-L24)
    > `- run: python prompts/mobile/validate_prompts.py`
  - [`pick-your-ai-research/docs/RESEARCH_WORKFLOW.md:L34-L42`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/RESEARCH_WORKFLOW.md#L34-L42)
    > `python scripts/validate_research.py`
  - [`pick-your-ai-research/docs/RESEARCH_WORKFLOW.md:L50`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/docs/RESEARCH_WORKFLOW.md#L50)
    > `CI runs the same checks.`
- **The research validator requires public sources, rejects fixture IDs and states its limits:**
  - [`pick-your-ai-research/scripts/validate_research.py:L173-L176`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/scripts/validate_research.py#L173-L176)
    > `each provenance entry needs a real public source URL`
  - [`pick-your-ai-research/scripts/validate_research.py:L356`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/scripts/validate_research.py#L356)
    > `Evidence review is still required.`
  - `checked_at` and `verification_status` are schema-required:
    - [`pick-your-ai-research/contracts/v1/schemas/common.schema.json:L93-L96`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/contracts/v1/schemas/common.schema.json#L93-L96)
      > `"checked_at",`
- **Pipeline CI runs exactly the documented commands** (4 commands plus install, counted):
  - [`pick-your-ai-catalog-pipeline/README.md:L51-L57`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/README.md#L51-L57)
    > `python -m unittest discover -s tests -v`
  - [`pick-your-ai-catalog-pipeline/.github/workflows/validate.yml:L22-L31`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/.github/workflows/validate.yml#L22-L31)
    > `run: python scripts/render_docs.py --check`
- **No ingestion, as documented.** A search of `src/` and `scripts/` for `requests`, `httpx`, `socket`, `psycopg`, `sqlalchemy` and `DATABASE_URL` finds only one docstring in an issue-graph planning script (the planning scripts talk to GitHub for issue management, not to data sources). There is no connector, scheduler, Postgres or Render code. The architecture doc frames itself as a target:
  - [`pick-your-ai-catalog-pipeline/docs/ARCHITECTURE.md:L5`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/docs/ARCHITECTURE.md#L5)
    > `This document specifies the implementation target.`
- **Pipeline draft contract.** The `const` `catalog-pipeline-draft-0.1.0`, and 27 `entity_kind` values as the conformance doc says (enumerated):
  - [`pick-your-ai-catalog-pipeline/schemas/v0.1/catalog-record.schema.json:L10`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/schemas/v0.1/catalog-record.schema.json#L10)
    > `"const": "catalog-pipeline-draft-0.1.0"`
  - [`pick-your-ai-catalog-pipeline/docs/testing/contract-conformance.md:L16`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/docs/testing/contract-conformance.md#L16)
    > `each of the 27 currently declared kinds`
- **Planned issues.** `planning/issues/` holds 81 files (`CP.md` plus 80 `CP-*.md`, counted), matching the README:
  - [`pick-your-ai-catalog-pipeline/README.md:L5`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/README.md#L5)
    > `All **81 canonical issues**`
- **The pipeline's draft evidence code never grants publication:**
  - [`pick-your-ai-catalog-pipeline/schemas/evidence-assessment.schema.json:L15`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/schemas/evidence-assessment.schema.json#L15)
    > `"review_state": {"enum": ["unknown", "source_checked", "reviewed", "independently_reproduced"]},`
  - [`pick-your-ai-catalog-pipeline/src/evidence/__init__.py:L90`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/src/evidence/__init__.py#L90)
    > `"publication_eligible": False,`
- **No automatic TTL, consistent across both repos:**
  - [`pick-your-ai-research/research/T0-configuration/catalog-data-sources.md:L39`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/research/T0-configuration/catalog-data-sources.md#L39)
    > `No time-to-live is adopted`
  - [`pick-your-ai-catalog-pipeline/docs/ARCHITECTURE.md:L111`](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/a568ef2ebe4035175c51f2fee521a630981cc39a/docs/ARCHITECTURE.md#L111)
    > `A capture interval is an operating parameter, not automatic expiration of every fact.`

## Method and limits

- **Static evidence only.** No repository code, validator, build or test was run. Counts come from small, isolated `python3 -I` JSON readers and from `grep`/`wc`, which took repository paths as arguments.
- **Every citation was re-checked.** After writing, a script opened each cited file at its line range and confirmed that the quoted text is present there.
- **Shallow clones.** Each repository was cloned with one commit, so nothing here depends on history: when files changed, who merged them, or what happened to the former `verified` entries.
- **Working-note changes.** The working notes for this area mostly compared repository content with internal summary pages. Those comparisons are left out here, and only docs-versus-code/data findings remain. Two draft "High-impact" items were reframed after verification. The research docs openly say CI does not prove claims (now Low L1). The eligibility handoff is explicitly dated (now Medium M2). Minor items about internal pages were dropped.
