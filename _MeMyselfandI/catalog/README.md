# Catalog: what it covers and the research behind it

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-research, pick-your-ai-applications, pick-your-ai-datasets, pick-your-ai-papers · Visibility: public

## What the catalog is meant to cover

Pick Your AI wants to let people pick compatible AI components and see the evidence behind each choice, the way PCPartPicker does for PC parts. The "catalog" is the set of researched records behind that builder. It has two layers:

1. **Builder components**: the parts of an AI stack. The research repo splits them into seven workstreams, T0 to T6: configuration, models, infrastructure, retrieval, agents, training and operations. T3 to T5 are optional in a build. See the [research README](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/README.md).
2. **Directories**: three newer repos for AI applications, datasets/benchmarks and papers. All three were spun out of the research routing issue #509 and sit outside the frozen builder contract (v1).

None of this is a live, published catalog yet. Merged records are "reviewed research", not production data ([vision](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/vision.md)).

## Catalog areas: real entries vs planned

Counts were recomputed from the JSON files on 2026-12-04 (research at its 2026-11-19 commit).

| Area | Repo | Real entries today | Planned | Page |
| --- | --- | --- | --- | --- |
| Builder components T0-T6 | research | **124 component proposals** in `catalog/proposals/`: T1 12, T2 33, T3 5, T4 35, T5 4, T6 35, T0 none. There are also 3 price proposals (pricebooks) with 14 rates. All 421 provenance entries (407 catalog + 14 price) are marked `unverified`; none is `verified`. None is cleared for publication. Only 19 of the 29 component kinds have any record: T5's 4 are all training frameworks, and T6's 35 are 33 evaluation suites, 1 monitoring stack and 1 cost policy. | Full component catalog per workstream | [research-topics.md](research-topics.md) |
| Market / competitors | research | Analysis notes, not catalog records. There are 14 competitor profiles; the landscape lists 40 products. | n/a | [research-topics.md](research-topics.md#market) |
| Applications | applications | **1 notes-state record**, added 2026-12-03. It is a vendor self-submission, unverified and not publishable. | 8 domains, 48 categories, 288 subcategories | [applications.md](applications.md) |
| Datasets and benchmarks | datasets | **0** | 12 epics and 60 work packages; the vocabulary covers 12 modalities and 7 categories | [datasets.md](datasets.md) |
| Papers | papers | **4 arXiv metadata proposals**, all withheld from release | Program with 20 epics and 144 work packages | [papers.md](papers.md) |

## How evidence works (short version)

Every fact needs a public source and the date it was checked. A **source-checked** claim has been read against its source. It counts as **verified** only when someone reproduces or independently confirms it, and that is why nearly everything is `unverified`. Missing facts stay **unknown**. They never become "no", zero or false. Being **publishable** is a separate gate: rights, independent review and acceptance by the consuming repo all have to be in place first. Source and date are enforced by the schema and validator. The other rules (source-checked vs verified, unknown never zero) are enforced by human review, not by the validators: the validator never reads `verification_status` ([`pick-your-ai-research/scripts/validate_research.py:L1-L1`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/01608126652bd67bafd61763039a2e2d9ffaf8e1/scripts/validate_research.py#L1-L1)). Passing the validators checks the shape of a record, not whether it is true. Details and links: [evidence-rules.md](evidence-rules.md).

## Open problems

- **Nothing is publishable yet.** No component, price, application, dataset or paper record has cleared the publication gate ([publication eligibility handoff](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/docs/PUBLICATION_ELIGIBILITY_HANDOFF.md), 2026-10-18). That handoff is also out of date: its inventory lists 66 catalog files (2 since removed), so 60 of today's 124 proposals were never part of it.
- **The research is frozen in mid-October.** Most T0-T6 work is dated 2026-10-16 to 10-19. Prices and model-retirement dates are now stale. For example, T6 deployment cites a Claude Sonnet 4.5 API retirement on 2026-11-30, which has already passed.
- **The market program narrowed scope.** The adopted market disposition is "NARROW". It tests whether a reconstructable decision record beats existing substitutes on one comparison. It is not a broad T0-T6 product expansion ([synthesis](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/research/market/synthesis.md)).
- **"Complete" workstreams still have empty kinds.** 10 of the 29 kinds have no records: `workload` and `deployment_mode` (T0), `data_source`, `knowledge_base` and `rag_pipeline` (T3), `training_compute`, `training_dataset` and `fine_tuned_model` (T5), and `guardrail` and `deployment_target` (T6).
- **The directories are almost all plan.** About two-thirds of the words in the applications and datasets repos are generated issue bodies. The papers backlog is a 577 KB generated file, and its README admits that most of the 144 work packages are a "proposed decomposition".
- **Some READMEs are stale.** The applications README still says "product research has not started". The papers README still says the foundation is "submitted in PR #166", but #166 was merged on 2026-10-23.
- **The first application record is questionable.** It came from the product's own vendor, and the repo's own exclusion rules may route it to T4 (agents) instead.
- **Owners are unclear.** The papers repo says native assignees are empty. The applications and datasets repos name no lead.
- **The Markdown docs lean on JSON.** Schemas, the issue map and receipts are JSON, so a Markdown-only reader cannot check half of what the docs claim. (The counts on this page were checked against the JSON.)
