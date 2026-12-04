# Applications directory

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-applications · Visibility: public

## What it is

[pick-your-ai-applications](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/README.md) plans an evidence-backed directory of AI applications that people and organizations actually use. That includes assistants, coding tools, creative tools, business software, industry products and self-hosted apps. Models, inference engines, hardware, frameworks and MCP components are not applications; they stay in the research repo's T0-T6 work. The repo has its own application contract, separate from the frozen builder contract v1. It was created from research issue #509 (routing row G12).

## What exists vs planned

| | Exists | Planned |
| --- | --- | --- |
| Records | **1 record in `notes` state**, added 2026-12-03. Its 12 claims are all `unverified`, and it is not approved for publication. | A directory covering every taxonomy category |
| Research notes | 1: [Immaculate SDK Agent Builder](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/research/notes/immaculate-sdk-agent-builder.md), plus 2 candidate sighting files in `research/candidates/` | Notes per category survey |
| Taxonomy | Version 0.1.0 proposal: 8 domains, 48 categories, 288 subcategories, 15 facets ([taxonomy](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/taxonomy/README.md)) | Accepted taxonomy |
| Coverage | 46 of 48 categories are `not_started`. APP-C09 (coding assistants) and APP-C14 (workflow automation) are `in_progress`, each counting the 1 product above, with 0 reviewed or published (snapshot 2026-12-01; [`pick-your-ai-applications/coverage/ledger.json:L408-L411`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/coverage/ledger.json#L408-L411), [`L658-L661`](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/96b3c6d8e504008eec63118183d0c169bba35171/coverage/ledger.json#L658-L661); [coverage ledger](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/coverage/README.md)) | Category surveys with declared scope and blind spots |
| Plan | 135 GitHub issues (1 program, 14 epics, 72 work packages, 48 tasks), verified on 2026-10-23. The scaffold merged on 2026-11-04 (PR #136). | |

About the first record: the product's own author submitted it. It is a Gno.land testnet agent SDK. The note grades each claim, keeps vendor benchmark numbers out of the record, and is waiting for review by someone other than the author. The note itself says the repo's exclusion rules (APP-C14 and APP-C09) may route agent SDKs to research T4 instead. The repo docs are stale here: the README still says "product research has not started", `data/applications/README.md` says no real records have been added, `research/notes/README.md` says no research has been performed, and TAXONOMY_AND_COVERAGE still describes 48 `not_started` rows.

## Docs worth reading

- [README](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/README.md): scope, status and "Start here".
- [CONTRIBUTING](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/CONTRIBUTING.md): the "Kinds of contribution" table is the clearest summary of what goes where.
- [Research method](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/docs/RESEARCH_METHOD.md): the evidence rules (Exercised / Documented / Unsupported / Unknown).
- [Application contract](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/docs/APPLICATION_CONTRACT.md): the record fields, pricing and rights.
- [Taxonomy](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/taxonomy/README.md).

Skip unless you need them: the 135 files in `planning/issue-bodies/` are generated issue text. Several docs overlap almost completely: HANDOFFS vs OWNERSHIP_HANDOFFS; COVERAGE vs TAXONOMY_AND_COVERAGE vs coverage/README; RESEARCH_METHOD vs RESEARCH_WORKFLOW.

## How to add a real entry (per CONTRIBUTING)

1. Start from the assigned issue. Put candidates and incomplete findings in `research/notes/` using the [note template](https://github.com/Pick-Your-AI/pick-your-ai-applications/blob/main/templates/research-note.md). A note never counts as a record.
2. Add a structured record in `data/applications/` (and any pricing in `data/pricing/`) only when the contract's required facts have sources and check dates.
3. Run the repo's validators and tests. Open a PR, disclose any affiliation with the product, and get a review from someone other than the author.
4. Publication needs more on top of that: rights per field and per use, plus acceptance by the consuming repo (the website).
